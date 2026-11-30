# Patterns

## Fakes over mocks

A fake is a small, working, in-memory stand-in that implements the same interface as the real thing. Prefer it to `Mock()`/`patch` because it survives refactors, stays type-checked, and behaves consistently.

```python
from typing import Protocol

class Notifier(Protocol):
    def send(self, user: str, message: str) -> None: ...

class FakeNotifier:
    def __init__(self) -> None:
        self._sent: list[tuple[str, str]] = []

    def send(self, user: str, message: str) -> None:
        self._sent.append((user, message))

    @property
    def sent(self) -> list[tuple[str, str]]:   # read-only view for assertions
        return list(self._sent)
```

Rules for fakes:
- No real I/O inside a fake. In-memory dicts and lists only.
- Implement the full interface, not just what today's test needs.
- Expose recorded mutations through read-only properties; tests assert on those, not on internals.
- Keep logic out of fakes. If a fake needs real branching to behave, the gateway is too fat.
- A fake gets its own Level 1 tests.

## Constructor injection

Pass dependencies in; do not reach for globals or patch module attributes.

```python
def announce(notifier: Notifier, user: str) -> None:
    notifier.send(user, "welcome")

def test_announce_welcomes_user() -> None:
    notifier = FakeNotifier()
    announce(notifier, "ada")
    assert notifier.sent == [("ada", "welcome")]
```

If the code under test cannot take its dependency as an argument, say so in your summary. That is a design finding, and changing production code to allow it is a separate, explicit step (see ground rule 2).

## Error injection

Let a fake be configured to fail so error paths are testable without patching.

```python
class FakeNotifier:
    def __init__(self, *, fail_with: Exception | None = None) -> None:
        self._fail_with = fail_with
        self._sent: list[tuple[str, str]] = []

    def send(self, user: str, message: str) -> None:
        if self._fail_with is not None:
            raise self._fail_with
        self._sent.append((user, message))
```

## Non-ideal states

Test each distinct outcome as its own behavior: success, "not found", "already exists", "invalid input", dependency failure. Name tests for the outcome (`test_remove_not_installed_warns`).

## CLI tests

Use the framework's runner in-process, never `subprocess`.

```python
from click.testing import CliRunner   # or typer.testing.CliRunner

def test_remove_not_installed_warns() -> None:
    runner = CliRunner()
    result = runner.invoke(cli, ["remove", "missing"], obj=build_test_context())
    assert result.exit_code == 0, result.output
    assert "Not installed" in result.output
```

Assert on exit code and user-visible output, and always include `result.output` as the assertion message so failures explain themselves.

## Builders

When setup gets long, use a small builder or factory function with sensible defaults so each test states only what matters to it.

```python
def make_user(**overrides) -> User:
    return User(**{"name": "ada", "active": True, **overrides})
```

## Filesystem

Use `tmp_path`. Never hardcode `/tmp/...`, `~`, or paths inside the repo. A test must not touch the real home directory or real config; set `HOME`/`XDG_*` through `monkeypatch.setenv` when the code reads them.

## monkeypatch: when it is acceptable

Allowed:
- environment variables (`monkeypatch.setenv`)
- the current directory (`monkeypatch.chdir`)
- a seam you do not own, when no fake is practical (for example the clock, `time.time`)

Not allowed: patching your own functions or classes to dodge writing a fake. If you want to `monkeypatch.setattr(mymodule, "helper", ...)`, you probably need to inject `helper` instead.

## Guard fixture (keep the fast suite honest)

Fail loudly if a fast test tries real I/O. Put in `tests/conftest.py`:

```python
import socket, subprocess
import pytest

@pytest.fixture(autouse=True)
def _no_real_io(request, monkeypatch):
    if request.node.get_closest_marker("integration"):
        return
    def boom(*args, **kwargs):
        raise RuntimeError("real I/O in a fast test; use a fake or mark it integration")
    monkeypatch.setattr(subprocess, "run", boom)
    monkeypatch.setattr(subprocess, "Popen", boom)
    monkeypatch.setattr(socket.socket, "connect", boom)
```

Register the marker in `pyproject.toml`:

```toml
[tool.pytest.ini_options]
markers = ["integration: touches real systems; excluded from the fast run"]
addopts = "-m 'not integration'"
```

## Adding or changing a gateway method

Update every layer in one pass, or the fake and the real class drift apart:

1. Interface (`Protocol`/ABC): add the method.
2. Real implementation: implement it.
3. Fake: implement it in memory, with a read-only recording property if it mutates.
4. Dry-run wrapper (if the project has one): make it report instead of act.
5. Level 1 test for the fake behavior.
6. Level 2 sanity test for the real class.
7. Level 4 tests for the business logic that uses it.
