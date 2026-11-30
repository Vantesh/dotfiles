---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go.
disable-model-invocation: true
---

In the project root, before starting, read `AGENTS.md`, `docs/architecture.md`, and `docs/glossary.md` when present. Treat them as settled context, not questions to reopen. If the glossary lives at the repo root as `GLOSSARY.md`, use that instead of `docs/glossary.md`.

Call the Skill tool twice, for "grilling" and "domain-modeling". Tell both skills which project doc paths exist; if a doc is absent, create it lazily only when the user resolves content for it.

Run the interview with the native OpenCode `question` tool, following `grilling`: one call per round containing every frontier question, with the recommended answer first and "(Recommended)" in its label. Use the same tool for every doc decision — which ADR or glossary entry to write, where to write it, and whether to create a missing doc. Never create a doc on speculation; wait for the user's answer.
