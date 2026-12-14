# Memory Budget & Synthesis Rules

Shared by `wrap-up`, `doctor`, and `help`. Read `config.json`
(`budgetLines`) before applying these.

## Key Principle

> If it can be derived from a canonical doc (`config.json` → `canonicalDocs`)
> or the codebase itself, it does NOT belong in memory. Memory stores only
> ephemeral state — what session we are on, what is active, and what gotchas
> are not obvious from reading the code.

The project's `memoryReadme` and the memory file's own two-line header
carry this principle too, because those are the files an agent reads
every session.

## The budget

`budgetLines` is the memory budget — a cap on line count. Every bullet is
one sentence. Git log and archived plans/specs are the history, so memory
holds current state only, never session-by-session narrative.

Sections: `Session State` (exactly one bullet, replaced each wrap),
`Gotchas`, `Next Session`, and optionally `Blockers` / `Known Gaps` (present
only while non-empty). The file opens with a two-line Key Principle header.

## Synthesis trigger

Memory counts as **over budget** if any of these hold (`doctor` Step 4 has
the exact checks): line count over `budgetLines`, more than one bullet
under Session State, or any bullet over 300 characters.

Whenever a wrap (lite, full, or sprint) writes memory, check the budget
after the edit. If it's over, replace the incremental edit with a
rewrite-once synthesis:

1. Start from current codebase truth — grep/glob to verify claims rather
   than trusting accumulated notes that may have drifted.
2. Rewrite the file once, keeping only durable, non-derivable state:
   current session-state pointer, cross-cutting gotchas, an architecture
   quick-ref if one is warranted. Collapse anything derivable from git log,
   archived plans, or a `canonicalDocs` entry into a one-line pointer to
   that doc.
3. Done when the result is smaller than before and within budget. Then
   sweep cruft (below).

Sprint wraps always synthesize; lite/full wraps synthesize only when over
budget.

## Sweeping cruft

At every wrap, delete stale memory artifacts: `*.bak` files, orphaned
per-topic files (this system is one flat file per project — a topic file
means another tool or a manual edit created it), anything superseded by a
`canonicalDocs` entry. `git rm` a tracked cruft file rather than deleting
it from disk.

## What memory stays

- Flat or shrinking over time.
- One file, one budget — no index + topic files.
- Free of content a `canonicalDocs` entry owns; point at the entry instead.
- Free of history; git log is the history.
- Free of file paths, component inventories, or API signatures a
  `grep`/`glob` can recover.
