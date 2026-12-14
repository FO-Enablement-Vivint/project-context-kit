---
name: doctor
description: "Audit and repair an already-bootstrapped project-memory setup: stale configVersion, dangling doc paths, machine-specific qualityGate paths, unconfigured plan sources, an over-budget memory file, CLAUDE.md shadowing AGENTS.md, stale locks. Fixes only with confirmation. Triggers: doctor, audit memory, is memory drifted, is this config out of date."
---

# Project Memory — Doctor

Run any time something about this project's memory setup feels off, or
periodically as a health check. Unlike `bootstrap` (one-time, greenfield
only) and `help` (reports config verbatim, never validates it), `doctor` is
the repair/audit command for a project that's already configured.

## When NOT to run this

If `.snowflake/cortex/memory/config.json` doesn't exist, this project hasn't
been bootstrapped yet — redirect to `bootstrap/SKILL.md` instead. There's
nothing to audit without a config.

## Step 0: Load config

```bash
cat .snowflake/cortex/memory/config.json 2>/dev/null
```

## Step 1: Check plugin-version staleness

Read the installed version from the plugin root (`../references/paths.md`
→ "Plugin root") and compare it against `config.json`'s `configVersion`:

- **Missing entirely** (pre-1.0 project) — offer to backfill it to the
  current installed version, with confirmation, same as any other fix
  below.
- **Matches** — nothing to report.
- **Behind** — report it plainly: *"this project's config was bootstrapped
  with v`<configVersion>`; the plugin is now v`<installed version>` — check
  `CHANGELOG.md` in the plugin root for anything worth
  opting into."* This is visibility only — doctor does not rewrite
  anything else based on this finding, and updating `configVersion` itself
  only happens with confirmation, identical to the backfill case above.

## Step 2: Check for dangling paths

For each `canonicalDocs[].path`, `ownershipDoc` (if set), and
`semanticRegistry` (if set), verify the file exists:

```bash
test -f "<path>" && echo "OK: <path>" || echo "MISSING: <path>"
```

A missing canonical doc means memory has nowhere to defer to for that
concern — flag it. A missing `semanticRegistry` file means the opt-in
checker command in `qualityGate` will fail every `wrap-up` until it's
recreated or the entry is removed — flag it the same way. Ask the user
whether to remove the stale entry (and its `qualityGate` command, for
`semanticRegistry`) or recreate the file; don't guess which.

## Step 2b: Check for machine-specific plugin paths in `qualityGate`

A `qualityGate` entry that names a script under this plugin by absolute
path (`/…/scripts/check-semantic-registry.mjs`) or `~` path only runs on
machines where the plugin is installed at that exact location. For each
such entry, show the current string and the converted one — the plugin
path portion replaced with the `{pluginRoot}` token
(`../references/paths.md` → "The `{pluginRoot}` token"), e.g.
`node {pluginRoot}/scripts/check-semantic-registry.mjs .` — and ask whether
to convert it. Write `config.json` only on an explicit yes; a declined
conversion keeps working on this machine, so report it and move on.

## Step 3: Check for plan-source drift

If `planSources` is **not** empty, skip this check — already configured.

If it **is** empty, this may be intentional (the project genuinely doesn't
track plans as files) or it may be stale (plan-tracking started after
bootstrap and nothing ever revisited the config). Run the plan-directory
loop from `../references/paths.md`.

If any directory has files, report it and ask: "Found `<n>` file(s) in
`<dir>` but `planSources` is empty — set it to `["<dir>/*.<ext>"]`?" Write
`config.json` only on an explicit yes (`../references/config-schema.md`'s
confirm-before-write rule).

## Step 3b: Check for a CLAUDE.md shadowing AGENTS.md

Claude Code reads `AGENTS.md` only when no `CLAUDE.md` exists on the
project path (unless the user changed its project-instructions setting),
so with both present, conventions written to `AGENTS.md` reach Claude
Code only if `CLAUDE.md` imports it with `@AGENTS.md`:

```bash
if [ -f AGENTS.md ] && [ -f CLAUDE.md ]; then
  grep -v '^[[:space:]]*$' CLAUDE.md | grep -qv '^@AGENTS.md$' \
    && echo "SHADOW: CLAUDE.md has its own content alongside AGENTS.md" \
    || echo "OK: CLAUDE.md is an @AGENTS.md shim"
fi
```

On `SHADOW`, show the user both files' contents and ask whether to merge
anything unique from `CLAUDE.md` into `AGENTS.md` and replace `CLAUDE.md`
with the single line `@AGENTS.md`. Edit either file only after that confirmation —
`CLAUDE.md` may hold content another tool or teammate relies on.

With `AGENTS.md` and no `CLAUDE.md`, current Claude Code reads `AGENTS.md`
directly, so nothing is wrong. Older versions (before v2.1.277) and some
sessions can't read it directly; if the user relies on one of those, offer
a one-line `CLAUDE.md` containing `@AGENTS.md`, with confirmation.

## Step 4: Check the memory budget right now

Don't wait for the next `wrap-up` to discover this. Load
`../references/memory-budget.md`, then check line count against
`config.json`'s `memoryFile`:

```bash
wc -l < "<memoryFile>"
# Session State bullets — >1 means changelog drift
awk '/^## /{s=$0} s=="## Session State" && /^- /{n++} END{print n+0}' "<memoryFile>"
# Bullets over 300 chars, counting wrapped continuation lines
awk '/^- /{if(l>300)print "line "b": "l" chars"; b=NR; l=length; next}
     /^  +[^ ]/ && b{l+=length; next}
     {if(l>300)print "line "b": "l" chars"; b=0; l=0}
     END{if(l>300)print "line "b": "l" chars"}' "<memoryFile>"
```

Compare the line count against `budgetLines`. Also flag:

- **Changelog drift** — more than one bullet under `## Session State`.
  Session State is one current bullet, replaced each wrap, never appended.
- **Over-long bullets** — any bullet (including its wrapped continuation
  lines) over 300 characters. Bullets are one sentence; a paragraph-length
  bullet gets around the line budget.

Report these and leave the fix to `wrap-up`'s synthesis (any of the three
counts as over budget per `memory-budget.md`). Doctor diagnoses, `wrap-up`
treats.

## Step 5: Machine-local leftovers and locks

### Pre-1.3 cache leftovers

Before 1.3.0 the plugin mirrored the memory file (and kept its lock) under
`$HOME/.snowflake/cortex/project-context-kit/cache/`. Nothing reads those
files any more:

```bash
ls "$HOME/.snowflake/cortex/project-context-kit/cache/" 2>/dev/null
```

If any exist, list them and offer to delete the directory. The git-tracked
`memoryFile` is the only copy that matters; if a leftover differs from it,
show the diff first so the user can rescue anything written there by
mistake.

### Migration check (projects bootstrapped before this fix)

Before this fix, the local runtime cache lived at
`$HOME/.snowflake/cortex/memory/projects/<sanitized-cwd>/MEMORY.md` — the
same directory the built-in Cortex Code memory tool uses for this project's
own per-project topic files. `session-start`/`wrap-up` used to sweep that
directory with `find ... -delete`, which could silently destroy those
topic files. `project-context-kit` no longer reads or writes that old path
at all.

**This directory is not exclusively a project-context-kit leftover** — it
is also the live store Cortex Code's built-in per-project memory tool
writes to right now, completely independent of this plugin. Existence
alone is never evidence of staleness; a prior run of this check wrongly
called a project's directory "safe to delete" when a file inside it had
been written 10 minutes earlier in that same session by the built-in
memory tool. Check recency, not just existence:

```bash
OLD_DIR="$HOME/.snowflake/cortex/memory/projects/$(echo "$PWD" | sed 's|^/||;s|/|-|g')"
ls -la "$OLD_DIR" 2>/dev/null
find "$OLD_DIR" -type f -newermt '-1 day' 2>/dev/null
```

- If `find` reports any recently-modified file, treat the directory as
  **live** — almost certainly the built-in memory tool's active
  per-project store. Report its contents informationally and say nothing
  about deletion.
- If nothing recent shows up, still only report its contents and ask the
  user whether they still want it. Never assert it's "safe to delete" —
  the built-in memory tool's topic files don't expire, so an old mtime is
  not evidence they're abandoned.
- In both cases: "`project-context-kit` has no use for this path" is a
  statement about this plugin only, never a verdict on whether the
  directory's contents matter. This check is informational-only — doctor
  never deletes this directory, with or without confirmation.

### Stale concurrency lock check

Run the **Check only** snippet from `../references/paths.md`. A lock left
by a crashed or force-killed session reads `STALE` and would give the next
session a false notice; offer to remove it. Leave a `LIVE` lock alone and
mention it — another session may be mid-sync.

## Step 6: Cross-machine remote status (informational only)

```bash
git remote -v
```

This system's design is git-topology-agnostic — local-only, remote-backed,
or local-now-remote-later all work with zero reconfiguration — so this
check never blocks or fixes anything, it just reports what cross-machine
continuity currently looks like:

- **No remote configured** — memory only survives on this machine right
  now. Report this plainly, don't frame it as a problem: plenty of
  legitimate scratch/local-only projects never need a remote. If the user
  wants cross-machine continuity later, adding a remote (`git remote add
  origin <url>` + `git push -u origin <branch>`) is all that's needed —
  nothing about `config.json` or the memory file itself changes.
- **Remote configured** — report the remote URL and whether `session-start`
  found it in sync last run (that's already covered by Step 1 of
  `session-start`, not re-checked here). This is the normal case for a
  project that expects to be worked on from more than one machine.

## Step 7: Report

```
## Memory Doctor — <projectName>

### Plugin version
- <"up to date (v<version>)" | "config v<configVersion> is behind installed v<version> — see CHANGELOG.md" | "configVersion missing — backfilled to v<version>">

### Canonical docs
- [OK|MISSING] <path> — <owns>
  (repeat per entry, plus ownershipDoc if set, plus semanticRegistry path if set)

### Plan sources
- <"configured: <globs>" | "empty, no drift detected" | "empty, but found N file(s) in <dir> — suggest enabling">

### Budget
- <memoryFile>: <N> lines (budget: <budgetLines>) — <OK | OVER, run wrap-up to synthesize>
- Session bullets: <N> — <OK | changelog drift>
- Over-long bullets: <none | line numbers>

### Instruction files
- <"no CLAUDE.md" | "CLAUDE.md is an @AGENTS.md shim" | "CLAUDE.md shadows AGENTS.md">

### Machine-local state
- Pre-1.3 cache: <"none" | "<N> leftover file(s) — offered deletion">
- Lock: <"none" | "live (<age>)" | "stale — offered removal">

### Cross-machine remote status
- <"no remote configured — memory is local-only on this machine" | "remote: <url>">
```

Then apply only the fixes the user explicitly confirms (`configVersion`
backfill, dangling-path removal, `planSources` update, `CLAUDE.md` shim,
leftover-cache deletion, stale-lock removal). The budget report (Step 4) is
read-only. Step 6's remote status is purely informational and never triggers a fix —
there is nothing to confirm or apply.

## Stopping Points

- ✋ Step 1: confirm before backfilling a missing `configVersion`
- ✋ Step 2: confirm before removing/editing a `canonicalDocs` entry, `ownershipDoc`, or `semanticRegistry` path
- ✋ Step 3: confirm before writing `planSources` to `config.json`
- ✋ Step 3b: confirm before editing `CLAUDE.md` or `AGENTS.md`
- ✋ Step 5: confirm before deleting leftover cache files or a stale lock

## Output

A findings report plus whichever confirmed fixes were applied. Does not
commit anything itself — surface changed files (if `config.json` was
edited) and let the user run `wrap-up` or commit directly.
