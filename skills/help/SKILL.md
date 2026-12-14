---
name: help
description: "Explain this kit's project-memory system — concretely from this project's config.json when set up, generically otherwise — and which skill to use when. Triggers: project memory help, what does wrap-up do, is this project set up, which skill should I use."
---

# Project Memory — Help

An onboarding/guide command. Always check whether the project is configured
first — the answer should be concrete and project-specific whenever
possible, not a generic explainer that leaves the user to figure out their
own paths.

## Step 1: Detect configuration state

```bash
cat .snowflake/cortex/memory/config.json 2>/dev/null
```

## Step 2a: Not configured

If `config.json` doesn't exist, explain the system generically and point at
`bootstrap`:

```
This project hasn't set up the project-memory system yet.

- bootstrap — one-time setup: a budgeted, git-tracked memory file, a
  config file, and (optionally) canonical/ownership docs.
- session-start — every session start: git sync, read memory, surface
  active plans.
- wrap-up — every session end: update memory within its budget, promote
  patterns into permanent docs, run the quality gate, commit, and push
  only after you confirm.

Optional: doctor (audit an existing setup), domain-vocabulary and
design-soul (inline glossary/design docs), semantic-registry (grep-based
drift checker that runs in wrap-up's quality gate).

The memory file is the single source of truth, shared across machines via
git push/pull. Its budget keeps it to session state and non-obvious
gotchas — never what the code or a canonical doc already says.

Run bootstrap to get started.
```

## Step 2b: Configured — report the concrete setup

Read `config.json` and `memoryFile`, then report *this project's* actual
values, not generic text:

```
This project's memory system:

- Memory file: <memoryFile> — currently <N> lines (budget:
  <budgetLines> lines)
- Canonical docs (memory defers to these — don't duplicate their content):
  <for each canonicalDocs entry: "- <path> — owns: <owns>">
- Ownership map: <ownershipDoc> OR "not configured — canonicalDocs list in
  config.json is the routing table instead"
- Plan sources scanned at wrap-up: <planSources, or "none — this project
  doesn't track plans as files">
- Quality gate run at wrap-up: <qualityGate commands, or "none configured
  yet">
- Pattern promotions land in: <patternPromotionTarget>
- Domain-vocabulary discipline: <"active — <path>" if a canonicalDocs
  entry has kind: "vocabulary", else "not enabled — run domain-vocabulary
  to opt in">
- Design-soul discipline: <"active — <path>" if a canonicalDocs entry has
  kind: "design", else "not enabled — run design-soul to opt in">
- Semantic-registry drift checking: <"enabled — <semanticRegistry path>"
  if set, else "not enabled" (and if either discipline above IS active,
  mention it can now be opted into via semantic-registry)>

Typical session:
1. Run session-start — syncs git, reads memory, shows what's active.
2. Do the work.
3. Run wrap-up (or "wrap lite" for a small fix, "sprint wrap up" if you're
   consolidating multiple unwrapped sessions) — updates memory, checks for
   promotable patterns, runs the quality gate, commits by logical change,
   asks before pushing.
```

Then answer whichever sub-question prompted the help request (see below) —
don't just dump the full report if the user asked something narrower like
"what's the difference between lite and full wrap".

## How the skills fit together

Two kinds of skill in this kit:

- **Lifecycle** (run in sequence, once each per session): `bootstrap`
  (once per project) → `session-start` (every session start) → do the
  work → `wrap-up` (every session end). `doctor` sits outside this
  sequence — run it any time something feels off, not just at a fixed
  point.
- **Vocabulary disciplines** (inline, used any time during "do the work,"
  never batched): `domain-vocabulary` for naming/terminology,
  `design-soul` for visual/interaction rules and tokens, `codebase-design`
  for module/interface/architecture vocabulary. The first two persist to a
  canonical doc (`CONTEXT.md`/`DESIGN.md`); `codebase-design` doesn't — it
  routes any hard trade-off it surfaces into `domain-vocabulary`'s
  decision log instead of keeping its own.

Underneath both:

- `frontier-interview` is the shared interview primitive `interview-me`,
  `interview-with-docs`, and `wrap-up`'s pattern-promotion step all run
  internally — reach for it by name only if you want the interview with no
  wrapper around it.
- `semantic-registry` is the opt-in checker underneath the vocabulary
  disciplines — it doesn't author anything itself, it greps for drift
  between what `domain-vocabulary`/`design-soul` documented and what the
  code/other docs actually say now.
- `writing-for-agents` is the meta-reference for extending this kit itself,
  or for writing your own `AGENTS.md`/skills elsewhere — reach for it when
  the words on the page, not the project's domain, are the problem.

## Common sub-questions to answer inline

- **"Is this the same as my harness's own memory?"** — No. Cortex Code's
  memory tool and Claude Code's auto memory are per-user and per-machine;
  this kit's memory file is git-tracked project state shared across
  machines and teammates. They coexist — write project state to
  `memoryFile`, and leave the harness's memory to the harness.
- **"Lite vs full vs sprint wrap?"** — Lite: one small logical change
  (committed or not), nothing to promote or archive. Full: anything more.
  Sprint: several sessions went by without a wrap — consolidate and
  re-synthesize memory once instead of layering edits.
- **"Why does memory have a size budget?"** — Without one, memory
  accumulates session narrative and starts duplicating docs that already
  cover the same ground — it stops being skimmable and agents stop trusting
  it. The budget forces continuous pruning instead of letting that happen.
- **"Why does wrap-up ask before pushing?"** — Commits are a safe local
  checkpoint; a push is a shared, harder-to-undo action. The system commits
  freely but never pushes without explicit confirmation, in any mode.
- **"Can I add a new canonical doc later?"** — Yes: add it to
  `canonicalDocs` in `config.json` (and to `ownershipDoc`'s table if one
  exists) with what it owns. `wrap-up`'s pattern-promotion step will start
  deferring to it.
- **"What if my project has no remote (or is local-only)?"** — Fully
  supported, zero reconfiguration needed. This system is git-topology-
  agnostic: `bootstrap` only requires a git repo to exist (a hard
  requirement — commit history is where the memory file lives), never a
  remote (a soft one). With no remote, memory just survives on this one
  machine — `session-start`'s git-sync step already skips the
  fetch/pull when there's no `origin` to sync with. If a remote gets
  added later (`git remote add origin <url>` + `git push -u origin
  <branch>`), cross-machine sync starts working immediately — nothing
  about `config.json`, the memory file, or any other setup changes.
  Run `doctor` any time to see this project's current remote status.

## Output

A response tailored to whichever question triggered this skill — either the
generic explainer (unconfigured) or this project's concrete configuration
report, plus a direct answer to any specific sub-question asked.
