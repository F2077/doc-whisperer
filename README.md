# DocSweep

Audit whether your project's docs still match the actual code — and fix the drift.

## Why this matters

Comments rot faster than code. Someone renames a function, swaps an algorithm,
removes a parameter, and the comment now actively lies. A stale comment is worse
than no comment, because the next reader *trusts* it.

The trap is subtler: when a comment contradicts the code, the lazy fix is to
rewrite the comment to match. But sometimes **the comment was right and the code
is the bug**. Rewriting the comment then buries the defect under an updated lie.

DocSweep never blindly aligns docs to code. For every divergence it asks
*which side is wrong* before touching anything.

## What it checks

DocSweep treats all of the project's "engineering content" as docs to verify
against the code:

- **Code comments and docstrings** — inline explanations of behavior
- **Prose docs** — `README`, `CHANGELOG`, `CONTRIBUTING`, `SECURITY`, `docs/**`,
  and any `*.md` / `*.rst` / `*.adoc` / `*.org` / `*.tex`
- **Docs-as-code contract specs** — OpenAPI/Swagger (`openapi.*`, `swagger.*`),
  gRPC/protobuf (`*.proto`), GraphQL (`*.graphql` / `*.gql`), JSON Schema/AsyncAPI
- **Agent-instruction files** *(report-only)* — `CLAUDE.md`, `AGENTS.md`,
  `GEMINI.md`, `.github/copilot-instructions.md`, `.cursorrules`, `.windsurfrules`
- **Memory** *(report-only)* — `.claude/.../memory`, `.remember`

The code is always the reference; the engineering content is checked against it.

## The four buckets

Every divergence is classified before anything is edited. The bucket decides
the action.

| Type | What it is | Action |
|------|------------|--------|
| **A — Behavioral drift** | Doc describes behavior the code no longer matches, and the code is the deliberate working behavior | Edit the doc |
| **B — Invariant violation** | Doc states a rule/contract (`must` / `always` / `never` / `required`) the code breaks | **Flag as suspected bug — touch neither code nor doc** |
| **C — Stale reference** | Doc points at renamed/removed/retyped symbols, dead links, wrong paths, wrong signatures in examples | Edit the doc |
| **D — Out of edit scope** | Divergence is in an agent-instruction file or memory | Report only — propose corrected text, don't write it |

Invariant violations are high-value signals. Silently "aligning" them would hide
real defects, so DocSweep refuses to bless them.

## Installation

```bash
# Add this repo as a marketplace
claude plugin marketplace add https://github.com/F2077/doc-sweep

# Install the plugin
claude plugin install doc-sweep
```

## Usage

Run `/doc-sweep:sweep` in your Claude Code session:

```
> /doc-sweep:sweep            # Audit the whole project
> /doc-sweep:sweep src/auth   # Narrow the audit to a path
```

DocSweep will:

1. **Discover** — inventory engineering content and source code (honoring
   `.gitignore`, but always including memory)
2. **Classify** — sort every divergence into A / B / C / D
3. **Report** — present a cited, `file:line` report grouped by type
4. **Confirm** — ask which findings to apply (default: all in-scope A and C)
5. **Apply** — make minimal, faithful edits that preserve the original tone
   and language
6. **Verify** — re-check touched claims and summarize what was fixed, what was
   flagged as a suspected bug, and what was proposed for manual edit

## Editing guardrails (non-negotiable)

- **Confirms by default.** You see the report and approve before any edit lands.
- **Never edits code.** Type B findings are flagged, never fixed here.
- **Never silently edits agent-instructions or memory.** Those are proposed for
  manual edit.
- **Never commits, pushes, adds remotes, or opens PRs.** Output is working-tree
  edits plus a report. On `main` / `master`, it reminds you to branch before
  committing — but does not branch or commit itself.
- **Never fabricates.** If a claim can't be verified against the code, it's
  marked "unverified" and left alone.

## Plugin structure

```
plugins/doc-sweep/
├── .claude-plugin/plugin.json     Plugin identity
├── commands/sweep.md              /doc-sweep:sweep command
└── skills/doc-sweep/SKILL.md      Core audit + fix skill
```

## License

MIT
