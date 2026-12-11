---
name: ask-gpt-via-chrome
description: "Delegate a prompt to ChatGPT inside the user's logged-in Chrome across Alma's Chrome Relay, poll until generation finishes, extract the full reply plus the conversation URL, then summarize/persist the answer. Can continue an existing conversation by its chatgpt.com/c/<uuid> link, and automatically bounces to the summary-carrying 接续 chat when a thread hits the context limit. Use whenever the user says 问 GPT / 问问 ChatGPT / 拿去问问 GPT / 'ask GPT', or wants a second opinion from their own ChatGPT account on plans, designs, bugs, or decisions — even if they never say 'via Chrome' or 'ask ChatGPT online'. Do not answer such requests from the local model alone when the user's ChatGPT session is available."
allowed-tools:
  - Bash
  - Read
  - Write
---

# Ask GPT via the user's Chrome (Alma Chrome Relay)

Drive the user's own logged-in ChatGPT tab through **`alma browser`** (the Chrome Relay extension). Never open incognito, a fresh profile, a headless browser, or call an API — the point is the user's own account and history.

**Why not osascript:** `execute javascript` from AppleScript needs Chrome's *Allow JavaScript from Apple Events* toggle (Chrome updates silently reset it) plus Accessibility permission for keystrokes. That path died and is not the way to do this anymore. Do **not** fall back to it.

**Safari is not an option** (no relay bridge there), and a **headless/agent browser is useless** here (no logged-in cookies → login wall).

## Requirements

- Relay connected: `alma browser status` → `"connected": true`. If false, tell the user the Chrome Relay extension needs to be connected — do not try workarounds.
- User logged into chatgpt.com in Chrome. If the composer probe fails, stop and ask them to log in / pass Cloudflare in that tab. Never bypass a login or captcha wall.

## Selectors (current ChatGPT web UI, verified 2026-12-11)

| Element | Selector | Notes |
|---|---|---|
| Composer | `[contenteditable=true]` | ProseMirror. `#prompt-textarea` **no longer exists** — never use it |
| Assistant turn | `[data-conversation-role=assistant]` | Take the last one; also `[data-final-response]` works |
| User turn | `[data-conversation-role=user]` | For sanity checks |
| Send | keyboard Enter via `alma browser type ... --enter` | Old `[data-testid=send-button]` is gone |

`[data-message-author-role]`, `#prompt-textarea`, `.markdown`, `article` are all **gone** — class names are now hashed. If a selector returns null, probe before concluding it's broken:

```bash
alma browser eval "$TAB" "JSON.stringify({eds:document.querySelectorAll('[contenteditable=true]').length, roles:[...document.querySelectorAll('[data-conversation-role]')].map(e=>e.dataset.conversationRole)})"
```

## Workflow

### 0. Resolve the tab

```bash
find_tab() { alma browser tabs | awk -v p="$1" '/^ *\[[0-9]+\]/ {s=$0; sub(/^ *\[/,"",s); sub(/\].*/,"",s); id=s; next} index($0,p) && id {print id; exit}'; }
# a blank chat is only the tab whose URL is exactly the root — never an old conversation
TAB=$(alma browser tabs | awk '/^ *\[[0-9]+\]/ {s=$0; sub(/^ *\[/,"",s); sub(/\].*/,"",s); id=s; next} $1=="https://chatgpt.com/" && id {print id; exit}')
if [ -z "$TAB" ]; then alma browser open "https://chatgpt.com/" >/dev/null; sleep 6; TAB=$(alma browser tabs | awk '/^ *\[[0-9]+\]/ {s=$0; sub(/^ *\[/,"",s); sub(/\].*/,"",s); id=s; next} $1=="https://chatgpt.com/" && id {print id; exit}'); fi
echo "tab=$TAB"
```

Default to a **fresh chat** (`chatgpt.com` root) with a clean context; reuse an existing `/c/<uuid>` conversation only when the user is following up there.

`alma browser` drives background tabs fine — no need to activate/focus the window, so the user's screen isn't yanked around.

**Continuing an existing conversation** (user pastes a `chatgpt.com/c/<uuid>` link, or says 接着上次那个聊):

```bash
CHAT_URL="https://chatgpt.com/c/<uuid>"
TAB=$(alma browser tabs | awk -v p="$CHAT_URL" '/^ *\[[0-9]+\]/ {s=$0; sub(/^ *\[/,"",s); sub(/\].*/,"",s); id=s; next} index($0,p) && id {print id; exit}')
if [ -z "$TAB" ]; then alma browser open "$CHAT_URL" >/dev/null; sleep 7; TAB=$(alma browser tabs | awk -v p="$CHAT_URL" '/^ *\[[0-9]+\]/ {s=$0; sub(/^ *\[/,"",s); sub(/\].*/,"",s); id=s; next} index($0,p) && id {print id; exit}'); fi
```

Important: multiple tabs can already show the same conversation (the user's own + one you opened). The awk returns the **first** match, which may be a duplicate — it jumps to the same conversation, so content is identical; just don't open a third one.

### 0b. Context-full wall: bounce to a 接续 chat

Long conversations hit the free-tier context ceiling and show a banner: *上下文窗口已达上限 … 开启新聊天，并带入自动生成的当前对话摘要*. GPT blocks further turns there, so **before typing**, detect it and click that banner's 新聊天 button — the resulting chat inherits an auto-summary of the old thread (that's the "规整" continuation the user wants; don't silently open a blank chat instead).

```bash
# detect
alma browser eval "$TAB" "document.body.innerText.includes('上下文窗口已达上限')"   # → true/false
```

If true, tag the banner's button, then click it with a real CDP click (trusted; JS `.click()` is less reliable):

```bash
alma browser eval "$TAB" "var h=[...document.querySelectorAll('div')].filter(e=>e.innerText&&e.innerText.includes('上下文窗口已达上限')&&e.querySelector('button')).pop(); var b=[...h.querySelectorAll('button')].find(x=>x.innerText.trim()==='新聊天'); b.setAttribute('data-alma-pick','1'); 'tagged:'+(!!b)"
alma browser click "$TAB" '[data-alma-pick="1"]'
sleep 6
alma browser eval "$TAB" "JSON.stringify({url:location.href, ok:document.body.innerText.includes('接续自之前'), composer:!!document.querySelector('[contenteditable=true]'), stillFull:document.body.innerText.includes('上下文窗口已达上限')})"
```

Expect `ok: true`, `stillFull: false`, composer present. The new URL may be `/c/<uuid>` **or** `local-chatgpt:<uuid>` (local conversation) — both fine, match tabs by origin, not by URL shape. Then continue from step 2 (compose + type) on the same `TAB`; the summary is already in context, so don't re-paste the old discussion.

Other quota walls (e.g. 达到免费额度上限 / 请稍后再试 with a timer) are **not** fixable this way: stop and tell the user the account needs to wait or upgrade. Never retry-spam a rate-limited account.

### 1. Gather local context first

Never send a bare "what should I do" — collect the material with Bash first:

```bash
gh issue list --state open --limit 50
gh issue view <number> --comments
```

For non-repo questions, pull the relevant file excerpts, logs, or command output. Trim to ~10k chars and **strip secrets/tokens** before sending to a third-party site.

### 2. Compose the prompt

Structure: **context dump → the actual question → requested output format.** For planning asks, explicitly request a prioritized, dependency-ordered plan (phases, priorities, effort). Write in the user's language.

```bash
cat > /tmp/gpt_prompt.txt <<'EOF'
Here is the context:
<issues / files / logs>

My question:
<question>

Please respond with: <format>
EOF
```

Audit `/tmp/gpt_prompt.txt` once before sending — a wrong or stale paste costs a full turn.

### 3. Type and send

```bash
alma browser type "$TAB" "[contenteditable=true]" "$(cat /tmp/gpt_prompt.txt)" --enter
```

`alma browser type` dispatches real CDP key/input events, so it drives ProseMirror reliably (JS `textContent` injection does not). Multi-line text is fine; expect `innerText` to show extra blank lines between paragraphs — that's serialization, not corruption. Keep the prompt to single-newline paragraphs if you care about compactness.

### 4. Verify the send actually happened (never skip)

A send counts as done only when the composer emptied **and** the URL became a conversation:

```bash
alma browser eval "$TAB" "JSON.stringify({len:document.querySelector('[contenteditable=true]').innerText.trim().length, url:location.href})"
```

Expect `len` ~0 and `/c/<uuid>` in `url`. If the composer still holds the prompt, re-run the type step (or click send via `alma browser click "$TAB" 'button[aria-label*=发送], button[aria-label*=Send]'`). Do **not** start polling while the text is still in the composer — you'd burn minutes on a generation that never started.

### 5. Poll on reply length stability

Never judge "done" by a stop button (that selector drifts and makes every poll read idle instantly). Poll the assistant turn's text length:

```bash
last=-1; stable=0
for i in $(seq 1 60); do
  len=$(alma browser eval "$TAB" "var m=document.querySelectorAll('[data-conversation-role=assistant]'); m.length?m[m.length-1].innerText.trim().length:0")
  [ "$len" = "$last" ] && [ "$len" != "0" ] && stable=$((stable+1)) || stable=0
  last=$len
  [ $stable -ge 3 ] && break   # same length 3 polls in a row (~15s) → done
  sleep 5
done
echo "final len: $last"
```

Guard: if the final length equals the pre-send length, generation most likely never started — go back to step 4. Overall timeout ~5 min; report state instead of guessing past that.

### 6. Extract and confirm it's new

```bash
alma browser eval "$TAB" "var m=document.querySelectorAll('[data-conversation-role=assistant]'); m.length?m[m.length-1].innerText.trim():'NO_REPLY'" > /tmp/gpt_reply.txt
alma browser eval "$TAB" "location.href"
```

Read `/tmp/gpt_reply.txt` with the **Read** tool for long replies (don't dump it as Bash output). Strip the leading `ChatGPT 说：` label. If it's `NO_REPLY` or the URL didn't change, re-poll instead of extracting a stale turn.

### 7. Deliver

- Condensed summary: key recommendations, any phase/priority structure, caveats GPT raised. Include the permalink for the full text.
- Persist actionable output with **Write** (e.g. `docs/<topic>-plan.md`) with `- [ ]` checkboxes and a header noting source URL + date.
- Offer the obvious next step.

## Troubleshooting

- **`connected: false`** — relay extension isn't attached. Say so; don't invent an osascript fallback.
- **Composer selector null** — login page / Cloudflare / captcha, or a UI redesign. Probe the DOM, then ask the user to clear the wall in that tab.
- **Wrong tab** — always re-resolve `TAB` before typing; pasting into the wrong conversation pollutes history.
- **Typed but not sent** — Enter may be swallowed right after a tab finishes loading; wait ~2s and retry once.
- **Stale reply** — always take the **last** `[data-conversation-role=assistant]` and verify the URL changed to `/c/<uuid>`.
- **Context full** — the 新聊天 button in the 上下文窗口已达上限 banner produces a 接续 chat with an auto-summary; always prefer it over a blank new chat so the discussion stays coherent.
