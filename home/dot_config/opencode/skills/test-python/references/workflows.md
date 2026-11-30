# Workflows

All workflows start from the same scope rule: only test logic introduced or changed in the current session under `src/`.

## Bug fix

1. **Reproduce.** Write a test at the lowest level that can show the bug (usually Level 4, or Level 3 if the buggy function is pure). Run it and confirm it fails for the reason the bug report describes, not for a typo or missing import.
2. **Fix** the production code.
3. **Run the test** and confirm it now passes. Run the surrounding tests too.
4. **Keep the test** as the regression test. Name it for the behavior that was wrong.

If the test passes before the fix, it does not reproduce the bug. Do not proceed; rework it.

If the new test fails after your fix, do not adjust the test to match. Decide whether the test or the fix is wrong, and say which.

## New feature

1. Pick the level with the Step 2 decision tree in `SKILL.md`. For features that touch an external dependency this is usually Level 4.
2. Prefer TDD: write the behavior tests first (happy path, each distinct failure outcome, notable boundaries), watch them fail, implement, watch them pass.
3. If the feature needs a new external dependency, add it behind a gateway interface with a fake (see `patterns.md`) and add Level 1 and Level 2 tests for those.
4. Add at most one Level 5 smoke test, and only if the real wiring is the risk and no existing smoke test covers it.

## Changing an interface

Update every layer together: interface, real implementation, fake, dry-run wrapper, and the Level 1, 2 and 4 tests that touch them. A fake that no longer matches the real class is worse than no fake.

## Trimming an existing suite

Use this when a suite is bloated, slow, or mostly restates the code.

1. **Measure.** `pytest --durations=20` and count tests per level. Note total runtime.
2. **Delete first.** Remove tests that assert file or config contents, mirror the implementation, test the framework, or cannot fail for a real reason.
3. **Merge.** Collapse copy-paste variants into `parametrize`.
4. **Lower the level.** Rewrite `subprocess`/real-I/O tests at Level 4 over fakes where the behavior (not the wiring) is what matters. Keep a small number as marked Level 5.
5. **Replace mocks.** Convert `patch`/`Mock` of your own code into injected fakes.
6. **Re-measure.** Fast suite should be seconds, with no warnings or stray output. Report tests before/after and runtime before/after.

Never delete a test whose behavior is not covered elsewhere without saying so.

## Output to the user when done

Keep it short: which tests were added, at what level and why, what was verified (ran green, failed-before-fix for bugs), and anything the tests revealed about the production code. Do not paste the tests back unless asked.
