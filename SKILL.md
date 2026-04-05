---
name: skill-installer-authoring
description: "Create or migrate repository installers to a standardized clone-and-symlink install.sh workflow with --clean support, README updates, and installer regression tests."
---

# Skill Installer Authoring

Use this skill when the user wants a repository installer script created, migrated, or standardized.

## When to Use
- The user asks to add an installer for a new repository.
- The user asks to migrate copy-based installation to clone + symlink installation.
- The user asks to normalize installer naming to `install.sh`.
- The user asks to add `--clean`, `--force`, or dry-run behavior for installer scripts.
- The user asks to add installer docs and regression tests.

## Do Not Use
- Generic app build/deploy pipelines unrelated to local OpenCode installer scripts.
- Package manager installers (apt/homebrew/choco) unless the user explicitly asks for those.
- Runtime debugging that is unrelated to installer behavior.

## Required Outcome
- Deliver a single normalized installer script named `install.sh`.
- Use clone + symlink installation as the default behavior.
- Support cleanup and overwrite flows (`--clean`, `--force`).
- Update `README.md` installer docs.
- Add installer regression tests under `tests/`.

## Installer Contract
- Script name must be `install.sh`.
- Installer must support:
  - `--clone-dir <path>`
  - `--force`
  - `--clean`
  - `--dry-run`
  - `--no-prompt`
- Installer should prompt for clone directory in interactive mode when not provided.
- Default clone directory should be `~/.local/share/opencode/sources/<repo-name>`.
- Existing clone path must be validated as a git repository (`.git` present).
- If clone path does not exist, clone from GitHub (`https://github.com/<owner>/<repo>.git`) using `--ref` for initial branch/tag.
- Install targets must be symlinks to files/directories in the clone.
- If target exists and differs:
  - fail unless `--force` or `--clean` is provided.
- `--clean` must remove installed targets and backup directories before relinking.
- `--dry-run` must print planned clone/link/remove actions without writing files.
- Output must include update guidance: `git -C <clone-dir> pull`.

## Archetypes

### Skill Bundle Installer
Use for repositories that install skills under `.opencode/skills`.

- Scope options: `project|user|both`
- Project target root: `<project>/.opencode/skills`
- User target root: `~/.config/opencode/skills`
- Backup roots for `--clean`:
  - `<project>/.opencode-install-backups/skills`
  - `~/.config/opencode-install-backups/skills`

### Command Bundle Installer
Use for repositories that install OpenCode command/agent files.

- Scope options: `project|global|ask`
- Project base: `<project>/.opencode`
- Global base: `~/.config/opencode`
- Typical targets: `agents/*.md`, `commands/*.md`
- Backup roots for `--clean`:
  - `<project>/.opencode-install-backups`
  - `~/.config/opencode-install-backups`

## Workflow
1. Inspect repository layout and classify installer archetype.
2. Implement or migrate `install.sh` to clone + symlink contract.
3. Remove legacy installer names unless user explicitly asks for compatibility wrappers.
4. Update `README.md` examples/options to match real script flags and behavior.
5. Add installer tests (`tests/install.test.sh` and `tests/run.sh`).
6. Run syntax checks and installer tests.
7. Report changed files, behavior changes, and verification commands/results.

## Testing Expectations
- Include tests for:
  - successful symlink install
  - failure when conflicting target exists (without `--force`)
  - replacement behavior with `--force`
  - cleanup behavior with `--clean` (including backup path cleanup)
  - dry-run behavior with missing clone path
- Keep tests self-contained using temp directories.

## Response Requirements
- Explain installer behavior changes in concrete terms (clone path, links, cleanup semantics).
- Reference exact changed files and key options.
- Include commands used to validate (`bash -n`, `bash tests/install.test.sh`).
- If any validation is skipped or fails, clearly state what remains.

## References
- `references/installer-standards.md`
- `references/test-checklist.md`
- `references/readme-checklist.md`
- `evals/evals.json`
