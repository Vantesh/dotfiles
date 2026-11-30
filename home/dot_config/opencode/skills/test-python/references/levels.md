# Test levels

Defense in depth: most confidence comes from fast tests over fakes. Slower, more realistic tests exist only to prove the fakes and the real wiring are honest.

## Level 4: Business logic tests (default, ~70%)

- **Purpose:** exercise features and business rules through the same entry point users or callers use, with fakes standing in for every external dependency.
- **Write one for:** every feature and every bug fix, unless a lower level fits better.
- **Speed:** milliseconds.
- **Location:** `tests/unit/` (for example `tests/unit/services/`, `tests/unit/commands/`).
- **What to check:** observable behavior such as exit codes, output, return values, raised errors, and state recorded in fakes. "Does the feature do what it should?"

## Level 3: Pure unit tests (~10%)

- **Purpose:** isolated functions and data structures with zero dependencies: parsers, formatters, validators, pure calculations.
- **Rule:** no fakes, no mocks, no external state. If it imports a `Fake*`, move it to Level 4.
- **Location:** `tests/unit/`.

## Level 1: Fake infrastructure tests (~5%)

- **Purpose:** prove the fake behaves like the thing it replaces (stores what it is given, raises what the real one raises, tracks mutations correctly). Level 4 is only as trustworthy as its fakes.
- **Write when:** adding or changing a fake.
- **Location:** `tests/unit/fakes/test_fake_<name>.py`.

## Level 2: Integration sanity tests (~10%)

- **Purpose:** the real implementation class works at the seam: calls the right API with the right arguments, parses a representative response. I/O is mocked here, on purpose, because this is the one place mocks belong.
- **Write when:** adding or changing a real implementation (the class that wraps the external API).
- **Location:** `tests/integration/test_real_<name>.py`.

## Level 5: Business logic integration / smoke tests (~5%)

- **Purpose:** a few critical workflows against the real system (real filesystem, real process, real service) to catch what fakes cannot.
- **Rules:** sparse, deterministic, isolated (temp dirs, throwaway resources), cleaned up after. Mark them (`@pytest.mark.integration`) so the fast run can skip them.
- **Speed:** seconds. This is the only level where `subprocess` is acceptable.
- **Location:** `tests/integration/` or `tests/e2e/`.

## Where does a given test go?

| Situation | Level |
|---|---|
| Pure function, parser, formatter | 3 |
| Command, service or workflow that talks to a gateway | 4 |
| Bug in business logic | 4 (or 3 if the buggy function is pure) |
| New or changed fake | 1 |
| New or changed real gateway class | 2, plus 1 if its fake changed |
| "Does the whole thing really work end to end?" | 5, one or two only |

## Gateways and backends

- **Gateway:** a thin wrapper around one external system (filesystem, git, HTTP API, DB). Interface (`Protocol` or ABC) + real implementation + fake. Keep it thin: wrap the call, push logic into business code.
- **Backend:** a higher-level piece that composes gateways. It does **not** get its own fake. Test it at Level 4 using the gateway fakes.
- Only gateways are the injection boundary. Do not fake internal helper functions.
