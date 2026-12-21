---
name: tech-debt-audit
description: Audits a whole codebase, or one directory of it, for tech debt and writes TECH_DEBT_AUDIT.md with file-cited findings, severity, effort estimates, and a "looks bad but is actually fine" section. For debt audits, codebase health checks, and architecture reviews of a repo rather than a diff.
argument-hint: "[path]"
disable-model-invocation: true
license: MIT
---

# Tech Debt Audit

Audit the codebase and write `TECH_DEBT_AUDIT.md` in the repo root. The readers are the engineers who own this code: they will act on findings they can open, confirm, and scope, and ignore the rest.

Scope or instructions from the user: $ARGUMENTS

If that line is empty, audit the whole repo. If it names a path, report findings only for that path, reading outside it as needed to understand callers and contracts.

## Ground rules

- **Cite `path/to/file.ext:LINE` for every finding**, with the path from the repo root (also in a scoped audit), from code you have opened. A tool's output or a search hit is a lead, not a finding. For something absent, such as a missing test, cite the code that needs it.
- **Be direct.** Say what is broken and what it costs. Skip praise and general best-practice advice that isn't tied to this repo.
- **Recommend specific, scoped changes, not rewrites.** A rewrite is easy to suggest and rarely gets done.
- **Ask when you can't tell debt from intent.** Put it under open questions instead of asserting it.
- **Leave the repo as you found it.** The report is the only file you add or change. Put virtualenvs, coverage data, and other working files in the system temp directory, not in or beside the repo. Don't fix findings, and don't use a tool's `--fix` or write mode.
- **Never copy a secret into the report.** Give its location and type only; the report is likely to be committed.

Before starting, tell the user in a sentence or two what you plan to do, and give a short update as you move between phases.

## Phase 1: Orient

Understand the system before judging it; a pattern that looks wrong in isolation may be load-bearing.

- Read the README, manifests, architecture docs, and agent instruction files (`CLAUDE.md`, `AGENTS.md`).
- Map the modules and layers, the entry points, the hot paths, and the parts nobody touches.
- Find where size and churn overlap, which is where debt usually hides. List the 20 largest source files and the 20 most-changed files, leaving out lockfiles, generated code, and vendored code. For churn:

  ```bash
  git log --since="6 months ago" --format= --name-only -- . | grep . | sort | uniq -c | sort -rn | head -40
  ```

  If the repo was quiet in that window, widen it. If the history is shallow or missing, say so in the report.

Then write a one- or two-paragraph mental model of the architecture as it actually is. Where it contradicts the docs, that is a finding.

If `TECH_DEBT_AUDIT.md` already exists, read it now and follow [Repeat runs](#repeat-runs).

## Phase 2: Audit

Work through the dimensions below. They are where debt usually hides, not a limit: if orientation surfaced something they don't cover, follow it. While investigating, note every material candidate, including ones you are unsure of. You will filter in Phase 3.

1. **Architectural decay**: circular dependencies, layering violations, god files and functions (length is a lead; mixed responsibilities are the finding), logic duplicated across three or more sites, abstractions nobody uses, dead code.
2. **Consistency rot**: several ways of doing one thing (HTTP clients, error handling, logging, config, validation, dates), naming drift, a folder structure that no longer matches what the code does.
3. **Type and contract debt**: type-system escapes (`any`, unchecked casts, `# type: ignore`, loose dicts), untyped API boundaries, missing schema validation where untrusted data enters.
4. **Test debt**: critical paths without coverage, high-churn files without tests, tests that assert implementation instead of behavior, skipped or flaky tests.
5. **Dependency and config debt**: known vulnerabilities, unused or duplicate dependencies, abandoned packages, environment variables that are undocumented or have inconsistent defaults.
6. **Performance and resource hygiene**: N+1 queries, blocking I/O in async or hot paths, leaked listeners and handles, unbounded growth, needless serialization.
7. **Error handling and observability**: swallowed exceptions, blanket catches, errors logged but not handled, inconsistent error shapes, critical paths that fail silently.
8. **Security hygiene**: hardcoded secrets, injection, missing authorization or input validation at trust boundaries, permissive CORS, weak crypto.
9. **Documentation drift**: README claims, comments, or agent instruction files that contradict the code, including commands and paths that no longer exist; public interfaces whose behavior can't be guessed and isn't documented.

### Tooling

Use the project's own configured linters, type checker, and test commands first. Then fill gaps from this table, choosing what fits the stack and running independent tools in parallel.

| Stack | Vulnerabilities | Dead code and unused dependencies | Cycles | Types and lint |
|---|---|---|---|---|
| TypeScript / JavaScript | `npm audit`, or the `pnpm` / `yarn` / `bun` equivalent matching the lockfile | `npx --yes knip` | `npx --yes madge --circular --extensions ts,tsx,js,jsx --ts-config tsconfig.json <src>` (without the config it misses path aliases) | `npx --no-install tsc --noEmit` |
| Python | `pip-audit -r <requirements>` or `pip-audit <project-dir>`; with no argument it audits the current environment, not the project | `vulture <src>`, `deptry .` | `pydeps <package> --show-cycles --no-output` | `ruff check --no-cache`, the project's `mypy` or `pyright` |
| Rust | `cargo audit` | `cargo machete` | | `cargo clippy` |
| Go | `govulncheck ./...` | `staticcheck ./...` | compiler-enforced | `go vet ./...`, `golangci-lint run` |

For other stacks, use the equivalents you know.

- If a tool is missing, note it in the report and move on. Don't install anything globally or into the project. One-off runners (`npx`, `uvx`, `pipx run`) are fine where the user's permissions allow them.
- Dead-code tools miss dynamic imports, framework conventions, and public package APIs. Search for usages before reporting something as dead.
- Run the test suite or coverage only if it works locally without external services, credentials, or changes to shared state.

### Splitting up a large repo

Audit it yourself when the code in scope fits comfortably in your context. When it doesn't, and it splits into largely independent modules, give each module to a subagent and run them in parallel. Tell each one its directory, your mental model, the ground rules and dimensions above, and to return candidates only: `file:line`, what is wrong, why it matters, and how sure it is. No file dumps.

Keep the cross-module questions for yourself: layering, cycles, duplicated logic, and inconsistent conventions are invisible from inside one module. Before a subagent's Critical or High candidate goes in the report, open the cited lines yourself.

## Phase 3: Report

Merge duplicates, drop candidates the code doesn't support, and rank what is left. Report every finding that holds up, at every severity: the ranking tells readers what to do first, but a real problem you leave out is lost to them. There is no target count, so don't pad a healthy repo either. List repeats of one problem as a single finding with all its locations, and keep problems that need different fixes as separate findings.

**Severity**
- **Critical**: causing, or one ordinary event away from, data loss, a security breach, or an outage.
- **High**: regularly causes bugs or slows most changes in an active area.
- **Medium**: real cost, but contained or in code that seldom changes.
- **Low**: worth fixing when someone is already there.

**Effort** is the size of the change: **S** is one place, **M** is several files in one module, **L** crosses modules or needs a migration.

Write `TECH_DEBT_AUDIT.md` with these sections:

1. **Header**: repo name, date, commit audited (`git rev-parse --short HEAD`), scope, and tools run, unavailable, or failed.
2. **Executive summary**: up to 10 bullets, ranked by impact.
3. **Architectural mental model**: from Phase 1.
4. **Findings**: a table with columns `ID | Category | File:Line | Severity | Effort | Description | Recommendation`. IDs are `F001`, `F002`, and so on. The description says what goes wrong because of it. Below the table, name any dimension where you found nothing material.
5. **If you fix nothing else**: up to five findings, each with a concrete diff sketch or refactor outline.
6. **Quick wins**: a checklist of effort S findings at Medium severity or above.
7. **Looks bad but is actually fine**: patterns you considered flagging and rejected, each with its location and the reason it should stay. Always include this section. It saves the next reader from "fixing" something load-bearing, and it shows where you looked twice.
8. **Open questions**: what you couldn't classify as debt or intent, and what the answer would change.

Then reply with the top few findings, anything you couldn't check, and the path to the report.

## Repeat runs

When a report already exists, update it instead of starting over:

- Run `git diff --stat <last audited commit>..HEAD` to see where to look hardest, then re-check every open finding against the current code and correct its line numbers.
- Keep existing IDs. New findings take the next unused number and are tagged `NEW`; remove `NEW` tags left from the previous run.
- Mark a finding `RESOLVED`, with the date, only after confirming in the code that it is gone. Move it to a "Resolved" table at the end.
- In a scoped run, leave findings outside the scope as they are.
- Keep any notes or decisions people have added. If the maintainer marked something as accepted, move it to "Looks bad but is actually fine".
