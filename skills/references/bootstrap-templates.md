# Bootstrap templates

Loaded by `../bootstrap/SKILL.md` Steps 6–8. Fill every `<placeholder>`
from the confirmed `config.json` values; leave a section empty rather than
inventing content for it — an empty heading is a truer signal than a
fabricated one.

## Minimal conventions doc (`AGENTS.md` by default)

```markdown
# <Project Name>

## Commands
[Populate as they're established — build, test, dev server, etc.]

## Conventions
[Populate as they're established — code style, commit format, etc.]

## Architecture
[Populate as the project takes shape.]
```

Set this file as `patternPromotionTarget`.

## Ownership map — plain (one or two canonical docs)

```markdown
# Knowledge Map

Where does new knowledge go?

| Concern | Canonical source |
|---|---|
| Commands, conventions, architecture | `AGENTS.md` |
| Ephemeral session state, active work, non-obvious gotchas | `.snowflake/cortex/memory/<project>.md` |
| [add rows as new canonical docs are introduced] | |

One concept, one home. If two docs describe the same thing, fix the
duplication rather than adding a third copy.
```

## Ownership map — with disciplines (vocabulary and design docs both configured)

```markdown
# Knowledge Map

Where does new knowledge go? Check this table before creating a new doc or
adding to the wrong one.

| Concern | Canonical source | Discipline |
|---|---|---|
| Commands, conventions, architecture | `AGENTS.md` | static — updated on pattern promotion |
| Domain terms, glossary, naming decisions | `CONTEXT.md` | active — see `domain-vocabulary` |
| Visual/interaction rules, design tokens, design decisions | `DESIGN.md` | active — see `design-soul` |
| Ephemeral session state, active work, non-obvious gotchas | `.snowflake/cortex/memory/<project>.md` | active — see `wrap-up`/`session-start` |
| [add rows as new canonical docs are introduced] | | |

One concept, one home. "Active" disciplines are touched inline, the moment
something changes — never batched. If two docs describe the same thing,
fix the duplication rather than adding a third copy.
```

Set the map's path as `ownershipDoc` and add it as its own `canonicalDocs`
entry (owns "doc ownership routing").

## Memory file (`memoryFile`)

```markdown
# <Project Name> — project memory

> If it can be derived from a `canonicalDocs` entry or the codebase, it does
> NOT belong here. Memory stores ephemeral state only.

## Session State
- **Session:** [today's date] (s1, start) · `[current branch]` · no active work yet.

## Gotchas
- [none yet — this section fills in as non-obvious issues are discovered]

## Next Session
- [what should happen first]
```

Session State is exactly one bullet; each wrap replaces it. Two optional
sections appear only while they have content: `## Blockers` (waiting on a
person, access, or an external system) and `## Known Gaps` (deliberately
unfinished or unverified work). When a gotcha or decision is already in a
canonical doc, point at it ("see CONTEXT.md 2026-11-05").

## Memory README (`memoryReadme`)

```markdown
# Memory Conventions

## Key Principle

> If it can be derived from [canonical docs — list them] or the codebase
> itself, it does NOT belong in memory. Memory stores only ephemeral state —
> what session we are on, what is active, and what gotchas are not obvious
> from reading the code.

## Structure

- `<memoryFile>` (max <budgetLines> lines) — the only memory file.

## Rules

1. One file. Budget above. If it grows, you are storing too much.
2. Ownership of everything else: see `<ownershipDoc>` (if configured) or
   the canonical docs list in `config.json`.
3. Memory owns: session state, active work, non-obvious in-flight gotchas.
4. History lives in git log; this directory holds no changelog.
5. Run `wrap-up` (from the `project-context-kit` plugin) at session end
   to keep this file current and committed.

## Cross-Machine Sync

Clone the repo. `wrap-up` commits (and, on confirmation, pushes) this file
every session end; `session-start` pulls and reads it on any machine.

This file is separate from any harness's own memory feature (Cortex Code's
memory tool, Claude Code's auto memory). Write project state here.
```
