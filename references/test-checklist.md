# Installer Test Checklist

Use this checklist when authoring or migrating repository installers.

## Test Files
- `tests/install.test.sh`: installer regression tests
- `tests/run.sh`: thin runner that executes installer tests

## Minimum Regression Cases
1. Symlink install works from a local clone path.
2. Install fails when conflicting target exists and neither `--force` nor `--clean` is set.
3. `--force` replaces conflicting target(s).
4. `--clean` removes install targets and backup paths, then relinks.
5. `--dry-run` with missing clone path prints planned clone/link actions and does not write files.

## Test Implementation Notes
- Use `mktemp -d` for per-test temporary root.
- Never rely on user home or existing config state.
- Prefer helper assertions:
  - `assert_is_symlink_to`
  - `assert_path_exists`
  - `assert_path_missing`
  - `assert_command_fails`
  - `assert_contains`
- Keep tests deterministic and independent.

## Validation Commands
- Syntax checks:
  - `bash -n install.sh`
  - `bash -n tests/install.test.sh`
  - `bash -n tests/run.sh`
- Run tests:
  - `bash tests/install.test.sh`
  - or `bash tests/run.sh`

## Required Reporting
- Include pass/fail outcome and number of checks.
- If a command fails, include the important failure line and fix applied.
