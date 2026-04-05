# README Checklist for Installers

Update repository docs whenever installer behavior changes.

## Required Sections
- One-line install examples using `install.sh`.
- Local usage examples (`bash install.sh ...`).
- Options list synchronized with script flags.
- Installed target paths per scope.
- Update workflow (`git -C <clone-dir> pull`).

## Content Rules
- Use the real script name: `install.sh`.
- Prefer examples with `--clean` for migration-safe reinstalls.
- Explain prompt/default behavior for clone directory.
- Explain `--force` vs `--clean` semantics.
- Mention dry-run usage.

## Scope-Specific Notes

### Skill Repositories
- Document project and user targets:
  - `<project>/.opencode/skills/...`
  - `~/.config/opencode/skills/...`
- Mention backup cleanup paths for `--clean`.

### Command Repositories
- Document project/global targets under `.opencode`.
- Include final command usage example (for example `/orchestrate ...`).
- Mention backup cleanup paths for `--clean`.

## Consistency Checks
- Every documented flag exists in `install.sh` help text.
- Every sample command is runnable as written.
- Any removed legacy options are removed from docs.
