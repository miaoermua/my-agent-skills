---
name: ask-llms-via-chrome
description: "Ask 豆包/DeepSeek/Gemini/千问 in the user's logged-in Chrome tabs through Alma's Chrome Relay to get free multi-model answers for comparison. Default is SINGLE-model (only the one the user names); fan out only when the user explicitly wants a cross-model comparison, 多家对比 or 横向比较. Reuse each provider's existing conversation for follow-ups; start a new conversation only for a large/new topic. Use whenever the user names any of these providers (问 DeepSeek / 问问豆包 / 让千问看看 / ask Gemini) or asks for a 多家对比, even without saying 'via Chrome'. Independent of ask-gpt-via-chrome (ChatGPT) — never route those requests here."
allowed-tools:
  - Bash
  - Read
  - Write
---

# Ask 多家 LLM via the user's Chrome (Alma Chrome Relay)

Drive the user's own logged-in LLM web sessions with **`alma browser`** (Chrome Relay). **Independent of `ask-gpt-via-chrome`** — never route through ChatGPT here unless the user says so.

**Why not osascript:** the old flow relied on Chrome's *Allow JavaScript from Apple Events* + `System Events` keystrokes. That toggle gets reset by Chrome updates and the whole path is dead — do **not** fall back to it. Safari has no relay bridge, and headless/agent browsers have no login cookies.

## Core rules (from user)

1. **Default: single provider.** Only ask the one the user names. No fan-out by default.
2. **Comparison is opt-in.** 多家对比 / 横向比较 → same prompt, 2–4 providers, one consolidated comparison.
3. **Reuse history for follow-ups.** Same topic → keep driving that provider's existing conversation tab.
4. **New chat for new/big topics** (or when history is polluted). **Follow-ups stay in their own conversation** — lock the tab by exact conversation URL so topic A never bleeds into topic B.
5. **Use their built-in web search** — don't pay for external search APIs for these runs.

## Requirements

`alma browser status` → `"connected": true`. If false, tell the user the Chrome Relay extension isn't attached. Each provider must be logged in.

## Tabs

| Provider | URL prefix |
|---|---|
| 豆包 Doubao | `https://www.doubao.com/chat` |
| DeepSeek | `https://chat.deepseek.com` |
| Gemini | `https://gemini.google.com/app` |
| 千问 Qwen | `https://chat.qwen.ai` |

```bash
find_tab() { alma browser tabs | awk -v p="$1" '/^ *\[[0-9]+\]/ {s=$0; sub(/^ *\[/,"",s); sub(/\].*/,"",s); id=s; next} index($0,p) && id {print id; exit}'; }
TAB=$(find_tab gemini.google.com)
if [ -z "$TAB" ]; then alma browser open "https://gemini.google.com/app" >/dev/null; sleep 7; TAB=$(find_tab gemini.google.com); fi
```

The relay drives background tabs, so the user's focus/windows are left alone.

### 0b. Continuing a specific conversation (avoid 串会话)

When the conversation must stay on topic A, **lock onto that conversation's exact URL** — not a URL prefix. On Gemini every chat is `https://gemini.google.com/app/<id>`; a prefix match will happily hit whichever tab was open first, which is exactly how two topics get mixed. Tab titles are unreliable (they follow the last reply), so the URL is the only identity:

```bash
CONV="24735415406505c0"                       # the id from the link the user gave
URL_EXACT="https://gemini.google.com/app/$CONV"
TAB=$(alma browser tabs | awk -v p="$URL_EXACT" '/^ *\[[0-9]+\]/ {s=$0; sub(/^ *\[/,"",s); sub(/\].*/,"",s); id=s; next} $1==p && id {print id; exit}')
if [ -z "$TAB" ]; then
  alma browser open "$URL_EXACT" >/dev/null; sleep 7
  TAB=$(alma browser tabs | awk -v p="$URL_EXACT" '/^ *\[[0-9]+\]/ {s=$0; sub(/^ *\[/,"",s); sub(/\].*/,"",s); id=s; next} $1==p && id {print id; exit}')
fi
[ -z "$TAB" ] && { echo "could not resolve conversation"; exit 1; }
```

Same idea elsewhere: DeepSeek `chat.deepseek.com/a/chat/s/<id>`, 千问 `chat.qwen.ai/c/<id>`, 豆包 `doubao.com/chat/<id>`. A **brand-new** chat is only the tab whose URL is exactly the provider root (`https://gemini.google.com/app`, `https://chat.deepseek.com/`) — never an old thread.

**Re-assert the lock right before typing.** Gemini can navigate the tab (or you may have grabbed the wrong one), so verify the URL still carries the conversation id; if not, stop instead of sending:

```bash
CUR=$(alma browser eval "$TAB" "location.href")
case "$CUR" in *"$CONV"*) : ;; *) echo "WRONG CONVERSATION: $CUR"; exit 1 ;; esac
```

Optionally sanity-check that the last user turn belongs to this topic before sending (`alma browser eval "$TAB" "document.body.innerText.slice(0,300)"`). If it looks like a different topic, stop and ask — a mis-sent prompt pollutes the other thread's context too.

## Workflow

### 1. Decide: single vs compare, reuse vs new

- One provider named → single run.
- Comparison asked → same prompt on each named provider (max 4).
- Follow-up on an existing topic → keep using the current conversation tab.
- New project / polluted history → open a new conversation first (e.g. root URL of that provider).

### 2. Compose ONE prompt

Identical across providers when comparing (keeps answers comparable). Context dump → question → requested format. Write it to a file first and strip secrets:

```bash
cat > /tmp/llm_prompt.txt <<'EOF'
<context>

问题：<question>
请按以下格式回答：<format>
EOF
```

### 3. Type and send (per provider)

```bash
alma browser type "$TAB" "[contenteditable=true]" "$(cat /tmp/llm_prompt.txt)" --enter
```

If a provider has only a `<textarea>` instead of a contenteditable:

```bash
alma browser type "$TAB" "textarea" "$(cat /tmp/llm_prompt.txt)" --enter
```

Some UIs ignore Enter for sending (or use Cmd/Ctrl+Enter). Fallback: insert text, then click send with a real CDP click (trusted, unlike JS `.click()`):

```bash
alma browser click "$TAB" 'button[aria-label*=发送], button[aria-label*=Send], button[type=submit]'
```

### 4. Verify the send before polling

```bash
alma browser eval "$TAB" "JSON.stringify({len:(document.querySelector('[contenteditable=true], textarea').innerText||document.querySelector('[contenteditable=true], textarea').value||'').trim().length})"
```

Composer must empty (≈0). If the prompt is still sitting there, nothing was sent — retry step 3. Never poll while the prompt is still in the composer.

### 5. Poll on reply length stability (never on loading/stop buttons)

Those classes drift and false-positive (Gemini's `enable-lm-loading-animation` was once permanently on the body → every poll read "busy" forever). Use the reply container's text length instead. Pick `$SEL` per provider:

| Provider | Reply selector |
|---|---|
| Gemini | `section` → take the **last visible** one (verified 2026-12-11: last `<section>` is the model turn; sidebars are earlier sections) |
| DeepSeek / 千问 / 豆包 | probe first — e.g. `[class*=message]`, `.markdown`, `[class*=markdown]` |

```bash
SEL="section"
last=-1; stable=0
for i in $(seq 1 60); do
  len=$(alma browser eval "$TAB" "var n=[...document.querySelectorAll('$SEL')].filter(e=>e.offsetParent!==null); n.length?n[n.length-1].innerText.trim().length:0")
  [ "$len" = "$last" ] && [ "$len" != "0" ] && stable=$((stable+1)) || stable=0
  last=$len
  [ $stable -ge 3 ] && break   # ~15s of identical length → done
  sleep 5
done
echo "final len: $last"
```

Guard: if the final length ≈ the pre-send length, generation likely never started → back to step 4. Cap at ~5 min, then report state.

### 6. Extract

```bash
alma browser eval "$TAB" "var n=[...document.querySelectorAll('$SEL')].filter(e=>e.offsetParent!==null); n.length?n[n.length-1].innerText.trim():'NO_REPLY'" > /tmp/llm_reply_<provider>.txt
```

Gemini's reply section carries trailing button labels (`thumb_up thumb_down refresh content_copy more_horiz`) — strip that tail:

```bash
python3 - <<'PY'
import re,pathlib
p=pathlib.Path('/tmp/llm_reply_gemini.txt'); t=p.read_text()
t=re.sub(r'(\s*(thumb_up|thumb_down|refresh|content_copy|more_horiz|edit|more_vert|分享|点赞))+$','',t)
p.write_text(t.strip()); print(t.strip()[:200])
PY
```

Read each `/tmp/llm_reply_<provider>.txt` with the **Read** tool for long replies. If a provider's selectors return nothing, probe before giving up:

```bash
alma browser eval "$TAB" "document.body.innerText.replace(/\s+/g,' ').slice(-400)"
alma browser read-dom "$TAB"
```

Gemini and ChatGPT now ship hashed class names (`x1ghz6dp` …) with no stable data attributes — prefer structural anchors (last visible `section`) over class names.

### 7. Deliver

- **Single run:** condensed summary + the tab URL. Short.
- **Comparison:** compact table/per-provider bullets: key recommendation, AGREE points, DISAGREE points, caveats. Never dump full replies.
- Persist with **Write** when it's a plan/decision worth keeping (`docs/<topic>-comparison.md`, header with date + providers).

## Troubleshooting

- **`connected: false`** — relay extension not attached; say so, don't invent osascript fallbacks.
- **Login wall / captcha on a provider** — stop, ask the user to clear it in that tab, re-verify, continue.
- **Wrong provider's tab** — always re-resolve `TAB` from the URL prefix right before typing.
- **Truncated reply** — streaming still running; re-poll until length is stable, then extract twice ~10s apart and diff.
