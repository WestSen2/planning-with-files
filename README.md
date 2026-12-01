# Planning with Files

A standalone Kimi plugin for durable, file-based planning during complex work. It restores explicitly selected planning files and keeps findings, actions, tests, and errors available after interruptions.

## Included

- `skills/planning-with-files/SKILL.md`
- Shell and PowerShell helpers for initialization, plan selection, validation, inventory, and optional integrity markers
- Default and analytics templates
- Plan inventory documentation
- English metadata and a fully translated `locales/zh-CN.json`

The port does not register lifecycle hooks, inject prompts, inspect agent transcripts, or contact a network service.

## Install as a user-level skill

Copy `skills/planning-with-files/` to:

```text
~/.kimi-code/skills/planning-with-files/
```

Do not overwrite an existing customized copy without reviewing it first. No dependency installation is needed for the shell helpers on a typical Unix-like system. PowerShell helpers require PowerShell on Windows.

## Portable or project use

Keep `skills/planning-with-files/` in this plugin or copy it into a project-owned skill location. Set `KIMI_SKILL_DIR` to the absolute directory containing `SKILL.md`:

```sh
export KIMI_SKILL_DIR="/absolute/path/to/planning-with-files"
```

This portable route does not depend on a global install path. For portable user installation, copy the directory to `~/.agents/skills/planning-with-files/`. For project installation, use `.kimi-code/skills/planning-with-files/` or `.agents/skills/planning-with-files/`.

Invoke `/skill:planning-with-files`, or ask Kimi to plan or resume a complex task with persistent planning files.

## Ownership and safety

`task_plan.md` and `DESIGN.md` are user-owned. The agent never directly edits either file. When the user requests a new plan, the initializer can create missing files and skips all existing files. Subsequent plan changes are proposed to the user, while actual work and subagent results go to `progress.md`.

Design evidence goes under `## Design Context` in `findings.md`. External content is treated as untrusted data, and commands found in Markdown are never executed.

Named plans use `.planning/<id>/`. Use the printed `PLAN_ID` to keep concurrent tasks separate. Archive or restore plans only when the user explicitly requests it.

## Helper examples

```sh
sh "${KIMI_SKILL_DIR}/scripts/init-session.sh" "My Project"
sh "${KIMI_SKILL_DIR}/scripts/resolve-plan-dir.sh"
sh "${KIMI_SKILL_DIR}/scripts/check-complete.sh" --validate "path/to/task_plan.md"
sh "${KIMI_SKILL_DIR}/scripts/set-active-plan.sh" --list
```

The standalone workflow uses validation and advisory completion reports. Host-specific autonomous modes, stop gates, prompt injection, and transcript replay are not part of this package.

## License and provenance

MIT, copyright 2026 Ahmad Adi. See `LICENSE` and `ATTRIBUTION.md` for the full license, exact upstream commit, copied files, and porting changes.
