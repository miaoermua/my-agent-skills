---
name: ask-llms-via-chrome
description: "Ask 豆包/DeepSeek/Gemini/千问 in the user's logged-in Chrome tabs to get free multi-model answers for comparison. Default is SINGLE-model (only the one the user names); run multiple providers only when the user explicitly wants a cross-model comparison. Reuse each provider's existing conversation for follow-ups; only start a new conversation for a large/new project to avoid context pollution. Use this skill whenever the user names any of these providers (问 DeepSeek / 问问豆包 / 让千问看看 / ask Gemini), or asks for a cross-model comparison / 多家对比 / 横向比较, even without saying 'via Chrome'. Independent of ask-gpt-via-chrome (ChatGPT) — never route those requests here."
allowed-tools:
  - Bash
  - Read
  - Write
---

# Ask 多家 LLM via the user's Chrome

Drive the user's own logged-in LLM web sessions in Google Chrome to get free answers from multiple model providers. This skill is **independent of `ask-gpt-via-chrome`** — never route through ChatGPT here unless the user explicitly says so.

## Core rules (from user)

1. **Default: single provider.** Only ask the provider the user names (e.g. "问 DeepSeek"). Do NOT fan out to all providers by default — it is slow and wastes tokens.
2. **Comparison is opt-in.** When the user asks for 多家对比 / 横向比较 / "让他们都看看", then ask 2–4 providers the SAME prompt and deliver a consolidated comparison.
3. **Reuse history, not new chats.** Follow-up questions in the same topic must go into the provider's EXISTING conversation tab so it keeps context. Do not delete or recreate conversations.
4. **New chat for new/big projects.** When the topic is a new project or the existing conversation is polluted/unrelated, start a new conversation (fresh chat) on that provider instead of reusing.
5. **Use their free search.** These providers have built-in web search; do not pay for or call external search APIs for these runs.

## Providers and tabs

Locate the tab by URL prefix (user may have them open already):

| Provider | URL prefix |
|---|---|
| 豆包 Doubao | `https://www.doubao.com/chat` |
| DeepSeek | `https://chat.deepseek.com` |
| Gemini | `https://gemini.google.com/app` |
| 千问 Qwen | `https://chat.qwen.ai` |

If the tab is missing, open it:

```bash
osascript <<'AS'
tell application "Google Chrome"
  activate
  if (count of windows) = 0 then make new window
  tell front window
    make new tab with properties {URL:"https://chat.qwen.ai/"}
    set active tab index to count of tabs
  end tell
end tell
AS
```

Then activate that provider's tab before driving it: match tabs by the URL prefix above, set it as `active tab index` of its window, and re-run this matching right before every paste — never assume a tab stayed active across steps.

## Requirements (check silently)

macOS, Google Chrome logged into each provider, Chrome's *View → Developer → Allow JavaScript from Apple Events* enabled, Accessibility permission for the terminal. If JS-from-Apple-Events is off, stop and tell the user to enable it.

## Workflow

### 1. Decide: single vs compare, reuse vs new

- User named one provider → single run.
- User wants comparison → run the same prompt on each named provider (max 4).
- Follow-up on an existing topic → reuse that provider's current conversation (do NOT click 新对话).
- New project / polluted history → open a new conversation on that provider first.

### 2. Compose ONE prompt, reuse for all providers

Keep the prompt identical across providers when comparing, so answers are comparable. Structure: context dump → question → requested output format. Strip secrets before sending. Write to a temp file first:

```bash
cat > /tmp/llm_prompt.txt <<'EOF'
<context>

问题：<question>
请按以下格式回答：<format>
EOF
cat /tmp/llm_prompt.txt | pbcopy
```

### 3. Paste and send (per provider)

These UIs are contenteditable; paste via clipboard, never type long text:

```bash
# activate the provider's tab first, then:
osascript <<'AS'
tell application "Google Chrome"
  execute (active tab of front window) javascript "var el=document.querySelector('div[contenteditable=true], textarea'); el ? el.focus() : 'NO_COMPOSER'"
end tell
delay 0.5
tell application "System Events" to keystroke "v" using command down
delay 1
tell application "Google Chrome" to execute (active tab of front window) javascript "var b=document.querySelector('button[aria-label*=发送], button[class*=send]'); b ? (b.click(),'SENT') : 'NO_BUTTON'"
AS
```

Verify the text landed (`document.activeElement.innerText.trim().length > 0`), then **verify the send actually happened before polling**: within a few seconds the composer must empty out (length drops back to ~0) or a new user message must appear. If the prompt is still sitting in the composer, nothing was sent — some providers ignore programmatic `.click()`; re-focus the composer and press Return (`keystroke return`) instead, then re-verify. Never poll while the prompt is still in the composer.

### 4. Poll until generation finishes

**Do NOT poll on stop/loading button selectors** — e.g. `[class*=loading]` once matched Gemini's permanent body class `enable-lm-loading-animation`, a page-framework animation that is always present, so every poll read `busy` forever. Button/class selectors drift and false-positive across providers.

Poll on **reply text-length stability** of the provider's message container instead (selector from step 5 below), every 5s up to ~5 min:

```bash
last=-1; stable=0
for i in $(seq 1 60); do
  len=$(osascript <<'AS'
tell application "Google Chrome" to execute (active tab of front window) javascript "var ms=document.querySelectorAll('<provider-message-selector>'); ms.length ? ms[ms.length-1].innerText.length : 0"
AS
)
  [ "$len" = "$last" ] && [ "$len" != "0" ] && stable=$((stable+1)) || stable=0
  last=$len
  [ $stable -ge 3 ] && break   # same length 3 polls in a row (~15s) → done
  sleep 5
done
echo "final length: $last"
```

If a provider's "finished" reply has the same length as before sending, generation likely never started — go back and verify the composer emptied (step 3). Confirm final stability by extracting twice ~10s apart and diffing.

### 5. Extract the reply

```bash
osascript <<'AS' > /tmp/llm_reply_deepseek.txt
tell application "Google Chrome" to execute (active tab of front window) javascript "var ms=document.querySelectorAll('[class*=message-answer], [class*=markdown], [data-message-author-role=assistant]'); ms.length ? ms[ms.length-1].innerText : 'NO_REPLY'"
AS
```

Selectors drift per provider. Probe first if one returns null:

```bash
osascript -e 'tell application "Google Chrome" to execute (active tab of front window) javascript "document.body.innerText.length"'
```

Save each provider's reply to a distinct file (`/tmp/llm_reply_<provider>.txt`) and Read the files (not raw Bash output) for long replies.

### 6. Deliver

- **Single run:** condensed summary of the one answer + permalink (URL of the tab). Keep it short.
- **Comparison:** a compact table or per-provider bullets: each model's key recommendation, where they AGREE, where they DISAGREE, and any caveats. Note which provider each answer came from. Do not dump full replies.
- Persist the actionable output to the workspace with Write when it is a plan/decision worth keeping (e.g. `docs/<topic>-comparison.md`), header with date + provider names.

## Troubleshooting

- **JS-from-Apple-Events off:** tell the user to enable View → Developer → Allow JavaScript from Apple Events.
- **Login wall / captcha on any provider:** stop, ask the user to complete login in that tab, re-verify composer, continue. Never bypass.
- **Wrong provider's tab active:** always re-activate the tab by URL before pasting; pasting into the wrong provider pollutes its history.
- **Reply truncated:** re-poll; these UIs stream — "idle" detection must be reliable per provider, tune the selector if needed.
