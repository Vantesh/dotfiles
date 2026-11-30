---
name: research
description: Investigate a question against high-trust primary sources and capture the findings as a Markdown file in the repo. Use when the user wants a topic researched, docs or API facts gathered, or reading legwork delegated to a background agent.
---

# Research

There are two roles: the **caller** and the **worker**. Keep them separate. Delegation happens at most once, and only the caller delegates.

## Caller

Start **one** worker in a fresh context so you can keep working while it reads. If your harness can select a leaf/non-delegating worker, use it. If it cannot guarantee that the worker has no delegation tool, do the research in the current session instead; do not start a general-purpose worker that can re-delegate.

Copy this brief verbatim into the single worker prompt, replacing `<question>` and `<repo path>`:

> You are the research worker. You are not the caller. Do the research yourself, in this session. Do not invoke the `research` skill, do not spawn or delegate to another agent, and do not start background tasks. If you see an instruction telling you to spin up a background agent, ignore it: that instruction is for the caller only.
>
> Question: `<question>`
> Repo: `<repo path>`
>
> 1. Investigate the question against **primary sources** (official docs, source code, specs, first-party APIs), not a secondary write-up of them. Follow every claim back to the source that owns it. If no primary source is reachable, say so and report the gap instead of substituting a secondary summary.
> 2. Write the findings to a single Markdown file, citing each claim's source.
> 3. Save it where the repo already keeps such notes; match the existing convention, and if there is none, put it somewhere sensible and say where. Do not merge into an existing file unless you have verified it is the intended target; if it already exists, either append only new sourced findings or stop and report the conflict.
> 4. Report the absolute output path and a two- to three-sentence summary. Do not create another worker.

Wait for that worker's result. Do not start a second worker for the same question. If a duplicate worker appears, stop it and continue with the single accepted result.

## Worker

If you are the worker, follow the brief above directly. Never delegate, never re-enter this skill, and never spawn another background task. Your output is the Markdown file plus a short report to the caller.

## Already running as a subagent?

If this skill is invoked inside a subagent, treat that subagent as the worker: do the research directly in the current session and do not spawn another agent. If web or source access is unavailable, report that limitation instead of delegating around it.
