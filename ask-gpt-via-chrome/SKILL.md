---
name: ask-gpt-via-chrome
description: "Delegate a prompt to ChatGPT inside the user's logged-in Chrome: gather local context (e.g. git/gh issues), write it into the chatgpt.com composer and send, poll until generation actually finishes, extract the full reply plus the conversation URL, then persist/summarize the answer in the workspace. Use this skill whenever the user says 问 GPT / 问问 ChatGPT / 拿去问问 GPT / 'ask GPT', or wants a second opinion from their own ChatGPT account on plans, designs, bugs, or decisions — even if they never explicitly say 'via Chrome' or 'ask ChatGPT online'. Do not answer such requests from the local model alone when the user's ChatGPT session is available."
allowed-tools:
  - Bash
  - Read
  - Write
---

# Ask GPT via the user's Chrome

Drive the user's own logged-in ChatGPT session in Google Chrome to get a second opinion, then summarize and persist the result. Never open an incognito window, a fresh profile, or call the API — the whole point is the user's own account and history.

**Requirements (check silently, stop and tell the user if missing):** macOS, Google Chrome, user logged into chatgpt.com, Chrome's *View → Developer → Allow JavaScript from Apple Events* enabled, and Accessibility permission granted to the terminal for `System Events` keystrokes.

## Workflow

### 1. Gather local context first

Never send GPT a bare "what should I do" — collect the actual material with Bash before touching Chrome:

```bash
gh issue list --state open --limit 50
gh issue view <number>          # full body of the relevant issue(s)
gh issue view <number> --comments
```

For non-repo questions, pull the relevant file excerpts, logs, or command output instead. Trim to essentials (target the paste at under ~10k chars) and **strip any secrets/tokens** from the context before sending it to a third-party site.

### 2. Find or open chatgpt.com in Chrome

```bash
osascript <<'AS'
tell application "Google Chrome"
  activate
  if (count of windows) = 0 then make new window
  set found to false
  repeat with w in windows
    set i to 1
    repeat with t in tabs of w
      if URL of t starts with "https://chatgpt.com" then
        set found to true
        set active tab index of w to i
        set index of w to 1
        exit repeat
      end if
      set i to i + 1
    end repeat
    if found then exit repeat
  end repeat
  if not found then
    tell front window
      make new tab with properties {URL:"https://chatgpt.com/"}
      set active tab index to count of tabs
    end tell
    delay 3
  end if
  return URL of active tab of front window
end tell
AS
```

Default to a **fresh chat** (chatgpt.com root) so the context is clean; only continue an existing conversation if the user asked to follow up there.

Confirm the user is logged in by checking the composer exists:

```bash
osascript <<'AS'
tell application "Google Chrome" to execute (active tab of front window) javascript "!!document.querySelector('#prompt-textarea')"
AS
```

If this returns `false` (login page, Cloudflare check, or captcha), stop and ask the user to log in / complete the check, then re-verify. Do not attempt to bypass it.

### 3. Compose the prompt

Structure it as: **context dump → the actual question → requested output format.** For planning requests, explicitly ask for a prioritized, dependency-ordered plan (phases, priority labels, effort estimates) so the reply is actionable. Write the prompt in the user's language if they've been working in it.

Write the prompt to a temp file, review it, then load it into the clipboard:

```bash
cat > /tmp/gpt_prompt.txt <<'EOF'
Here is the context:
<issues / files / logs>

My question:
<question>

Please respond with: <desired format, e.g. a phased plan with priorities>
EOF
cat /tmp/gpt_prompt.txt | pbcopy
```

### 4. Paste and send

The composer is a ProseMirror `contenteditable` — setting `textContent` via JS often doesn't register with React. **Always paste via clipboard instead of typing or injecting text:**

```bash
osascript <<'AS'
tell application "Google Chrome"
  activate
  execute (active tab of front window) javascript "document.querySelector('#prompt-textarea').focus()"
end tell
delay 0.5
tell application "System Events" to keystroke "v" using command down
delay 1
tell application "System Events" to keystroke return
AS
```

**Send with the keyboard (Return), not `element.click()`** — ChatGPT's send button sometimes ignores programmatic JS clicks, and its selector drifts between UI versions (`data-testid=send-button` existed, then disappeared in favor of `aria-label="发送"`). A real keypress works across both.

**Then verify the send actually happened — never trust the click/keypress alone.** A send is confirmed only when BOTH hold within a few seconds:

1. The composer emptied: `document.querySelector('#prompt-textarea').innerText.trim().length` dropped from a large number to ~0.
2. A new user message appeared, or the URL changed to `https://chatgpt.com/c/<uuid>`.

```bash
osascript <<'AS'
tell application "Google Chrome" to execute (active tab of front window) javascript "var c=document.querySelector('#prompt-textarea'); JSON.stringify({len: c ? c.innerText.trim().length : -1, url: location.href})"
AS
```

If the composer still holds the full prompt, nothing was sent: re-focus the composer and press Return again. Do NOT proceed to polling while the text is still in the composer — polling a message that was never sent burns minutes on a generation that will never start.

### 5. Poll until generation truly finishes

GPT streams its reply — extracting too early yields a truncated answer. **Do NOT judge "done" by the presence of a stop button**: those selectors drift with UI updates, and a stale selector makes every poll read `idle` instantly, so the loop exits before generation even starts and you extract the previous turn's reply. (This exact failure burned a full 7 minutes once.)

Poll on **reply text-length stability** instead — it depends only on the message container, which is stable:

```bash
last=-1; stable=0
for i in $(seq 1 60); do
  len=$(osascript <<'AS'
tell application "Google Chrome" to execute (active tab of front window) javascript "var ms=document.querySelectorAll('[data-message-author-role=assistant]'); ms.length ? ms[ms.length-1].innerText.length : 0"
AS
)
  [ "$len" = "$last" ] && [ "$len" != "0" ] && stable=$((stable+1)) || stable=0
  last=$len
  [ $stable -ge 3 ] && break   # same length 3 polls in a row (~15s) → done
  sleep 5
done
echo "final length: $last"
```

Two guards on top of that:

- **Sanity-check the length.** If the "finished" reply is the same length as before your question was sent, generation probably never started — go back to step 4's send verification instead of extracting.
- **Cross-check with the stop button when it exists** (optional): if `[data-testid=stop-button]` is present, still busy — keep polling even if length looks stable.

Overall timeout ~5 minutes; if exceeded, report the state to the user rather than guessing.

### 6. Extract the reply and the conversation URL

```bash
osascript <<'AS' > /tmp/gpt_reply.txt
tell application "Google Chrome" to execute (active tab of front window) javascript "var ms=document.querySelectorAll('[data-message-author-role=assistant]'); ms.length ? ms[ms.length-1].innerText : 'NO_REPLY'"
AS
```

Use the **Read** tool on `/tmp/gpt_reply.txt` (not raw Bash output) to consume long replies. Grab the permalink:

```bash
osascript -e 'tell application "Google Chrome" to return URL of active tab of front window'
```

If the extract is `NO_REPLY` or clearly truncated, go back to step 5 and re-poll.

### 7. Deliver: summarize in chat, persist to workspace

- Give the user a **condensed summary** of the reply — key recommendations, any table/phase structure, and the caveats GPT emphasized. Don't make them read the raw dump; include the chatgpt.com permalink for the full text.
- Persist the actionable output to the workspace with **Write**: a sensibly named markdown file (e.g. `docs/<topic>-plan.md`) with `- [ ]` checkboxes for each task so it can be executed directly, plus a short header noting the source conversation URL and date.
- Close by offering the obvious next step (e.g. "want me to turn these into GitHub sub-issues?").

## Selector cheat sheet

| Element | Selector | Notes |
|---|---|---|
| Composer | `#prompt-textarea` | ProseMirror contenteditable; paste, don't inject |
| Send button | `[data-testid=send-button]` or `[aria-label="发送"]` | Drifts between UI versions — **prefer keyboard Return after focusing composer**; never let a missing button silently pass |
| Stop button (generating) | `[data-testid=stop-button]` | Optional cross-check only; never the sole done-signal |
| Assistant message | `[data-message-author-role=assistant]` | Take the last one's `innerText`; its `innerText.length` drives the stability poll |

Selectors drift with UI updates. If one returns null, probe the DOM for candidates first (e.g. `document.querySelectorAll('[contenteditable=true]').length`) before concluding something is broken — and make sure a null selector fails loudly, not as a fake success.

## Troubleshooting

- **`execute javascript` errors or returns nothing:** *Allow JavaScript from Apple Events* is off — tell the user to enable it under View → Developer, then retry.
- **Keystroke paste does nothing:** the terminal lacks Accessibility permission (System Settings → Privacy & Security → Accessibility).
- **Cloudflare / captcha wall:** pause, ask the user to complete it in Chrome, re-verify the composer, continue.
- **Reply looks stale:** make sure you didn't grab an assistant message from an earlier turn — always take the *last* `[data-message-author-role=assistant]` node and confirm the URL changed to a `/c/<uuid>` conversation.
- **Poll exits instantly / reply identical to last turn:** the send never happened (composer still full) or the completion selector silently matched nothing. Re-verify the composer length first (step 4), then re-poll with the text-length stability loop (step 5) — never trust a bare button-presence check.