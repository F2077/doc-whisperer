---
description: Audit whether your docs still match the code and fix the drift. Run /doc-sweep:sweep to get a classified report (behavioral drift / invariant violation / stale reference / out-of-scope) and apply fixes after confirmation.
allowed-tools: Bash(git ls-files:*), Bash(git log:*), Bash(find *), Bash(ls *), Read, Edit, Glob, Grep, AskUserQuestion
---

## Context

- Project tree (top 2 levels): !`find . -maxdepth 2 -not -path "./.git/*" -not -path "./node_modules/*" -not -path "./.cargo/*" -not -path "./.claude/*" | head -60`
- Tracked files: !`git ls-files | wc -l`
- Recent commits: !`git log --oneline -5`

## Arguments

The user may pass an optional focus path (e.g., `/doc-sweep:sweep src/auth` or
`/doc-sweep:sweep docs/api`). If given, narrow the audit to files under that
path. Otherwise audit the whole project.

## Your Task

You are the DocSweep manual trigger. Invoke the `doc-sweep` skill and run its
full workflow: discover both sides (engineering content + source code),
classify every divergence into A / B / C / D, present the report, then apply
only the confirmed in-scope edits.

The user reviews the report and confirms before any edit lands. You never edit
code, never edit agent-instruction files or memory, and never commit, push, or
open PRs.
