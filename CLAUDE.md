# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

DocSweep is a Claude Code plugin that audits whether a project's documentation still matches the actual code, and fixes the drift. It is invoked manually via `/doc-sweep:sweep` — there are no automatic hooks or background processes.

The code is always the reference; the engineering content (comments, prose docs, contract specs, agent-instruction files, memory) is checked against it. For every divergence, DocSweep decides *which side is wrong* before touching anything — invariant violations are flagged as suspected bugs, not silently rewritten.

## Architecture

This repository is a **marketplace + plugin** combined:

```
doc-sweep/                        # GitHub repo = Claude Code marketplace
├── .claude-plugin/
│   └── marketplace.json          # Marketplace manifest (publishes plugins/)
├── plugins/
│   └── doc-sweep/                # The actual plugin
│       ├── .claude-plugin/
│       │   └── plugin.json       # Plugin identity and metadata
│       ├── commands/
│       │   └── sweep.md          # /doc-sweep:sweep command definition
│       └── skills/
│           └── doc-sweep/
│               └── SKILL.md      # Core audit + fix workflow
└── docs/                         # Design specs (not part of plugin distribution)
```

### How /doc-sweep:sweep works

1. User runs `/doc-sweep:sweep` (optionally with a focus path like `src/auth`)
2. Command delegates to the `doc-sweep` skill
3. Skill runs its workflow: discover both sides → classify every divergence → report → **user confirmation** → apply in-scope fixes → verify
4. User approves via `AskUserQuestion` before any file is modified

### The four divergence buckets

| Type | Meaning | Action |
|------|---------|--------|
| **A** | Behavioral drift (code is the deliberate working behavior) | Edit the doc |
| **B** | Invariant / constraint violation (`must` / `always` / `never` / `required`) | Flag as suspected bug; touch neither code nor doc |
| **C** | Stale reference (renamed/removed/retyped symbols, dead links, wrong signatures) | Edit the doc |
| **D** | Out of edit scope (agent-instruction files, memory) | Report only; propose corrected text |

### Key Design Principles

- **On-demand only** — no hooks, no auto-triggers
- **Code is the reference** — docs are checked against code, never the reverse
- **Classify before editing** — the A/B/C/D bucket decides the action per finding
- **Never blesses invariant violations** — Type B is flagged as a bug, not "aligned" away
- **Format agnostic** — detects any text-based doc format plus contract specs (OpenAPI, .proto, GraphQL)
- **Surgical edits** — modifies only affected statements, preserves existing writing style and language
- **Never edits code, agent-instructions, or memory** — and never commits, pushes, or opens PRs
- **Confirms by default** — report shown before changes

## Working with This Repository

### Installing the plugin for local development

```bash
# Add this repo as a marketplace
claude plugin marketplace add /path/to/doc-sweep

# Install the plugin
claude plugin install doc-sweep
```

### Testing /doc-sweep:sweep

```bash
# Audit the whole project
/doc-sweep:sweep

# Narrow the audit to a path
/doc-sweep:sweep src/auth
```

### Adding new commands

Commands are defined in `plugins/doc-sweep/commands/*.md` with YAML frontmatter specifying `description` and `allowed-tools`.

### Adding new skills

Skills are defined in `plugins/doc-sweep/skills/*/SKILL.md`. The skill name in frontmatter (`name`) must match the directory name.

## Development Notes

- Edits to `plugins/doc-sweep/` require running `claude plugin install doc-sweep` to pick up changes
- The A/B/C/D classification and the final report always happen in the main thread so buckets are applied consistently — never let a subagent decide on its own to rewrite a comment that might hide a bug
