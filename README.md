# my-agent-skills

Personal agent skills for driving logged-in web LLM sessions in Chrome.

## Skills

### [ask-gpt-via-chrome](ask-gpt-via-chrome/SKILL.md)

Ask ChatGPT (chatgpt.com) via the user's logged-in Chrome session. Gathers local context, writes into the composer, polls until generation finishes, extracts the reply + conversation URL, and persists the answer.

### [ask-llms-via-chrome](ask-llms-via-chrome/SKILL.md)

Ask 豆包 (Doubao) / DeepSeek / Gemini / 千问 (Qwen) via the user's logged-in Chrome tabs. Free multi-model answers — default is single-model (only ask the one named), cross-model comparison only when explicitly requested. Reuses existing conversations for follow-ups; starts a new conversation only for new/big projects. Independent of ask-gpt-via-chrome.

## Requirements

- macOS + Google Chrome with the target sites logged in
- Chrome: View → Developer → **Allow JavaScript from Apple Events**
- Terminal with Accessibility permission (for System Events keystrokes)

## Install

Copy a skill folder into your agent's skills directory (e.g. `~/.config/alma/skills/`).
