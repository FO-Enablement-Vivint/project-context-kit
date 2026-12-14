# Wrap-up modes: Lite and Sprint

Loaded by `../wrap-up/SKILL.md` Step 0. Step numbers below refer to that
file; its "Git rules for every mode" apply here unchanged.

## Lite

**Use when** the session was one small logical change (committed or not)
with no pattern to promote, no plan finished, and no release-notes update.
Anything more → full wrap.

1. **Memory** — Step 1 (Session State and "Next" only), including the
   budget check.
2. **Git** — `git status --short`:
   - Uncommitted changes → stage explicit paths and commit the one logical
     change with a conventional-prefix message, the memory update bundled
     in.
   - Tree already clean → commit the memory update alone as
     `chore(memory): ...`. If memory didn't change either, there is
     nothing to commit.
   - Then Step 6 items 5–6 (fetch, show the commit list and memory diff,
     ask before pushing, rebase-and-retry once on rejection). The lock is
     skipped — a lite wrap is short enough that the race window is
     negligible.
3. **Summary** — two lines; add Decisions / Pattern Promotions / Next
   sections only when something changed.

Skipped: Step 2 (unless a plan actually finished — then it isn't lite),
Step 3, Step 4 (pre-commit hooks, if any, already ran), Step 5.

## Sprint

**Use when** several sessions have passed without a wrap, the user says
"sprint wrap" / "batch wrap", or memory holds stale intermediate-session
state.

1. **Gather context.** Find the last wrap checkpoint (the most recent
   `chore(memory)` or memory-touching commit), then:
   `git log --oneline <hash>..HEAD`, `git diff --stat <hash>..HEAD`, every
   `planSources` glob, and the current memory file.
2. **Synthesize memory** — always run `../references/memory-budget.md`'s
   rewrite-once synthesis, within budget or not; a sprint close is where
   intermediate narrative collapses into current truth.
3. **Plan hygiene (batch)** — Step 2 across every plan created during the
   sprint; consolidate remaining tasks into one "Next Session" list.
4. **Pattern promotion (holistic)** — Step 3 with candidates gathered from
   the whole sprint's diff and decisions, which surfaces patterns no single
   session showed.
5. **Quality gate** — Step 4.
6. **Release notes** — Step 5, gathered across the whole unwrapped span.
7. **Git sync** — Step 6; commit by logical change as usual — the sprint
   narrative goes in the summary, not one mega-commit.
8. **Summary:**

```
## Sprint Summary — [Date range]

### Sprint Scope
- Commits: [count]
- Files changed: [count]

### Completed
- [3-6 bullets — net outcomes, not per-session minutiae]

### Pattern Promotions
- [list] OR "None"

### Plans Archived
- [list] OR "None"

### Next Sprint
- [1-3 priorities]
```
