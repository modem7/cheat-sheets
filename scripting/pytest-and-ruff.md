# pytest and Ruff
pytest runs Python tests; Ruff lints and formats Python code. Both read `pyproject.toml`. Project and environment handling is in [Python and uv](python-uv.md). Written against pytest 9.2, pytest-cov 7.1 and Ruff 0.17.

Documentation: [pytest docs](https://docs.pytest.org/en/stable/), [pytest-cov docs](https://pytest-cov.readthedocs.io/en/latest/), [Ruff docs](https://docs.astral.sh/ruff/)

## Install
COMMAND | DESCRIPTION
---|---
`uv add --dev pytest pytest-cov ruff` | Add to a uv project, then prefix commands with `uv run`
`pip install pytest pytest-cov ruff` | Install into an active venv
`pytest --version` / `ruff version` | Verify
`python -m pytest` | Like `pytest`, but also puts the current directory on `sys.path`

## Selecting Tests
pytest collects `test_*.py` and `*_test.py` files, `test*` functions and `Test*` classes by default.

COMMAND | DESCRIPTION
---|---
`pytest` | Run everything under `testpaths` or the current directory
`pytest tests/test_app.py` | One file (or directory)
`pytest tests/test_app.py::test_add` | One test
`pytest tests/test_app.py::TestCart::test_total` | One method
`pytest 'tests/test_app.py::test_add[twos]'` | One parametrised case
`pytest -k 'add or remove'` | Names matching an expression (case-insensitive substrings)
`pytest -k 'not slow'` | Names not matching
`pytest -m slow` / `-m 'not slow'` | By marker
`pytest --deselect tests/test_app.py::test_add` | Skip one test
`pytest --ignore=tests/integration` | Do not collect a path
`pytest --co -q` | List tests without running them

## Output
COMMAND | DESCRIPTION
---|---
`pytest -v` / `-vv` | One line per test; fuller assertion diffs
`pytest -q` | Quieter
`pytest -s` | Do not capture `stdout` and `stderr`
`pytest -rA` | Summary line for every result (default `-rfE`: failures and errors)
`pytest -l` | Show local variables in tracebacks
`pytest --tb=short` | Traceback style: `auto`, `long`, `short`, `line`, `native`, `no`
`pytest --durations=10` | 10 slowest setups and tests (`0` for all)
`pytest --log-cli-level=INFO` | Show log records live
`pytest --junitxml=report.xml` | JUnit XML report for CI

## Failures and Debugging
COMMAND | DESCRIPTION
---|---
`pytest -x` | Stop at the first failure
`pytest --maxfail=3` | Stop after 3 failures
`pytest --lf` | Rerun last failures (all tests if none failed)
`pytest --ff` | Run last failures first, then the rest
`pytest --nf` | Run new files first
`pytest --sw` | Stop on failure and resume there next run
`pytest --pdb` | Open the debugger on failure
`pytest --trace` | Open the debugger at the start of each test
`pytest --setup-show` | Show fixture setup and teardown order
`pytest --cache-clear` | Forget last-failed and other cached state

`breakpoint()` in code also drops into the debugger.

EXIT CODE | MEANING
---|---
`0` | All passed
`1` | Some tests failed
`2` | Interrupted
`3` | Internal error
`4` | Command-line usage error
`5` | No tests collected
`6` | `--max-warnings` exceeded

## Assertions
```python
import pytest

def test_values():
    assert 0.1 + 0.2 == pytest.approx(0.3)

def test_error():
    with pytest.raises(ValueError, match="bad"):   # match is a regex search
        raise ValueError("bad input")
```

## Fixtures
A test receives a fixture by naming it as an argument. Code after `yield` is teardown. Fixtures in `conftest.py` are available to that directory and below, without an import.

```python
# tests/conftest.py
import pytest

@pytest.fixture(scope="session")   # function (default), class, module, package, session
def config():
    return {"retries": 3}

@pytest.fixture
def client(config):                # fixtures can use fixtures
    conn = {"open": True, **config}
    yield conn
    conn["open"] = False           # teardown

@pytest.fixture(autouse=True)      # applies to every test in scope
def test_env(monkeypatch):
    monkeypatch.setenv("APP_ENV", "test")

@pytest.fixture(params=["sqlite", "postgres"])
def backend(request):              # tests using it run once per param
    return request.param
```

FIXTURE | PROVIDES
---|---
`tmp_path` | A per-test temporary directory (`pathlib.Path`)
`tmp_path_factory` | Temporary directories for wider scopes
`monkeypatch` | Patch attributes, environment variables, `sys.path` and working directory; undone afterwards
`capsys` / `capfd` | Captured output (`.readouterr()`), at `sys` or file-descriptor level
`caplog` | Captured log records
`recwarn` | Recorded warnings
`request` | Information about the requesting test, and `request.param`

COMMAND | DESCRIPTION
---|---
`pytest --fixtures` | List available fixtures (`-v` includes `_` names)
`pytest --fixtures-per-test` | Fixtures used by each test

## Parametrize
```python
import pytest

@pytest.mark.parametrize(
    ("a", "b", "want"),
    [
        (1, 2, 3),
        pytest.param(2, 2, 4, id="twos"),
        pytest.param(1, 1, 3, marks=pytest.mark.xfail(reason="known bug")),
    ],
)
def test_add(a, b, want):
    assert a + b == want
```
Stacked `parametrize` decorators run every combination. `indirect=True` passes each value to a fixture of the same name as `request.param`.

## Markers
MARKER | EFFECT
---|---
`@pytest.mark.skip(reason="...")` | Never run
`@pytest.mark.skipif(sys.platform == "win32", reason="...")` | Skip on a condition
`@pytest.mark.xfail(reason="...", strict=True)` | Expected to fail; with `strict`, passing is a failure
`@pytest.mark.usefixtures("client")` | Use a fixture without an argument
`@pytest.mark.filterwarnings("ignore::DeprecationWarning")` | Warning filter for one test
`@pytest.mark.slow` | Custom marker: register it in `markers`

COMMAND | DESCRIPTION
---|---
`pytest --markers` | List registered markers
`pytest --strict-markers` | Error on unregistered markers
`pytest.skip("reason")` | Skip from inside a test
`pytest.importorskip("numpy")` | Skip if a module is missing

## Coverage (pytest-cov)
COMMAND | DESCRIPTION
---|---
`pytest --cov=PACKAGE` | Measure a package or path
`pytest --cov` | Use the sources in the coverage config
`pytest --cov=PACKAGE --cov-branch` | Branch coverage too
`pytest --cov --cov-report=term-missing` | Show missed line numbers
`pytest --cov --cov-report=term-missing:skip-covered` | Hide fully covered files
`pytest --cov --cov-report=html` | HTML report in `htmlcov/`
`pytest --cov --cov-report=xml` | `coverage.xml` for CI (`json`, `lcov` also exist)
`pytest --cov --cov-fail-under=90` | Fail below a total percentage
`pytest --cov --cov-append` | Add to earlier data instead of replacing it
`pytest --no-cov` | Disable coverage (useful when debugging)

## pytest Config
`[tool.pytest]` uses native TOML types and needs pytest 9.0 or later; older versions use `[tool.pytest.ini_options]`. A `pytest.toml` or `pytest.ini` file takes precedence over `pyproject.toml`.

```toml
[tool.pytest]
minversion = "9.0"
testpaths = ["tests"]
pythonpath = ["src"]
addopts = ["-ra", "--strict-markers"]
markers = ["slow: slow tests"]
strict_xfail = true
filterwarnings = ["error"]          # warnings become failures

[tool.coverage.run]
branch = true
source = ["PACKAGE"]

[tool.coverage.report]
show_missing = true
skip_covered = true
fail_under = 90
exclude_also = ["if TYPE_CHECKING:"]
```

COMMAND | DESCRIPTION
---|---
`pytest -c FILE` | Use a specific config file
`pytest -o addopts=` | Override one setting (here, clear `addopts`)
`PYTEST_ADDOPTS='-x -q' pytest` | Extra options from the environment

## Ruff Check (Lint)
COMMAND | DESCRIPTION
---|---
`ruff check` | Lint the current directory
`ruff check src tests` | Lint paths
`ruff check --watch` | Re-lint on change
`ruff check --statistics` | Count violations per rule
`ruff check --output-format=concise` | One line each (also `full`, `grouped`, `json`, `junit`, `github`, `gitlab`, `sarif`)
`ruff check --show-files` | Files that would be checked
`ruff check --show-settings` | Resolved settings, including enabled rules
`ruff check --exit-zero` | Report but exit `0`
`ruff rule F401` | Explain a rule
`ruff linter` | List rule prefixes and their origins
`ruff clean` | Delete Ruff caches

`ruff check` exits `0` when clean (or all violations were fixed), `1` when violations remain and `2` on a configuration, option or internal error.

## Fixes
Plain `--fix` applies safe fixes only. Unsafe fixes can change behaviour or remove comments, so review the diff.

COMMAND | DESCRIPTION
---|---
`ruff check --diff` | Preview fixes without writing
`ruff check --fix` | Apply safe fixes
`ruff check --unsafe-fixes --diff` | Preview including unsafe fixes
`ruff check --fix --unsafe-fixes` | Apply unsafe fixes too
`ruff check --fix --show-fixes` | List what was fixed
`ruff check --fix --exit-non-zero-on-fix` | Fail if anything was changed

`lint.extend-safe-fixes` and `lint.extend-unsafe-fixes` reclassify rules; `lint.fixable` and `lint.unfixable` control which rules may be fixed.

## Rule Selection and Ignores
The defaults cover far more than Pyflakes (`F`), including rules from `B`, `UP`, `RUF` and `I`. `select` replaces the defaults; `extend-select` adds to them.

PREFIX | RULES
---|---
`E`, `W` | pycodestyle
`F` | Pyflakes
`I` | isort (import sorting)
`B` | flake8-bugbear
`UP` | pyupgrade
`SIM` | flake8-simplify
`S` | flake8-bandit (security)
`PT` | flake8-pytest-style
`RUF` | Ruff's own rules

COMMAND | DESCRIPTION
---|---
`ruff check --select F,I` | Only these rules
`ruff check --extend-select S` | Add to the configured set
`ruff check --ignore E501` | Turn rules off
`ruff check --per-file-ignores 'tests/*:S101'` | Ignore by path
`ruff check --ignore-noqa` | Report suppressed violations too
`ruff check --add-noqa` | Add `# noqa` to every current violation (edits files)
`ruff check --add-ignore` | Same, using `# ruff: ignore[CODE]`

COMMENT | SCOPE
---|---
`# noqa: F401` | That line (bare `# noqa` silences every rule)
`# ruff: ignore[F401]` | That line, or the statement below when on its own line
`# ruff: disable[F401]` then `# ruff: enable[F401]` | A block
`# ruff: file-ignore[F401]` | The whole file
`# ruff: noqa` | The whole file, all rules

## Ruff Format
COMMAND | DESCRIPTION
---|---
`ruff format` | Format files in place
`ruff format --check` | Exit `1` if anything would change (CI)
`ruff format --diff` | Show changes without writing
`ruff format --range 10-20 FILE.py` | Format part of one file
`ruff check --select I --fix && ruff format` | Sort imports, then format (`format` does not sort)

`# fmt: off` and `# fmt: on` protect a block of statements; `# fmt: skip` protects one. Avoid lint rules that fight the formatter, such as `W191`, `E117`, `COM812` and `Q000` to `Q004`.

## Ruff Config
In one directory, `.ruff.toml` beats `ruff.toml`, which beats `pyproject.toml`. The closest file wins and parent settings are not merged unless named in `extend`. In `ruff.toml`, drop the `tool.ruff` prefix.

```toml
[tool.ruff]
line-length = 100                   # default 88
target-version = "py311"            # inferred from requires-python if unset
extend-exclude = ["migrations"]

[tool.ruff.lint]
extend-select = ["S", "PT"]
ignore = ["E501"]

[tool.ruff.lint.per-file-ignores]
"tests/**" = ["S101"]               # allow assert in tests
"__init__.py" = ["F401"]

[tool.ruff.format]
quote-style = "double"              # default
docstring-code-format = true        # default false
```

COMMAND | DESCRIPTION
---|---
`ruff check --config path/to/ruff.toml` | Use a specific file
`ruff check --config "line-length = 120"` | Override one setting
`ruff check --isolated` | Ignore all config files
`ruff config lint.select` | Describe a setting

## pre-commit
Run the lint hook with `--fix` before the formatter. Setup and usage are in [pre-commit](pre-commit.md).

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.17.8
    hooks:
      - id: ruff-check
        args: [--fix]
      - id: ruff-format
```

## CI
```yaml
# GitHub Actions
name: test
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: astral-sh/ruff-action@v4.1.0      # runs ruff check
      - run: ruff format --check
      - uses: actions/setup-python@v7
        with:
          python-version: "3.12"
      - run: pip install -e . pytest pytest-cov
      - run: pytest --cov --cov-report=term-missing
```
`ruff-action` leaves `ruff` on `PATH` for later steps. It takes the Ruff version from `pyproject.toml` if pinned there, otherwise the latest. Without the action, `ruff check --output-format=github` gives inline annotations.

## See Also
- [Python and uv](python-uv.md)
- [pip and pipx](pip-and-pipx.md)
- [pre-commit](pre-commit.md)
