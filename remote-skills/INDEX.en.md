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