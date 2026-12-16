# Agent-Skills

A collection of Devin agent skills and a global `AGENTS.md` rules file used in my own setup.

## Repository layout

Skills use the bare skills-plugin layout:

```text
skills/
  codebase-review/SKILL.md
  find-skills/SKILL.md
  frontend-design/SKILL.md
  grill-me/SKILL.md
  production-ready/SKILL.md
  redesign/SKILL.md
  taste/SKILL.md
  update-docs/SKILL.md
```

The root `AGENTS.md` is an opinionated global rules file. When this repository is installed as a plugin, Devin also loads that file as always-on plugin rules.

`AGENTS.md` is specific to my setup and preferences. Review and adapt it before using it; installing it as-is may change your agent's behavior in ways you do not expect.

When installing skills individually, note that some skills reference other skills. Install the referenced skills as well, or adjust those references for your setup.

## Installation

Install all skills as a Devin plugin:

```bash
devin plugins install jrudman25/Agent-Skills
```

To install individual skills manually, copy their `skills/<name>` directories into the Devin skills directory:

- Windows: `%APPDATA%\devin\skills`
- macOS/Linux: `~/.config/devin/skills`

To use the global rules file without installing the plugin, copy `AGENTS.md` to:

- Windows: `%APPDATA%\devin\AGENTS.md`
- macOS/Linux: `~/.config/devin/AGENTS.md`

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
