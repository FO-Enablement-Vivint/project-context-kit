---
name: session-start
description: "Start-of-session protocol for a project using this kit's memory system: git sync, memory read, active plans, plan-source drift. Triggers: start session, session start, new session, begin session."
---

# Project Memory — Session Start

Run before any work begins. All paths and commands come from this
project's `config.json`; shared snippets live in `../references/paths.md`.

## Step 0: Load config

```bash
cat .snowflake/cortex/memory/config.json 2>/dev/null
```

If this file doesn't exist, the project hasn't been bootstrapped. Tell the
user and offer `../bootstrap/SKILL.md` instead of proceeding.

## Step 1: Git sync

1. Run the lock **Acquire** snippet from `../references/paths.md` and keep
   the printed `SESSION_ID`. If it prints a `NOTICE`, carry it into the
   Step 5 report and continue — the lock is advisory.
2. Sync (fast-forward only — a rebase rewrites local commits, so it waits
   for the user):

   ```bash
   if git remote get-url origin >/dev/null 2>&1; then
     git fetch origin
     BRANCH="$(git branch --show-current)"
     if [ "$(git rev-parse HEAD)" = "$(git rev-parse "origin/$BRANCH" 2>/dev/null)" ]; then
       echo "Already up to date."
     else
       git pull --ff-only || echo "DIVERGED"
     fi
   else
     echo "No origin remote — skipping fetch/pull."
   fi
   ```

3. On `DIVERGED`, show both sides and ask the user how to proceed (rebase
   with `git pull --rebase --autostash`, merge, or leave it for now):

   ```bash
   git log --oneline HEAD..origin/"$(git branch --show-current)"   # incoming
   git log --oneline origin/"$(git branch --show-current)"..HEAD   # local, unpushed
   ```

   If the chosen rebase or merge reports conflicts, stop and resolve them
   with the user before any other work — building on a conflicted tree
   corrupts both sides.
4. Run the lock **Release** snippet with your `SESSION_ID`, however the
   sync ended.
5. Always run:

   ```bash
   git branch --show-current && git status --short && git log --oneline -5
   ```

With no `origin` remote, cross-machine sync isn't possible yet; everything
else in this skill still works.

## Step 2: Read memory and surface context

1. Read `config.json`'s `memoryFile` with your file-read tool. For the
   rest of the session, anything derivable from a `canonicalDocs` entry
   or the codebase stays out of memory (`../references/memory-budget.md`'s
   Key Principle).
2. Surface the **Session State** bullet (branch, last commit, "Next"
   items) to the user.

## Step 3: Check active plans

Skip if `planSources` is empty (go to Step 4).

For each glob in `planSources`, split it into a directory and a filename
pattern and use `find` (zsh errors on an unmatched glob):

```bash
find <plan-dir> -maxdepth 1 -name '<pattern>' 2>/dev/null | grep -v /archive/
```

e.g. `.snowflake/cortex/plans/*.plan.md` →
`find .snowflake/cortex/plans -maxdepth 1 -name '*.plan.md'`. Empty output
means no active plans.

Surface active plans. If `git log --oneline -5` shows a plan's work
already landed, call it stale — the next `wrap-up` archives it.

## Step 4: Plan-source drift check

Only when `planSources` is empty: run the plan-directory loop from
`../references/paths.md`. If any directory reports files, add one line to
the report — `"planSources is empty but <dir> has <n> file(s) — run doctor
to review."` — and leave the fix to `doctor`.

## Step 5: Report

A brief preamble covering:
- Branch + HEAD commit, and the sync result (up to date / fast-forwarded /
  diverged and how it was resolved / no remote)
- Memory file line count against `budgetLines`
- Active plans, or "no plan sources configured"
- Plan-source drift warning (Step 4), if any
- Lock notice (Step 1), if any
- Working tree status (clean / dirty files)

## Stopping Points

- ✋ Step 1: a diverged branch waits for the user's choice; a conflict is
  resolved before any other work
