# Attribution

## Upstream

- Project: Planning with Files
- Copyright: 2026 Ahmad Adi
- License: MIT
- Repository: https://github.com/OthmanAdi/planning-with-files
- Source directory: `skills/planning-with-files`
- Exact source commit: `fcd8e8c6657043b540e92665af2dff56237aa221`
- Commit-pinned source: https://github.com/OthmanAdi/planning-with-files/tree/fcd8e8c6657043b540e92665af2dff56237aa221/skills/planning-with-files

The local source repository reported that exact commit. The upstream `LICENSE` file was copied without changing its copyright or license text.

## Files retained

This port retains the default and analytics templates, plan inventory documentation, and these helper families: `init-session`, `resolve-plan-dir`, `check-complete`, `set-active-plan`, and `attest-plan`, in their upstream shell and PowerShell forms. Upstream executable bits are preserved.

## Kimi port changes

- Generated a standalone `kimi.plugin.json` with Kimi metadata and invocation prompts.
- Rebuilt `SKILL.md` with Kimi-only frontmatter and explicit `${KIMI_SKILL_DIR}` path handling.
- Excluded lifecycle hook dispatchers, prompt injectors, stop gates, transcript catchup code, eval definitions, and host-specific loop integration.
- Removed original host tool restrictions, hook declarations, environment-variable dependencies, and installation paths.
- Made `task_plan.md` and `DESIGN.md` explicitly user-owned. New-file initialization is non-overwriting; later plan changes are proposed rather than directly applied by the agent.
- Routed subagent results to `progress.md` and design research to `## Design Context` in `findings.md`.
- Clarified that attestation is an optional local integrity marker, not automatic injection enforcement or proof of approval.
- Clarified standalone inventory and archive behavior without automatic hook processing.
- Added this attribution, `README.md`, the upstream MIT `LICENSE`, and a complete Simplified Chinese locale.

Kimi port metadata credits WestSen2, as recorded in `kimi.plugin.json`.
