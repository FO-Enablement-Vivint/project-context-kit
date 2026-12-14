---
name: wrap-up
description: "End-of-session wrap-up for a project using this kit's memory system: memory update, plan hygiene, pattern promotion, quality gate, commits, confirm-before-push. Triggers: wrap up, wrap lite, sprint wrap up, end session."
---

# Project Memory — Wrap-Up

## Step 0: Load config and pick the mode

```bash
cat .snowflake/cortex/memory/config.json 2>/dev/null
```

If missing, the project hasn't been bootstrapped — point the user at
`../bootstrap/SKILL.md` and stop.

- **Full** ("wrap up", "wrap full") — the workflow below.
- **Lite** ("wrap lite", or a small single logical change with no
  pattern, plan, or release-notes work) and **Sprint** ("sprint wrap up",
  "batch wrap up", several sessions since the last wrap) — load
  `../references/wrap-modes.md`; it reuses the steps below by number.

## Git rules for every mode

Stage explicit paths (never `git add -A`; check `neverStage` first), one
commit per logical change, and ask before every push — pushed memory and
canonical docs get loaded into agents on every machine that pulls them, so
a human sees the content diff first. Never force-push and never commit
secrets. These hold in every mode and aren't configurable.

## Step 1: Update memory (single file)

The memory file is `config.json`'s `memoryFile` — git-tracked and loaded
on any machine after `git pull`.

1. Read it with your file-read tool.
2. Update only the sections that changed this session:
   - **Session State** — replace the single bullet (date, branch, active
     work).
   - **Gotchas** — add only a genuinely non-obvious issue the codebase and
     `canonicalDocs` don't already make clear; if a canonical doc records
     it, point at that entry.
   - **Blockers** / **Known Gaps** (optional) — present only while
     non-empty.
   - Any other established section (architecture quick-ref, etc.) — only on
     structural change.
3. Prune anything a `canonicalDocs` entry now covers.
4. Apply `../references/memory-budget.md`: check the budget after the edit
   and synthesize if over; sweep cruft.

## Step 2: Plan hygiene

Skip if `planSources` is empty.

For each glob in `planSources`, find active plans with `find` (zsh errors
on an unmatched glob):

```bash
find <plan-dir> -maxdepth 1 -name '<pattern>' 2>/dev/null | grep -v /archive/
```

| State | Action |
|---|---|
| Fully executed this session | Archive it (sibling `archive/` dir, or delete if the project treats plans as ephemeral) without asking |
| Remaining work | Ask: archive as done, or carry forward into memory's "Next Session"? |
| From a prior session, untouched | Note as stale; ask: archive as abandoned, or still relevant? |

Stage an archive move explicitly (`git add <archived-path>`) and bundle it
into the memory commit.

## Step 3: Pattern promotion (doc-freshness pass)

Catches **under-documentation**: a decision made this session that never
landed anywhere permanent.

1. **Build the tree from this session.** Scan the diff, the conversation,
   and decisions discussed for candidates: cross-cutting patterns, naming
   calls, design trade-offs — anything that applies beyond the thing being
   worked on. Most sessions produce zero or one.
2. **No candidates** → write "None" in the summary and go to Step 4.
3. **Otherwise run `../frontier-interview/SKILL.md` Steps 2–5** on just
   these candidates. Each frontier question is "does this belong in a
   permanent doc, and which one?", defaulting to `patternPromotionTarget`,
   or to the `canonicalDocs` entry with `kind: "vocabulary"`/`"design"` when
   the candidate is a terminology or design decision.
4. **Route each confirmed answer immediately**, one at a time:
   - Cross-cutting pattern → append to `patternPromotionTarget` (and add an
     `ownershipDoc` row if it introduces a new concern).
   - Terminology decision → `../domain-vocabulary/SKILL.md` "Record a
     decision", if configured.
   - Design trade-off → `../design-soul/SKILL.md` "Record a decision", if
     configured.
   - User unsure it's cross-cutting → list it as a candidate in the
     summary; write nothing.

## Step 4: Quality gate

Run each `qualityGate` command in order; stop and report on the first
failure. Substitute any `{pluginRoot}` token first, per
`../references/paths.md` → "The `{pluginRoot}` token". Empty array → skip and say so in the summary.

The `semantic-registry` checker, if opted into, is one entry in this same
array. A failure there means documented terminology/design claims drifted
from the code — `../semantic-registry/SKILL.md` explains each finding kind.

## Step 5: Release notes (full and sprint only)

Skip if `releaseNotesFile` is null. Otherwise follow
`../references/release-notes.md` before Step 6, so the new entry lands in
the same commits.

## Step 6: Git sync

1. **Pre-flight**: if the project has a `git config user.email`
   convention, verify it.
2. **Take the lock**: run the **Acquire** snippet from
   `../references/paths.md` and keep the printed `SESSION_ID`. A `NOTICE`
   goes in the summary; continue.
3. **Inventory**: `git status --short`. Clean → release the lock and go to
   Step 7.
4. **Commit by logical change.** Group remaining work into self-contained
   commits (one feature/fix/refactor/docs slice each), staging explicit
   paths per commit and confirming none match `neverStage`.
   - A file touched by two changes that can't be split goes with the
     change it best belongs to; say so in the message.
   - Message: conventional prefix (`feat:` / `fix:` / `chore:` / `docs:` /
     `refactor:`), a one-line summary, then `commitFooter`.
   - The memory update rides in the commit for the work it documents, or
     its own `chore(memory): ...` commit when nothing else is uncommitted.
5. **Fetch, then show what's about to leave the machine.** No `origin`
   remote → skip items 5–6, keep the commits local, and note it in the
   summary. Otherwise:

   ```bash
   git fetch origin
   git log --oneline origin/<branch>..HEAD
   git diff origin/<branch>..HEAD -- "<memoryFile>" "<canonicalDocs[0].path>" "<canonicalDocs[1].path>"
   ```

   Pass `memoryFile` and every `canonicalDocs[].path` as separately quoted
   arguments. Show the user the commit list and that content diff. If
   `origin/<branch>` moved since the last pull, say so. If any memory
   content came from a web fetch, an external document, or other tool
   output the user didn't confirm this session, flag that addition
   specifically.
6. **Ask before pushing**, every time, in every mode.
   - Confirmed → push. On a non-fast-forward rejection, run
     `git pull --rebase --autostash` once, re-show the rebased commit list,
     and re-confirm. A second rejection: stop and hand it to the user.
   - Declined → the commits stay local as checkpoints; note "N commits
     unpushed" in the summary.
7. **Release the lock** with your `SESSION_ID`, whatever the outcome.

## Step 7: Output summary

```
## Session Summary — [Date]

### Completed
- [2-4 bullets]

### Decisions
- [if any]

### Pattern Promotions
- [what was appended to patternPromotionTarget] OR "None"

### Plans Archived / Carried
- [list] OR "None"

### Next Session
- [1-3 priorities]
```

## Completion criteria

- Every active plan is archived or carried forward in "Next Session".
- Memory is within budget, with exactly one Session State bullet.
- Every change from the session is in a local commit (or deliberately
  left uncommitted at the user's request, and said so).
- The push happened only after confirmation, or the summary lists the
  unpushed commits.
- No lock file written by this session remains.
