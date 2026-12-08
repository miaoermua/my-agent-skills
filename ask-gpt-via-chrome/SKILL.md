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
tell application "Google Chrome" to execute (active tab of front window) javascript "var b=document.querySelector('[data-testid=send-button]'); b ? b.click() : 'NO_BUTTON'"
AS
```

Verify the text landed before clicking send — check `document.querySelector('#prompt-textarea').innerText.trim().length > 0`. Then verify it actually sent: within a few seconds the URL should change to `https://chatgpt.com/c/<uuid>` and the composer should be empty. If the text is still sitting in the composer, retry the send click.

### 5. Poll until generation truly finishes

GPT streams its reply — extracting too early yields a truncated answer. Poll for the stop button to disappear:

```bash
for i in $(seq 1 60); do
  state=$(osascript <<'AS'
tell application "Google Chrome" to execute (active tab of front window) javascript "document.querySelector('[data-testid=stop-button]') ? 'busy' : 'idle'"
AS
)
  [ "$state" = "idle" ] && break
  sleep 5
done
```

Then double-check stability: extract the reply twice with a ~10 second gap and confirm the two extracts are identical. Use a ~5 minute overall timeout; if exceeded, report the state to the user rather than guessing.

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
| Send button | `[data-testid=send-button]` | Fallback: `key code 36` (Return) after focusing composer |
| Stop button (generating) | `[data-testid=stop-button]` | Present while streaming |
| Assistant message | `[data-message-author-role=assistant]` | Take the last one's `innerText` |

Selectors drift with UI updates. If one returns null, probe the DOM for candidates first (e.g. `document.querySelectorAll('[contenteditable=true]').length`) before concluding something is broken.

## Troubleshooting

- **`execute javascript` errors or returns nothing:** *Allow JavaScript from Apple Events* is off — tell the user to enable it under View → Developer, then retry.
- **Keystroke paste does nothing:** the terminal lacks Accessibility permission (System Settings → Privacy & Security → Accessibility).
- **Cloudflare / captcha wall:** pause, ask the user to complete it in Chrome, re-verify the composer, continue.
- **Reply looks stale:** make sure you didn't grab an assistant message from an earlier turn — always take the *last* `[data-message-author-role=assistant]` node and confirm the URL changed to a `/c/<uuid>` conversation.