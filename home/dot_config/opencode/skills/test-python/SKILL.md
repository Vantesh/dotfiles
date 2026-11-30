---
name: test-python
description: Write meaningful, fast pytest tests for Python code. Use when adding or changing logic under src/, fixing a bug (regression test), building a feature, choosing which kind of test to write, reviewing or trimming an existing suite, or when tests are slow, brittle, mock-heavy or assert implementation details.
---

# test-python

Write the fewest tests that prove the behavior, each at the cheapest level that can prove it. Tests over in-memory fakes are the default. Real I/O is the exception.

## Ground rules

1. **Scope.** Test only logic written or changed in this session. No speculative tests for code that does not exist yet or was not touched.
2. **Leave the code under test alone.** Never bend production code to make a new test pass. A failing new test means the test is wrong or you found a bug. Decide which, and say so.
3. **Assert behavior, not implementation.** Check return values, raised errors, observable output and resulting state (for example, what a fake recorded). Do not assert call counts, private attributes, or what a config or script file contains.
4. **One behavior per test**, named for the behavior: `test_remove_missing_item_warns`, not `test_remove_2`.
5. **Fakes over mocks.** Do not use `unittest.mock.patch` or `Mock()` on your own collaborators. Details in `references/patterns.md`.
6. **Fast and quiet.** In levels 3 and 4: no `subprocess`, no network, no real filesystem outside `tmp_path`, no sleeps, no printed output.
7. **Every test must be able to fail.** If you cannot name the change in `src/` that would turn it red, delete it.

## Step 1: Classify the change

```
New logic in src/
├── Bug fix  → write a failing regression test FIRST, fix, confirm green, keep the test
└── Feature  → write unit tests alongside (TDD encouraged), at the level chosen in Step 2
```

Bug fix order: reproduce with a failing test → fix → run it green → leave it in place as the regression test. Full steps in `references/workflows.md`.

## Step 2: Choose the level

```
Does the code touch an external dependency (fs, network, DB, subprocess, clock, env)?
│
├── NO  → Is the test about a fake implementation itself?
│         ├── NO  → Level 3: Pure unit test        (zero dependencies, no fakes, no mocks)
│         └── YES → Level 1: Fake infrastructure   (proves the fake behaves like the real thing)
│
└── YES → Are you testing the real implementation?
          ├── NO  → Level 4: Business logic test   (over fakes)  ← DEFAULT, most tests live here
          └── YES → Does the test mock the I/O operation?
                    ├── YES → Level 2: Integration sanity   (real class, mocked I/O, quick syntax/contract check)
                    └── NO  → Level 5: Business logic integration (real system, smoke test)
```

| Level | Type | Target share | Uses | Speed |
|---|---|---|---|---|
| 1 | Fake infrastructure | ~5% | the fake itself | ms |
| 2 | Integration sanity | ~10% | real impl + mocked I/O | fast |
| 3 | Pure unit | ~10% | nothing | ms |
| 4 | Business logic | ~70% | fakes | ms |
| 5 | Integration / smoke | ~5% | real systems | seconds |

The shares say where tests belong, not how many to write. In a small project, three Level 4 tests may be the whole suite. Do not pad to hit a ratio.

Quick check: if the test imports a `Fake*`, it is Level 4, not Level 3. If it needs a real file, process or socket, it is Level 5 and must be marked and kept out of the fast run.

Details, locations and examples per level: `references/levels.md`.

## Step 3: Write the test

- Arrange / act / assert, in that order, with no logic (`if`, loops) in the test body.
- Use `tmp_path`, `monkeypatch`, `capsys`, `CliRunner` instead of hardcoded paths, manual patching or subprocess calls.
- Same logic, different data → `@pytest.mark.parametrize`, not copy-paste.
- Cover the behaviors that matter: the happy path, each distinct failure or "non-ideal" outcome, and boundaries. Skip combinations that exercise the same branch.
- Need a new fake or gateway method? See `references/patterns.md` and update every layer (interface, real, fake, and any dry-run wrapper).

## Step 4: Verify before finishing

- [ ] New tests ran and passed. For a bug fix, the test failed before the fix.
- [ ] No anti-pattern from `references/anti-patterns.md` (grep your diff for `patch(`, `Mock(`, `subprocess`, `open(`, `sleep`, `print(`).
- [ ] The fast suite still finishes in a few seconds (`pytest --durations=10`).
- [ ] No test output noise, warnings, or leftover files outside `tmp_path`.
- [ ] Lint, format and type-check the project's way (use the project's task runner or config if present, for example `mise run test`, otherwise `pytest`, `ruff check`, and the project's type checker).

## References

| File | Read when |
|---|---|
| `references/levels.md` | choosing a level, locating where a test goes |
| `references/patterns.md` | writing fakes, injecting dependencies, CliRunner, builders, monkeypatch rules, guard fixture |
| `references/anti-patterns.md` | reviewing a diff, or tests are slow or brittle |
| `references/workflows.md` | bug fix, new feature, interface change, trimming an existing suite |
