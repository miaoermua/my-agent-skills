# 远程技能索引

中文 | [English](INDEX.en.md)

本文件夹只存放**索引**，不包含任何 skill 的实际内容。以下技能托管在各自的远程仓库，按需克隆使用；用完可删。Agent 需要某项能力时，先查本索引，再按给出的地址克隆对应的 skill。

> 本文件夹仅索引、不落地：不要把远程仓库内容复制进来，也不要用 submodule 引入。

---

## artcraft-skills

- **是什么**：把 ArtCraft 套件（LightCraft RAW 修图 / FilmCraft 视频剪辑 / PhotoCraft 位图编辑）变成可脚本化、可被 AI 代办的自动化能力。同一套命令注册表提供三个等价入口：CLI、JSON-lines 控制通道、MCP 服务器。附带专家 agent 提示词、环境自检脚本 `craft_env.py`、控制通道客户端 `craft_ctl.py`（按 `--app` 自动适配三家认证差异）。
- **仓库**：https://github.com/miaoermua/artcraft-skills
- **按需使用**：
  ```sh
  git clone https://github.com/miaoermua/artcraft-skills /tmp/artcraft-skills
  cp -R /tmp/artcraft-skills/skills/artcraft-cli ~/.config/alma/skills/artcraft-cli
  ```
- **注意**：非官方 agent skill，ArtCraft 软件本体归 [storytold](https://github.com/storytold) 所有。

## pica-maker-skill

- **是什么**：帮 Agent 在 [pica-nest](https://github.com/miaoermua/pica-nest) 软件源里创建、更新、维护 Pica 软件包。覆盖 `packages/<mgr>/<id>/` 目录布局、`python3 -m ci.nest` 工作流、后端与 source 类型（`feed` / `github` / `url` / `archive`）选型、版本与命名规则，另有 `feed_lookup.py` 按架构查询 feed 包。包模板来自 pica-nest 本身，不在该仓库。
- **仓库**：https://github.com/miaoermua/pica-maker-skill
- **按需使用**：
  ```sh
  git clone https://github.com/miaoermua/pica-maker-skill /tmp/pica-maker-skill
  cp -R /tmp/pica-maker-skill ~/.config/alma/skills/pica-maker-skill
  ```

## anthropics/skills

- **是什么**：Anthropic 官方 agent skills 合集。每个 skill 一个自包含目录（`SKILL.md` + 脚本/资源），包括驱动 Claude 文档功能的 `docx` / `pptx` / `xlsx` / `pdf`，以及 `webapp-testing`、`mcp-builder`、`web-artifacts-builder`、`skill-creator` 等，大部分 Apache 2.0。仓库另含 Agent Skills 规范（`spec/`）和技能模板（`template/`），自己写 skill 时可作参考。
- **仓库**：https://github.com/anthropics/skills （skills 目录：https://github.com/anthropics/skills/tree/main/skills ）
- **按需使用**：
  ```sh
  git clone --depth 1 https://github.com/anthropics/skills /tmp/anthropic-skills
  cp -R /tmp/anthropic-skills/skills/skills/<skill-name> ~/.config/alma/skills/<skill-name>
  ```

