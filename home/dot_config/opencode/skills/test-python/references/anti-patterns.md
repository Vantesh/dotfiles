# Anti-patterns

Small local choices that each look reasonable and together make a suite slow, brittle or meaningless. Check your diff against these.

## Micro level (inside one test)

| Anti-pattern | Why it hurts | Do instead |
|---|---|---|
| `subprocess` in a level 3/4 test | Orders of magnitude slower than a fake; environment-dependent | Use a fake gateway, or `CliRunner` for CLIs |
| Real filesystem or network when a fake or in-memory option exists | Slow, flaky, leaves residue | Fake, or `tmp_path` when a real file is truly the point |
| `@patch` / `Mock()` on your own code | Breaks on every refactor; asserts wiring, not behavior | Inject a fake |
| Asserting call counts, call order, private attributes | Tests implementation, not behavior | Assert results and recorded outcomes |
| Asserting what a config or script file contains | Restates the file; fails on harmless edits | Run the behavior the file configures, or delete the test |
| Hardcoded paths (`/tmp/x`, `~/.config`, repo paths) | Can clobber real data; breaks on other machines | `tmp_path`, `monkeypatch.setenv` |
| `time.sleep`, wall-clock dependence | Slow and nondeterministic | Inject a clock or fake time |
| `print()` / noisy output in tests | Hides real failures in noise | `capsys` if output is the behavior, otherwise silence |
| Logic (`if`, loops, computed expectations) in the test body | The test can be as wrong as the code | Literal inputs and literal expected values; `parametrize` |
| Multiple unrelated behaviors in one test | Failure does not say what broke | One behavior per test |
| Copy-pasted tests that differ only by data | Maintenance cost, no extra confidence | `@pytest.mark.parametrize` |
| Tautological tests (`assert add(1,2) == 1 + 2` mirroring the code) | Cannot fail for a real reason | Independent expected value |
| Testing the framework or the language (a dataclass stores its fields) | Zero information | Delete |

## Macro level (the whole suite)

- **Runtime budget.** The fast suite (levels 1, 3, 4, and the sanity tests of level 2) should finish in a few seconds. Tests over fakes run in milliseconds, so a suite of 100+ of them is still seconds. Run `pytest --durations=10` and treat any slow fast-test as a bug.
- **Level drift.** If most tests are level 5 or heavy mocks, the pyramid is inverted. Move them to fakes.
- **Speculative coverage.** Tests for code you did not write or change this session add noise and lock in behavior nobody asked for.
- **Test volume out of proportion to code.** If tests dwarf the source and mostly restate it, trim. Prefer a handful of behavior tests over exhaustive per-line coverage.
- **Shared mutable state between tests.** Each test builds its own fakes. No ordering dependence, no module-level fixtures that carry state.
- **Warnings and leftover files.** A clean run produces no warnings and nothing outside `tmp_path`.
- **Un-updated layers.** Changing an interface without updating the real class, fake and dry-run wrapper leaves fakes lying about the real thing.

## Review checklist

Grep the diff for these and justify every hit:

```
patch(   Mock(   MagicMock   subprocess   open(   sleep(   print(   os.environ   "/tmp
```

Then ask of each test: what change in `src/` would make this fail? If the answer is "none" or "only a rename", delete or rewrite it.
