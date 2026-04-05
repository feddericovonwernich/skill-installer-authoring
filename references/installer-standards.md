# Installer Standards

This reference defines the expected installer behavior for repositories in this workspace.

## Naming
- Primary script name: `install.sh`
- Do not keep legacy names (`install_skill.sh`, `install_skills.sh`) unless explicitly requested.

## Behavioral Baseline
- Installer performs clone + symlink setup.
- Installer is idempotent when targets already point to the expected source.
- Installer prints update hint: `git -C <clone-dir> pull`.

## Recommended Flags
- `--scope <...>`: install scope for project/global/user variants.
- `--path` or `--project-dir`: project root when needed.
- `--clone-dir <path>`: local source checkout path.
- `--repo <owner/name>`: repository to clone.
- `--ref <git-ref>`: initial branch/tag/commit for clone.
- `--force`: replace conflicting installed targets.
- `--clean`: remove installed targets and backup paths before linking.
- `--dry-run`: print actions without writing.
- `--no-prompt`: disable interactive prompts.

## Clone Directory Flow
1. If `--clone-dir` is provided, use it.
2. Else if `--no-prompt` or non-interactive, use default:
   - `~/.local/share/opencode/sources/<repo-name>`
3. Else prompt user with the default path.

Validation rules:
- If directory exists, require `<clone-dir>/.git`.
- If missing and not dry-run, run clone:
  - `git clone --branch <ref> https://github.com/<repo>.git <clone-dir>`

## Linking Rules
- Symlink installed targets to clone sources with `ln -s`.
- If target is already a link to expected source, treat as success.
- If target exists and differs:
  - fail unless `--force` or `--clean`.
- If `--clean` is set:
  - remove install targets first
  - remove backup directories
  - then relink

## Scope Archetypes

### Skill Repositories
- Targets under `.opencode/skills/<skill-name>` and/or `~/.config/opencode/skills/<skill-name>`.
- For multi-skill repos, detect each top-level `<dir>/SKILL.md`.

### Command Repositories
- Targets under `.opencode/agents/*.md` and `.opencode/commands/*.md`.
- Common scopes: `project|global|ask`.

## Dry-Run Expectations
- Must print each action with `[dry-run]` prefix.
- Must not create directories, clone repos, remove paths, or create links.
- For discovery-based installs where clone does not exist yet, print planned high-level linking behavior.

## Safety Checks
- Detect and reject source == target link attempts.
- Always quote paths in shell operations.
- Fail with explicit remediation text (for example: "re-run with --force or --clean").
