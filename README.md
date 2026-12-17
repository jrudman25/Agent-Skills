# Agent-Skills

A collection of Devin agent skills and an optional cloud-only rules plugin.

## Repository layout

The repository contains two Devin plugins:

```text
.devin-plugin/plugin.json
skills/
  codebase-review/SKILL.md
  find-skills/SKILL.md
  frontend-design/SKILL.md
  grill-me/SKILL.md
  production-ready/SKILL.md
  redesign/SKILL.md
  taste/SKILL.md
  update-docs/SKILL.md
agent-rules/
  .devin-plugin/plugin.json
  AGENTS.md
```

- `agent-skills` provides the skills under `skills/` and is not platform-restricted.
- `agent-rules` provides an opinionated `AGENTS.md` for Devin Cloud sessions only (`platforms: ["cloud"]`).

Local sessions continue to use their normal global and project `AGENTS.md` files; the `agent-rules` plugin does not load locally.

The cloud rules are specific to my setup and preferences. Review and adapt them before installing the rules plugin; installing it as-is may change your agent's behavior in ways you do not expect.

Some skills reference other skills. When installing skills individually, install the referenced skills as well or adjust those references for your setup.

## Installation

Install the skills plugin:

```bash
devin plugins install jrudman25/Agent-Skills
```

Optionally install the cloud-only rules plugin:

```bash
devin plugins install jrudman25/Agent-Skills#agent-rules
```

You can also add either source through **Customize → Plugins → Add plugin → From repository**. For the rules plugin, use `agent-rules` as the repository subdirectory.

To install individual skills manually, copy their `skills/<name>` directories into the Devin skills directory:

- Windows: `%APPDATA%\devin\skills`
- macOS/Linux: `~/.config/devin/skills`

## Skills

### `codebase-review`
Performs a thorough codebase review covering code quality, security vulnerabilities, performance, and architecture. Does not cover requests about launch, deployment, shipping, or production-readiness verdicts, use `production-ready` for these questions instead. Output is a priority-ordered action list (`TODO.md`) grouped by severity; no code is changed unless specified.

### `find-skills`
Researches, audits, compares, and recommends installable agent skills. Triggers on asks to find a skill, recommend skills, compare skill options, extend agent capabilities, or decide whether a recurring workflow should become a skill. Skills will not be installed unless requested.

### `frontend-design`
Aids the creation of distinctive, production-grade frontend interfaces with high design quality. Helps agents generate creative, polished code and UI design that avoids generic AI (or "AI slop") aesthetics. Code will likely be changed unless otherwise specified.

### `grill-me`
Has an agent ask a flurry of questions to ensure user intent is understood. Will grill the user relentlessly about a plan, decision, or idea. Reduces the likelihood that the user and agent are on different pages and work has to be undone. No code is changed unless directly specified.

### `production-ready`
Audits a web application for production readiness across correctness, security, privacy, data integrity, reliability, observability, performance, accessibility, public-site integrity, SEO, and operations. This skill is long and will likely burn a lot of usage, so use sparingly and only when you really need to do a thorough production-readiness check. Output is a priority-ordered action list (`TODO.md`) grouped by severity; no code is changed unless directly specified.

### `update-docs`
Update relevant project documentation such as `README.md`, `AGENTS.md`, and `TODO.md` from verified repository state while preserving useful existing content. Will not update application code, only documentation.

### `taste`
Create or meaningfully change the visual design of brand-heavy web surfaces. Use with `frontend-design`; when modifying an existing surface, also use `redesign`. Is not meant for use with dashboards, admin tools, dense product UI, bug fixes, copy or wiring changes that keep the current design, or nonvisual frontend work. Code may be changed depending on what you ask the agent to do.

### `redesign`
Guides a frontend redesign of an existing website or application. Aims to upgrade UI without breaking its brand, functionality, routes, analytics, or accessibility. Use with `frontend-design` for all redesigns, and also use `taste` for existing brand-heavy marketing surfaces. Not meant to be used for bug fixes, copy edits, small single-component styling corrections, or nonvisual refactoring that preserves the current interface. Code may be changed depending on what you ask the agent to do.

## License

MIT
