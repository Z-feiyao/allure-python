# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

allure-python is a monorepo of 7 Python packages providing Allure Report integrations for Python test frameworks (pytest, behave, robotframework, pytest-bdd, nose2). It is a pure Python library with no services, databases, or Docker dependencies.

### Environment Setup

- Python 3.12 is pre-installed. Dependencies install to `~/.local/` via pip (user-level).
- `~/.local/bin` must be on PATH (already configured in `~/.bashrc`).
- Use `--no-build-isolation` when installing editable packages, because `setup.py` files import `pkg_resources` which is unavailable in pip's isolated build environments on Python 3.12+.

### Key Commands

All commands should be run from the repo root (`/workspace`):

| Task | Command |
|------|---------|
| Install all deps | `pip install --no-build-isolation -r requirements/all.txt` |
| Run all tests | `TEST_TMP=/tmp ALLURE_INDENT_OUTPUT=yep poe tests` |
| Run linter | `poe linter` |
| Run per-package tests | `cd <package-dir> && poe tests` |

### Version Compatibility Gotchas

- **pytest**: Must use `pytest<8` because `pytest-lazy-fixture==0.6.3` (a test dependency) is incompatible with pytest 8+. The CI matrix tests Python 3.7–3.11 only.
- **behave**: Must use `behave<1.3` because behave 1.3+ removed `matchers.step_matcher` which the test runner references.
- After running the update script, verify compatible versions: `pip show pytest behave` should show pytest 7.x and behave 1.2.x.

### Test Results Expectations

- 347/348 tests pass. The single known failure is `tests/allure_pytest/externals/pytest_xdist/pytest_xdist_select_test.py::test_xdist_and_select_test_by_bdd_label` — a pre-existing xdist subprocess issue where editable installs aren't visible.
- Linter (`poe linter`) reports pre-existing E721 and A005 warnings in the source code.

### Running a Standalone Allure Test

When running allure-pytest outside the repo test suite, disable `allure_pytest_bdd` to avoid option conflicts:
```
pytest test_file.py -p allure_pytest -p no:allure_pytest_bdd --alluredir=./results -v
```

### Environment Variables for Tests

- `TEST_TMP=/tmp` — temp directory for test artifacts
- `ALLURE_INDENT_OUTPUT=yep` — enables indented JSON output for readability
