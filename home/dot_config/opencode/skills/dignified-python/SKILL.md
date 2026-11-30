---
name: dignified-python
description:
  Python coding standards with automatic version detection. Use when writing, reviewing, or
  refactoring Python to ensure adherence to LBYL exception handling patterns, modern type syntax
  (list[str], str | None), pathlib operations, ABC-based interfaces, absolute imports, and explicit
  error boundaries at CLI level. Also provides production-tested code smell patterns from Dagster
  Labs for API design, parameter complexity, and code organization. Essential for maintaining erk's
  dignified Python standards.
---

# Dignified Python Coding Standards

## When to Use This Skill vs. Others

| If User Says...       | Use                               | Why                         |
| --------------------- | --------------------------------- | --------------------------- |
| "make this pythonic"  | Load the `dignified-python` skill | Python code review needed   |
| "is this good python" | Load the `dignified-python` skill | Code quality assessment     |
| "LBYL vs EAFP"        | Load the `dignified-python` skill | Exception handling patterns |
| "type hints"          | Load the `dignified-python` skill | Modern typing guidance      |
| "pathlib vs os.path"  | Load the `dignified-python` skill | Path handling patterns      |

## Core Knowledge (Read First)

Read `dignified-python-core.md` before applying any rule in this skill.

## Version Detection

**Identify the project's minimum Python version** by checking (in order):

1. `pyproject.toml` - Look for `requires-python` field (e.g., `requires-python = ">=3.14"`)
2. `setup.py` or `setup.cfg` - Look for `python_requires`
3. `.python-version` file - Contains version like `3.14` or `3.14.0`
4. Default to Python 3.14 if no version specifier found

**Once identified, load the appropriate version-specific file:**

- Python 3.10: Load `versions/python-3.10.md`
- Python 3.11: Load `versions/python-3.11.md`
- Python 3.12: Load `versions/python-3.12.md`
- Python 3.13: Load `versions/python-3.13.md`
- Python 3.14: Load `versions/python-3.14.md`

## Conditional Loading (Load Based on Task Patterns)

Core files above cover 80%+ of Python code patterns. Only load these additional files when you
detect specific patterns:

Pattern detection examples:

- If task mentions "click" or "CLI" -> Load `cli-patterns.md`
- If task mentions "subprocess" -> Load `subprocess.md`

## When to Read Each Reference Document

The `references/` directory contains detailed guidance for specialized topics. Load these on-demand
when you encounter relevant patterns:

### `references/exception-handling.md`

**Read when**:

- Writing try/except blocks
- Wrapping third-party APIs that may raise
- Seeing or writing `from e` or `from None`
- Unsure if LBYL alternative exists

### `references/interfaces.md`

**Read when**:

- Creating ABC or Protocol classes
- Writing @abstractmethod decorators
- Designing gateway layer interfaces
- Choosing between ABC and Protocol

### `references/typing-advanced.md`

**Read when**:

- Using typing.cast()
- Creating Literal type aliases
- Narrowing types in conditional blocks

### `references/module-design.md`

**Read when**:

- Creating new Python modules
- Adding module-level code (beyond simple constants)
- Using @cache decorator at module level
- Seeing Path() or computation at module level
- Considering inline imports

### `references/api-design.md`

**Read when**:

- Adding default parameter values to functions
- Defining functions with 5 or more parameters
- Using ThreadPoolExecutor.submit()
- Reviewing function signatures

### `references/checklists.md`

**Read when**:

- Final review before committing Python code
- Unsure if you've followed all rules
- Need a quick lookup of requirements

## Tooling

### Type checking: Pyrefly

Pyrefly is a fast type checker and language server for Python. It gives quick feedback in the editor
as well as on the command line, has a `strict` mode, and `pyrefly init` can turn an existing mypy or
Pyright config into a Pyrefly config.

Check with:

```bash
pyrefly init
pyrefly check --summarize-errors
```

Configure it in `pyproject.toml`, setting `python-version` to the detected minimum version:

```toml
[tool.pyrefly]
preset = "strict"
python-version = "3.14"
```

### Structural analysis: pyscn

pyscn is a structural analyzer for Python. It reports complex functions, dead code, duplicates, and
tightly coupled classes without changing source (<https://docs.codescan.dev/pyscn/>).

Run it without installing anything for a one-off check, or in CI as a pass/fail gate:

```bash
uvx pyscn@latest analyze .
uvx pyscn@latest check .
```

`pyscn init` creates a `.pyscn.toml` at the repo root. The `check` command runs complexity,
dead-code, and clone analysis by default; `--max-complexity` defaults to 10. When the pyscn MCP
server is connected, its read-only analysis tools can be used for the same checks.

## How to Use This Skill

1. **Core knowledge** is read first (LBYL, pathlib, basic imports, anti-patterns)
2. **Version detection** happens once - identify the minimum Python version and load the appropriate
   version file
3. **Tooling** uses Pyrefly and pyscn as configured above
4. **Reference documents** are read on-demand based on the triggers above
5. **Additional patterns** may require extra reading (CLI patterns, subprocess)
6. **Each file is self-contained** with complete guidance for its domain
