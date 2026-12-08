# my-agent-skills

中文 | [English](README.en.md)

个人 agent 技能合集 — 用 Chrome 登录态驱动网页版 LLM，外加一个配套技能仓库索引。

## 本仓库内的技能

### [ask-gpt-via-chrome](ask-gpt-via-chrome/SKILL.md)

通过用户在 Chrome 里的登录态调用 ChatGPT（chatgpt.com）。自动收集本地上下文、写入输入框、轮询直到生成完成，提取回复和会话 URL 并持久化保存。

### [ask-llms-via-chrome](ask-llms-via-chrome/SKILL.md)

通过用户在 Chrome 里已登录的标签页调用 豆包 / DeepSeek / Gemini / 千问。免费的多模型问答——默认单模型（只问指定的那个），仅在明确要求时才做跨模型对比。追问复用已有会话，只有全新/大型项目才开新会话。与 ask-gpt-via-chrome 相互独立。

## 配套技能索引：[`remote-skills/`](remote-skills/)

有些技能放在各自的独立仓库里，刻意**不**复制进本仓库（也不用子模块引入）。本仓库只保留一个纯索引文件夹——[`remote-skills/`](remote-skills/)（索引文件：[中文](remote-skills/INDEX.zh.md) / [English](remote-skills/INDEX.en.md)，默认中文）——告诉 agent 每个远程技能是干什么的、仓库地址在哪、以及需要时怎么克隆。当前收录：

- **[artcraft-skills](https://github.com/miaoermua/artcraft-skills)** — 把 ArtCraft 套件（LightCraft RAW 修图 / FilmCraft 视频剪辑 / PhotoCraft 位图编辑）变成可脚本化、可被 AI 代办的自动化能力，提供 CLI、JSON-lines 控制通道、MCP 服务器三个等价入口。非官方 skill，软件本体归 [storytold](https://github.com/storytold) 所有。
- **[pica-maker-skill](https://github.com/miaoermua/pica-maker-skill)** — 帮 Agent 在 [pica-nest](https://github.com/miaoermua/pica-nest) 软件源里创建/更新/维护 Pica 软件包（`packages/<mgr>/<id>/` 布局、`python3 -m ci.nest` 工作流、source 类型与命名规则、`feed_lookup.py` 查询脚本）。
- **[anthropics/skills](https://github.com/anthropics/skills/tree/main/skills)** — Anthropic 官方 agent skills 合集：`docx` / `pptx` / `xlsx` / `pdf` 文档技能、`webapp-testing`、`mcp-builder`、`web-artifacts-builder`、`skill-creator` 等，另含 Agent Skills 规范（`spec/`）和技能模板（`template/`）。大部分 Apache 2.0。
- **mx-space skills** — Mix Space 生态相关技能索引：[mx-space/core](https://github.com/mx-space/core) 官方（`.claude/skills/`，如 `mx-core-local-auth` / `api-conventions` / `zod-patterns`）+ [innei/skill](https://github.com/innei/skill)（如 `react-rerender-audit`）。官方多数面向 core 后端，前端维护只挑有用的用。

需要时从索引里克隆对应技能，用完可删；不要把副本 commit 进本仓库。

## 环境要求

- macOS + Google Chrome，且目标网站已登录
- Chrome：视图 → 开发者 → **允许来自 Apple 事件的 JavaScript**
- 终端需授予辅助功能（Accessibility）权限（用于 System Events 模拟按键）

## 安装

把技能文件夹复制到你的 agent 技能目录（如 `~/.config/alma/skills/`）。