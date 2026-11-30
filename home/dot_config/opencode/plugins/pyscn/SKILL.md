---
name: pyscn
description: Python static analysis for code health, complexity, dead code, duplicate code, coupling, cohesion, and dependency-injection anti-patterns. Use when reviewing or improving Python code quality.
---

# pyscn

Use the `pyscn` MCP tools for read-only static analysis of Python code. They never execute the analyzed code and never edit files.

## Tools

- `get_health_score` — overall 0–100 score and category breakdown; start here.
- `analyze_code` — broad analysis; use `output_mode: "summary"` first, then `"full"` when details are needed.
- `check_complexity` — cyclomatic complexity hotspots (default max 10).
- `find_dead_code` — unreachable code found via control-flow analysis.
- `detect_clones` — duplicated code; expensive on very large trees.
- `check_coupling` — high class coupling (CBO).
- `check_cohesion` — low class cohesion (LCOM4).
- `detect_di_antipatterns` — over-injected constructors, hidden/concrete dependencies, service locator.

## Guidance

1. Ask which path to analyze; default to the project root or the changed Python files.
2. Run `get_health_score` first, then only the analyzers relevant to the reported categories or the user's focus.
3. Report findings by impact: correctness bugs (dead code), then complexity/coupling, then duplication/style.
4. Include file paths and line numbers, and propose a concrete fix for each finding.
5. Do not claim a refactor happened — use your own edit tools only if the user asks.
6. For `detect_clones` on repositories with thousands of files, warn that it can take 30+ seconds.

## Command

`/pyscn [focus]` runs the same workflow with an optional focus string.
