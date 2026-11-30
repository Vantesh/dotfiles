---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

In the project root, before the first round, read `AGENTS.md`, `docs/architecture.md`, and the project glossary (`docs/glossary.md`, falling back to root `GLOSSARY.md`) when present. Treat them as settled context; do not reopen decisions they already record.

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round, then wait for the user's answers before the next round.

Use the native OpenCode `question` tool for every round. Write rounds as tool calls, not as prose or numbered Markdown lists. Make one `question` call per round and put every frontier question in that call's `questions` array. If a round is too large for one call, split it into consecutive `question` calls in the same round instead of dropping questions.

For each question:

- `question`: the full decision, worded so accepting the recommended answer resolves it ("yes" accepts the recommendation).
- `header`: a short label of at most 30 characters.
- `options`: put the recommended answer first and append "(Recommended)" to its label; give each option a short, concrete `description`. The tool adds "Type your own answer" automatically, so do not add a free-form option.
- `multiple`: `true` only when several options can legitimately be chosen together; otherwise `false`.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them with the native `question` tool and wait.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
