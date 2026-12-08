# Remote Skills Index

[中文](INDEX.zh.md) | English

This folder holds an **index only** — no skill content is vendored here. The skills below live in their own remote repositories; clone them on demand when you actually need them, and delete them when done. When an agent needs one of these capabilities, consult this index first, then clone the skill from the address given.

> Index-only, nothing vendored: do not copy remote repo contents into this folder, and do not add them as submodules.

---

## artcraft-skills

- **What it is**: Turns the ArtCraft suite (LightCraft RAW photo editing / FilmCraft video editing / PhotoCraft bitmap editing) into scriptable, AI-drivable automation. Three equivalent entry points over the same command registry: CLI, JSON-lines control channel, and MCP server. Includes an expert agent prompt, a `craft_env.py` environment self-check, and a `craft_ctl.py` control-channel client that adapts to each app's auth style automatically.
- **Repo**: https://github.com/miaoermua/artcraft-skills
- **On-demand use**:
  ```sh
  git clone https://github.com/miaoermua/artcraft-skills /tmp/artcraft-skills
  cp -R /tmp/artcraft-skills/skills/artcraft-cli ~/.config/alma/skills/artcraft-cli
  ```
- **Note**: Unofficial agent skill; the ArtCraft software itself belongs to [storytold](https://github.com/storytold).

## pica-maker-skill

- **What it is**: Helps an agent create, update, and maintain Pica packages in the [pica-nest](https://github.com/miaoermua/pica-nest) software feed. Covers the `packages/<mgr>/<id>/` layout, the `python3 -m ci.nest` workflow, backend and source-type (`feed` / `github` / `url` / `archive`) selection, version and naming rules, plus a `feed_lookup.py` script for querying feed packages by architecture. Package templates come from pica-nest itself, not from this repo.
- **Repo**: https://github.com/miaoermua/pica-maker-skill
- **On-demand use**:
  ```sh
  git clone https://github.com/miaoermua/pica-maker-skill /tmp/pica-maker-skill
  cp -R /tmp/pica-maker-skill ~/.config/alma/skills/pica-maker-skill
  ```

## anthropics/skills

- **What it is**: Anthropic's official collection of agent skills. Each skill is a self-contained folder (`SKILL.md` + scripts/resources) — including the document skills behind Claude's file features (`docx` / `pptx` / `xlsx` / `pdf`), plus `webapp-testing`, `mcp-builder`, `web-artifacts-builder`, `skill-creator`, and more. Mostly Apache 2.0. The repo also carries the Agent Skills specification (`spec/`) and a skill template (`template/`) — handy references when authoring your own skills.
- **Repo**: https://github.com/anthropics/skills (skills folder: https://github.com/anthropics/skills/tree/main/skills )
- **On-demand use**:
  ```sh
  git clone --depth 1 https://github.com/anthropics/skills /tmp/anthropic-skills
  cp -R /tmp/anthropic-skills/skills/skills/<skill-name> ~/.config/alma/skills/<skill-name>
  ```

## mx-space skills (official + innei)

Agent skills for the Mix Space ecosystem, from two remote repos. **Note**: most official skills target the core backend (NestJS / Drizzle); only a few are useful for frontend/theme maintenance.

### mx-space/core official (`.claude/skills/`)

Repo: https://github.com/mx-space/core (skills live in `.claude/skills/`; also browsable on [skills.sh](https://skills.sh/mx-space/core))

Useful for **frontend/theme maintenance**:

- `mx-core-local-auth` — creates a short-lived local owner session when UI/API verification hits a login gate, 401, or `AUTH_NOT_LOGGED_IN`; remove it after verification (local dev database only)
- `api-conventions` — Mix Space API design conventions (`@ApiController`, `@Auth`, etc.); an authoritative reference for contract / data-shape checks
- `zod-patterns` — Zod schema patterns for the Mix Space project (DTOs, request validation); pairs with api-conventions
- `mxs-cli-ai-author` — inspect/draft/publish/manage blog content via `packages/cli` or the `mxs` binary

Core-backend skills, mostly irrelevant for frontend maintenance: `create-module`, `create-e2e-test`, `run-test`, `release-core`, `mx-pg-controller-migration`, `mx-migration-author`, `mx-review`.

On-demand use:

```sh
# Official route (skills.sh)
npx skills add https://github.com/mx-space/core --skill mx-core-local-auth
# Or clone the repo and pick from .claude/skills/<name>
git clone --depth 1 https://github.com/mx-space/core /tmp/mx-core
cp -R /tmp/mx-core/.claude/skills/<skill-name> ~/.config/alma/skills/<skill-name>
```

### innei/skill (personal, battle-tested)

Repo: https://github.com/innei/skill (skills grouped under automation / content / infrastructure / research / writing)

Possibly useful for **frontend maintenance**:

- `automation/react-rerender-audit` — audits excessive React re-renders by measuring render counts from the outside ("everything re-renders" perf problems)
- `infrastructure/ci-smoke-needs-real-deps` — fixes CI smoke tests that fail because external deps (PostgreSQL/Redis etc.) are missing from the pipeline
- `infrastructure/mx-space-remote-translation-audit` — audits translation data on a remote deployment (ssh + docker exec into Postgres); requires your own mx-space instance
- `infrastructure/mx-space-remote-db-access` — database access for a remote mx-space instance; narrow use case

On-demand use:

```sh
git clone --depth 1 https://github.com/innei/skill /tmp/innei-skill
cp -R /tmp/innei-skill/skills/infrastructure/mx-space-remote-db-access ~/.config/alma/skills/
```