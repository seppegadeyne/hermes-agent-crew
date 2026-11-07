# Constraints

Last reviewed: 2026-11-07

## Floor (always enforced)
- No new suppressions (`# noqa`, `# type: ignore`), no bare `except:`.
- `pre_tool_call` stays total and constant-time; git runs only in `agents_git.py`; the malicious-filter test stays green.
- Read-only allowlist (`agents_config.READONLY_TOOLS`) widens only together with a test.
- No stubs or silent failures, no skipped or deleted tests without a reason in the commit message.
- No private paths, hostnames, credentials or telemetry; no hard-coded vendor or model.
- Behavior change means a `plugin.yaml` version bump and a `CHANGELOG.md` entry.
- This file is not weakened to make a change pass; tightening is fine.

## Enforced with numbers
| Dimension | Rule | Checked by | Runs at |
|---|---|---|---|
| Lint | zero errors | `uvx ruff@0.15.10 check .` | every change, CI |
| Tests | zero failures (204 pass, 1 skip today) | `python -m pytest -q` | every change, CI |
| Hermes compat | passes against oldest and `main` Hermes | `.github/workflows/ci.yml` (`hermes` job) | CI |
| Plugin validity | doctor and validate pass | `hermes plugins doctor . --ci && hermes plugins validate .` | before push |

## Measured, not yet enforced (ratchets)
| Metric | Today | Direction | Tolerance |
|---|---|---|---|
| `# noqa` / `# type: ignore` | 1 | must not grow | 0 |
| Skipped tests (`pytest.skip`, `skipif`, `mark.skip`) | 1 (conditional, per-launch provider routing) | must not grow | 0 |
| Passing tests | 204 | must not fall | 0 |

Commands: `git grep -nE "# noqa|# type: ignore" -- '*.py' | wc -l`; `git grep -nE "pytest.mark.skip|pytest.skip\(|skipif" -- tests | wc -l`; `python -m pytest -q`.

## Exceptions
| ID | Rule | Path | Reason | Expires |
|---|---|---|---|---|
