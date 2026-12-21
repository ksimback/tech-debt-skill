# tech-debt-audit

A Claude Code skill that produces a thorough, citable tech debt audit of your entire codebase — not a generic best-practices checklist.

```
/tech-debt-audit
```

That's the whole interface. Run it in any repo, get back `TECH_DEBT_AUDIT.md` with file-cited findings, severity, effort estimates, and a ranked list of what to actually fix.

## Why this exists

LLM-generated code reviews fail in a predictable way: they pattern-match against generic heuristics, surface obvious findings without grounding them in the actual code, and produce comprehensive-feeling output that nobody acts on. The result is a tab nobody opens twice.

This skill is opinionated about avoiding that failure mode. Three design choices do most of the work:

**Forced orientation before judgment.** The protocol requires the model to read the manifest, map the directory structure, analyze git churn, and write a mental model of the architecture *before* it forms any opinions. Phase 1 isn't optional. Findings without context are vibes.

**File:line citations on every finding.** A finding without a citation is unfalsifiable, and unfalsifiable findings don't get fixed. The skill rejects vague claims like "the code generally..." and requires `path/to/file.ext:LINE` on every concrete finding.

**A required "looks bad but is actually fine" section.** This is the single biggest separator between a real audit and a checklist regurgitation. Forcing the model to surface calls it considered making and chose not to is what catches shallow analysis. An empty one is a sign of a shallow audit.

The skill also explicitly forbids recommending rewrites, forbids padding categories with filler, and produces a persistent artifact (`TECH_DEBT_AUDIT.md`) you can commit and track over time.

## Why not the built-in Claude Code skills?

Claude Code ships several skills that touch this space. None of them do what a debt audit needs to do.

| Built-in | What it does | Why it's not a debt audit |
|----------|--------------|----------------------------|
| `/code-review` (alias `/review`) | Finds correctness bugs in a diff, PR, branch, or path | Looks for bugs, mostly in changes. An audit asks what makes the whole codebase slow and risky to change. |
| `/simplify` | Finds cleanups in changed code and applies them | Tactical, and it edits. Doesn't survey the repo or leave a report. |
| `/security-review` | Checks the current branch's changes for vulnerabilities | Diff-scoped and security only. |
| `/debug` | Troubleshoots a Claude Code session | Not about your code's debt. |
| `/batch` | Splits a large change into parallel units of work | Makes changes, not findings. Useful *after* an audit, to work through what it found. |

What this skill adds:

- **Whole-repo scope** across the nine dimensions that actually matter for debt: architectural decay, consistency rot, type & contract debt, test debt, dep & config debt, performance & resource hygiene, error handling & observability, security hygiene, and documentation drift.
- **Multi-tool grounding.** Uses your project's own linters and type checker first, then fills gaps: `npm audit`, `knip`, `madge` for TS/JS; `pip-audit`, `ruff`, `vulture`, `deptry`, `pydeps` for Python; `cargo audit`, `cargo machete`, `clippy` for Rust; `govulncheck`, `staticcheck`, `golangci-lint` for Go. Tool output is treated as a lead to check, not a finding.
- **Subagents only when they help.** If the code doesn't fit in one context, modules are audited in parallel, while cross-module problems stay with the main agent, which re-opens the cited code behind serious findings.
- **Persistent, citable artifact.** `TECH_DEBT_AUDIT.md` lives in your repo. You can commit it, review it in PRs, link to specific findings.
- **Repeat-run mode.** The report records the commit it audited. Later runs re-check every open finding, keep IDs stable, mark fixed ones `RESOLVED`, and tag new ones `NEW`.

## Installation

Personal install (available across all your projects):

```bash
mkdir -p ~/.claude/skills/tech-debt-audit
```

```bash
curl -o ~/.claude/skills/tech-debt-audit/SKILL.md https://raw.githubusercontent.com/ksimback/tech-debt-skill/main/SKILL.md
```

Project-only install (just this repo):

```bash
mkdir -p .claude/skills/tech-debt-audit && curl -o .claude/skills/tech-debt-audit/SKILL.md https://raw.githubusercontent.com/ksimback/tech-debt-skill/main/SKILL.md
```

Start `claude`, type `/tech`, and look for `/tech-debt-audit` in the menu. If a session was already open, run `/reload-skills` first.

To update later, run the same `curl` command again.

## Usage

In Claude Code, in the repo you want audited:

```
/tech-debt-audit
```

That's it. Output goes to `TECH_DEBT_AUDIT.md` in the repo root. The audit changes nothing else in your repo.

Before you commit the report to a public repo, read it: it can describe unfixed vulnerabilities.

To audit only a specific subtree (useful for very large monorepos):

```
/tech-debt-audit src/payments
```

### Model and effort

The skill doesn't pin a model or effort level; it uses your session's. An audit rewards depth, so consider raising effort with `/effort high` first. On some models the default is `medium`.

For a very large monorepo, you can ask for a [dynamic workflow](https://code.claude.com/docs/en/workflows), which coordinates many agents: `/tech-debt-audit use a workflow, one agent per package`. It uses many more tokens.

### Steering it

To get a mid-audit course correction (recommended on first run for any new codebase), interrupt after Phase 1 with:

> Before Phase 2, tell me what surprised you in Phase 1 and what you want to investigate that isn't in the dimensions list.

The best findings often come from things the prompt didn't anticipate.

## How it works

Three phases:

1. **Orient** — read the manifest, map the structure, analyze `git log` for churn, identify the largest and most-modified files (their intersection is where debt usually hides), write a mental model.
2. **Audit** — sweep across nine dimensions with search and language-native tooling, noting every candidate, including unsure ones.
3. **Report** — filter and rank the candidates against defined severity levels, then write `TECH_DEBT_AUDIT.md` with executive summary, mental model, findings table, top-5 priorities, quick wins, the "looks bad but is fine" section, and open questions.

The full protocol is in [`SKILL.md`](./SKILL.md).

## What the output looks like

`TECH_DEBT_AUDIT.md` has this shape:

```
## Executive summary
- 3 Critical findings, 12 High, 31 Medium, 18 Low
- Largest debt concentration: src/payments/* (3 of 3 Critical findings)
- ...

## Findings
| ID   | Category            | File:Line                       | Severity | Effort | Description | Recommendation |
| F001 | Architectural decay | src/payments/processor.ts:1240  | Critical | L      | 1,400-line god class handling routing, validation, retry, and reconciliation | Extract retry and reconciliation into separate services |
| ...

## Top 5
1. F001 — Decompose payments/processor.ts: ...

## Quick wins
- [ ] F042: Remove unused dep `lodash.merge` (replaced by native ...)
- [ ] ...

## Things that look bad but are actually fine
- The deeply nested callback pattern in src/legacy/webhooks.ts looks like a refactor target, but it preserves ordering guarantees the queue-based replacement would break. Leave it.
- ...

## Open questions for the maintainer
- Is src/experiments/ intentionally untested, or did it fall through?
- ...
```

## Customization

The skill is designed to be forked and adapted. Common modifications:

- **Add domain-specific dimensions.** The nine in Phase 2 are a starting point. Frontend repos can add accessibility; ML repos can add eval drift; LLM apps can add prompt versioning and tool-call cost; infra can add IaC drift.
- **Tune severity thresholds.** If your codebase has a higher baseline or a different idea of what "High" means, edit the severity definitions in Phase 3.
- **Override per project.** Copy the skill into the repo under a different name, changing both the directory (`.claude/skills/payments-debt-audit/`) and the `name` field. With the same name, your personal copy in `~/.claude/skills/` wins over the project's.
- **Split into supporting files.** If your version grows, move sections into sibling files (`stack-tooling.md`) and link to them from `SKILL.md`. Claude reads them only when needed.

## Limitations

This is a static audit, not a security audit. It catches obvious security hygiene issues (hardcoded secrets, SQL injection patterns, weak crypto) but won't replace a real pen test or threat model.

It won't catch business-logic bugs. Those require domain knowledge the model doesn't have.

It can't perfectly distinguish intentional simplicity from accidental simplicity. The "open questions" section exists for exactly this reason — when the skill is unsure, it asks rather than asserting.

On very large repos, a single run can be shallow even with subagents. Scope it to one directory at a time.

## Contributing

PRs welcome. Before submitting:

1. Test against at least two real codebases of different stacks.
2. If you're adding a dimension, include a justification for why it isn't covered by the existing nine.
3. If you're tightening a rule, show a before/after audit excerpt demonstrating the improvement.

The single design constraint: this skill must produce findings that engineers act on. Anything that pushes toward "feels comprehensive but nothing changes" is a regression and will be rejected.

## License

MIT. Use it, fork it, ship it. Attribution appreciated but not required.

## Credits

Built on the [Claude Code Agent Skills](https://code.claude.com/docs/en/skills) standard.

Inspired by the experience of working with Claude Code on codebases that got really messy over time.

