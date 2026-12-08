# my-agent-skills

[中文](README.md) | English

Personal agent skills — driving logged-in web LLM sessions in Chrome, plus an index of companion skill repos.

## Skills in this repo

### [ask-gpt-via-chrome](ask-gpt-via-chrome/SKILL.md)

Ask ChatGPT (chatgpt.com) via the user's logged-in Chrome session. Gathers local context, writes into the composer, polls until generation finishes, extracts the reply + conversation URL, and persists the answer.

### [ask-llms-via-chrome](ask-llms-via-chrome/SKILL.md)

Ask 豆包 (Doubao) / DeepSeek / Gemini / 千问 (Qwen) via the user's logged-in Chrome tabs. Free multi-model answers — default is single-model (only ask the one named), cross-model comparison only when explicitly requested. Reuses existing conversations for follow-ups; starts a new conversation only for new/big projects. Independent of ask-gpt-via-chrome.

## Companion skill index: [`remote-skills/`](remote-skills/)

Some skills live in separate repositories and are intentionally **not** vendored here (no submodule copies either). This repo keeps an index-only folder — [`remote-skills/`](remote-skills/) (index files: [中文](remote-skills/INDEX.zh.md) / [English](remote-skills/INDEX.en.md)) — that tells an agent what each remote skill is, where its repo lives, and how to clone it on demand. Current entries:

- **[artcraft-skills](https://github.com/miaoermua/artcraft-skills)** — scriptable/AI-drivable automation for the ArtCraft suite (LightCraft RAW photo editing / FilmCraft video editing / PhotoCraft bitmap editing) via CLI, JSON-lines control channel, and MCP server. Unofficial; the software itself belongs to [storytold](https://github.com/storytold).
- **[pica-maker-skill](https://github.com/miaoermua/pica-maker-skill)** — helps an agent create/update/maintain Pica packages in the [pica-nest](https://github.com/miaoermua/pica-nest) software feed (`packages/<mgr>/<id>/` layout, `python3 -m ci.nest` workflow, source-type and naming rules, `feed_lookup.py`).
- **[anthropics/skills](https://github.com/anthropics/skills/tree/main/skills)** — Anthropic's official agent skills collection: `docx` / `pptx` / `xlsx` / `pdf` document skills, `webapp-testing`, `mcp-builder`, `web-artifacts-builder`, `skill-creator`, plus the Agent Skills spec (`spec/`) and a template (`template/`). Mostly Apache 2.0.
- **mx-space skills** — agent skills for the Mix Space ecosystem, indexed from [mx-space/core](https://github.com/mx-space/core) (official, `.claude/skills/`, e.g. `mx-core-local-auth` / `api-conventions` / `zod-patterns`) and [innei/skill](https://github.com/innei/skill) (e.g. `react-rerender-audit`). Most official ones target the core backend; for frontend maintenance, pick only the useful ones.

Clone the one you need from the index; delete it when done. Don't commit copies into this repo.

## Requirements

- macOS + Google Chrome with the target sites logged in
- Chrome: View → Developer → **Allow JavaScript from Apple Events**
- Terminal with Accessibility permission (for System Events keystrokes)

## Install

Copy a skill folder into your agent's skills directory (e.g. `~/.config/alma/skills/`).