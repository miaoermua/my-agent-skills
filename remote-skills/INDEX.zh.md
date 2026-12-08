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

## mx-space skills（官方 + innei）

Mix Space 生态相关的 agent skills，来自两个远程仓库。**注意**：官方仓库大部分 skill 面向 core 后端（NestJS / Drizzle），维护前端主题时只有一小部分有用。

### mx-space/core 官方（`.claude/skills/`）

仓库：https://github.com/mx-space/core （skills 位于 `.claude/skills/`，也可经 [skills.sh](https://skills.sh/mx-space/core) 浏览）

对**前端/主题维护**有帮助的：

- `mx-core-local-auth` — 本地验证 UI/API 遇到登录墙 / 401 / `AUTH_NOT_LOGGED_IN` 时，创建临时 owner session，验证完删除（仅限本地开发库）
- `api-conventions` — Mix Space API 设计约定（`@ApiController`、`@Auth` 等），核对契约/数据形状时的权威参考
- `zod-patterns` — Mix Space 项目的 Zod schema 模式（DTO、请求校验），与 api-conventions 配套
- `mxs-cli-ai-author` — 通过 `packages/cli` 或 `mxs` 二进制检查/起草/发布/管理博客内容

面向 core 后端工程、前端维护基本用不上的：`create-module`、`create-e2e-test`、`run-test`、`release-core`、`mx-pg-controller-migration`、`mx-migration-author`、`mx-review`。

按需使用：

```sh
# 官方方式（skills.sh）
npx skills add https://github.com/mx-space/core --skill mx-core-local-auth
# 或直接克隆仓库取 .claude/skills/<name>
git clone --depth 1 https://github.com/mx-space/core /tmp/mx-core
cp -R /tmp/mx-core/.claude/skills/<skill-name> ~/.config/alma/skills/<skill-name>
```

### innei/skill（个人踩坑积累）

仓库：https://github.com/innei/skill （skills 按 automation / content / infrastructure / research / writing 分类）

对**前端维护**可能有用的：

- `automation/react-rerender-audit` — React 页面过度重渲染的审计方法，从外部测量渲染次数（"什么都跟着重渲染"的性能问题）
- `infrastructure/ci-smoke-needs-real-deps` — CI 冒烟测试因缺少外部依赖（PostgreSQL/Redis 等）起不来的修法
- `infrastructure/mx-space-remote-translation-audit` — 审计远端部署的翻译数据（ssh + docker exec 进 Postgres），需要自己部署的 mx-space 实例
- `infrastructure/mx-space-remote-db-access` — 远端 mx-space 实例的数据库访问，场景较窄

按需使用：

```sh
git clone --depth 1 https://github.com/innei/skill /tmp/innei-skill
cp -R /tmp/innei-skill/skills/infrastructure/mx-space-remote-db-access ~/.config/alma/skills/
```

