---
name: bootstrap
description: "One-time setup of this kit's project-memory system: config.json, the budgeted memory file, its README, and optional canonical/ownership/vocabulary/design docs. Required before session-start or wrap-up. Triggers: bootstrap memory, set up project memory, init memory system."
---

# Project Memory — Bootstrap

Run once per project, before `session-start` or `wrap-up` are used for the
first time. Both of those skills require `.snowflake/cortex/memory/config.json`
to exist — this skill creates it.

## When the project is already bootstrapped

If `.snowflake/cortex/memory/config.json` exists, a second bootstrap would
overwrite a curated memory file. Route instead: understanding the setup →
`../help/SKILL.md`; something seems off, or adding one
`canonicalDocs`/`planSources` entry → `../doctor/SKILL.md`.

## Step 1: Confirm git

A git repo is required (the memory file lives in its history); a remote is
optional (it only adds cross-machine sync).

```bash
git rev-parse --is-inside-work-tree
git remote -v
```

- Not a repo → stop and ask the user to `git init` first (or skip
  bootstrap for a throwaway scratch directory).
- No remote → memory is local-only for now, a valid setup. Mention that
  `git remote add origin <url>` + `git push -u origin <branch>` later is
  all cross-machine sync needs; nothing in `config.json` changes.
- Remote configured → proceed.

## Step 1b: Greenfield check

Detect whether this is a genuinely empty project — no package-manager
manifest and no source files, just `.git` and maybe a `README`:

```bash
find . -maxdepth 2 -type f ! -path './.git/*' ! -name '.gitignore' ! -iname 'readme*' 2>/dev/null | head -20
```

Empty output means greenfield — run this branch first, so Step 2's
exploration finds real defaults:

1. **Short pre-interview** — one structured-question call (CoCo
   `ask_user_question`, Claude Code `AskUserQuestion`; plain chat if your
   harness has neither), batching: what are you building (one line),
   stack/language, and package manager (if the stack has several).
2. **Minimal skeleton only** — not a framework generator:
   - One manifest (`package.json`, `pyproject.toml`, `go.mod`, ...) with
     name/version only, plus any dependency the user already named.
   - One entry file (`index.js`, `main.py`, ...) with a trivial stub.
   - `.gitignore` for the chosen stack's common ignores.
   - A `README.md` stub if one doesn't already exist (title + the one-line
     description from the pre-interview).
3. That's the whole skeleton: test setup, CI, linting, and folders arrive
   with real code. This step only gives Step 2 something to find.


## Step 2: Explore before asking

Gather everything derivable from the repo itself first, so the interview
below only asks about what genuinely can't be inferred — never re-ask for
something already visible on disk:

```bash
basename "$PWD"
ls AGENTS.md CONTRIBUTING.md ARCHITECTURE.md CONTEXT.md DESIGN.md 2>/dev/null
cat package.json 2>/dev/null | grep -A6 '"scripts"'
ls Makefile pyproject.toml Cargo.toml go.mod 2>/dev/null
```

Then run the plan-directory loop from `../references/paths.md`.

Use the results to pre-fill a recommended default for every section in Step
3 — e.g. a found `package.json` with `lint`/`test` scripts becomes the
quality-gate default; a found `AGENTS.md` becomes the canonical-docs answer
with nothing to ask; a non-empty `.snowflake/cortex/plans/` becomes the
plan-tracking default. Note which sections were fully answered by
exploration — those get skipped in Step 3, not re-asked.

## Step 3: Interview — one section at a time, default-led

Ask with your structured-question tool (as in Step 1b), **one section per call**, in this order,
**skipping any section Step 2 already answered with confidence** (state the
inferred value inline as part of the running summary instead of asking).
Every question that's still asked must lead with the recommended default
from Step 2 (or the universal fallback below if exploration found nothing)
so confirming is a single click, not free-form typing:

1. **Project name** — default: repo directory basename (or `package.json`/
   `pyproject.toml` name field if found). Used in the memory file's heading
   and commit context.
2. **Quality gate commands** — default: the `lint`/`test` scripts found in
   Step 2 (e.g. `npm run lint && npm test`), or the stack's obvious
   convention (`pytest`, `cargo test`) if a manifest file was found without
   inspectable scripts. Fallback default: "none yet" — an empty gate is
   valid for early-stage projects. Skip asking if scripts were confidently
   found; just confirm the derived command inline.
3. **Canonical docs** — skip asking entirely if Step 2 found an existing
   `AGENTS.md`/`CONTRIBUTING.md`/`ARCHITECTURE.md` — just report which
   file(s) were found and what each owns (ask only if what it owns isn't
   obvious from a quick read). If none exist, ask with the default being
   "scaffold a minimal `AGENTS.md`" (see Step 5) — that's almost always the
   right call for a new project; "skip for now" is the alternative.
4. **Ownership-map doc** — only ask this at all if Step 3.3 produced 2+
   canonical docs whose scope could plausibly overlap; otherwise skip
   silently (default: not needed — one `AGENTS.md` plus memory's own budget
   discipline is enough for a single-doc project). When asked, default to
   "yes, add the lightweight index."
5. **Plan tracking** — default: the glob matching whatever directory Step 2
   found files in (e.g. `.snowflake/cortex/plans/*.plan.md`). If Step 2
   found nothing, default is "none" — skip asking and just confirm that
   default inline rather than prompting, unless the user's project type
   makes file-tracked plans likely (ask in that ambiguous case only).
6. **Release notes** — default: skip (most projects don't need a
   stakeholder-facing page). Only ask if there's a plausible non-developer
   audience signal (e.g. a `CHANGELOG.md` already exists, or the project
   name/description suggests an external audience) — otherwise skip
   silently and note the default inline.
7. **Domain-vocabulary discipline** — default: skip for a brand-new/small
   project (nothing to formalize yet); default to "yes" if Step 2 found
   signs of existing domain complexity (a found `CONTEXT.md`/glossary-named
   file, or a description mentioning specialized terminology). On yes, load
   `../domain-vocabulary/SKILL.md` Step 1 to seed the doc and register it in
   `config.json` with `"kind": "vocabulary"` (see Step 6 below).
8. **Design-soul discipline** — default: skip unless the project is
   visually/UI-facing (a frontend framework manifest was found in Step 2,
   or the description mentions UI/design work) or a `DESIGN.md`-named file
   already exists. On yes, load `../design-soul/SKILL.md` Step 1 to seed
   the doc and register it with `"kind": "design"` (see Step 6 below).
9. **Semantic-registry drift checking** — only ask this at all if item 7
   and/or item 8 was answered yes; otherwise skip silently (nothing to
   register yet — this check's whole purpose is verifying claims made by
   those two docs). When offered, default to "yes" if either doc opt-in
   was accepted, since the checker is a no-op on an empty registry and
   only ever adds value as terms/tokens accumulate. On yes, load
   `../semantic-registry/SKILL.md` Step 1 to seed an empty registry, set
   `semanticRegistry` in `config.json`, and add its checker command to
   `qualityGate`.

If the tool caps questions per call (CoCo's caps at 4), split across calls
rather than dropping any.

## Step 4: Show the draft, then confirm

Before writing anything, render a single draft covering every file this run
will produce: `config.json`'s full contents, the seeded memory file, the
memory README, and any scaffolded canonical/ownership doc content. Show it
as one consolidated preview and ask for explicit go-ahead (or targeted
edits) before Step 5 writes anything to disk.

Write nothing until the draft is confirmed.

## Step 5: Write `config.json`

Load `../references/config-schema.md` for the exact field list and
validation rules, then write `.snowflake/cortex/memory/config.json` using the
confirmed draft. Set `configVersion` to the installed plugin version
(`../references/paths.md` → "Plugin root") — visibility for `doctor`
later, not a question for the user. Defaults if the user has no strong
preference:

- `budgetLines: 80` — big enough for real session state, small enough to
  force pruning.
- `neverStage`: `.env`, `.env.local`, `*.tsbuildinfo`, `node_modules/`,
  plus whatever the stack conventionally never commits (ask for an
  unfamiliar stack).
- `releaseNotesFile: null` unless the user opted in — then a repo-relative
  `.md` path (e.g. `docs/RELEASE_NOTES.md`). `wrap-up`'s first run seeds
  the file via `../references/release-notes.md`.
- `qualityGate`: the semantic-registry checker, if opted into, as
  `node {pluginRoot}/scripts/check-semantic-registry.mjs .` — the literal
  token, never a resolved path (`../references/paths.md` → "The
  `{pluginRoot}` token").
- `commitFooter`: the standard Cortex Code attribution footer (see
  `config-schema.md`) unless the user wants something else.

## Step 6: Seed canonical docs (only if requested in Step 3)

Use `../references/bootstrap-templates.md`:

- No canonical doc yet and one requested → the minimal conventions doc,
  set as `patternPromotionTarget`.
- Ownership map requested (Step 3 item 4) → the plain map, or the
  with-disciplines map when both a vocabulary and a design doc are
  configured; set `ownershipDoc` and add its `canonicalDocs` entry.
- Domain-vocabulary (item 7) → seed per `../domain-vocabulary/SKILL.md`
  Step 1, `canonicalDocs` entry with `"kind": "vocabulary"`.
- Design-soul (item 8) → seed per `../design-soul/SKILL.md` Step 1, entry
  with `"kind": "design"`.
- Semantic-registry (item 9) → seed the empty registry per
  `../semantic-registry/SKILL.md` Step 1, set `semanticRegistry`, and add
  the checker to `qualityGate`.

## Step 7: Seed the memory file

Write `memoryFile` from the memory-file template in
`../references/bootstrap-templates.md`, following
`../references/memory-budget.md`. Done when it has the Key Principle
header, exactly one Session State bullet, and no placeholder padding — a
seed, well under budget.

## Step 8: Write the memory README

Write `memoryReadme` from the README template in the same file.

## Step 9: Git-track everything

```bash
git add .snowflake/cortex/memory/config.json .snowflake/cortex/memory/<memoryFile-basename> .snowflake/cortex/memory/README.md
# plus any scaffolded canonical/ownership/vocabulary/design docs from Step 6,
# and .snowflake/cortex/memory/semantic-registry.json (or wherever configured) if Step 6 seeded one
```

Leave the commit to the user — surface the new files, and they commit
(or run `wrap-up`, which commits as part of its normal flow).

## Step 10: Report and hand off

Summarize what was created (file list), confirm the config values chosen,
and tell the user: "Run `session-start` at the beginning of future sessions,
and `wrap-up` at the end. Ask `help` any time for a walkthrough of how this
project's memory system works." If domain-vocabulary and/or design-soul
were opted into, mention those by name too (they're used directly, not
just through `wrap-up`) — e.g. "Use `domain-vocabulary`/`design-soul`
any time you're defining a term, token, or design decision." If
semantic-registry was opted into, mention it runs automatically as part
of `wrap-up`'s quality gate — no separate command to remember. Also
mention `../references/session-start-hook.md`: optional `SessionStart` and
`PreCompact` hooks the user can install themselves (hooks are a
user/workspace setting this plugin leaves to the user).

## Stopping Points

- ✋ Step 1b: pre-interview answers confirmed before scaffolding a greenfield skeleton
- ✋ Step 3: any live interview question confirmed before moving on
- ✋ Step 4: full draft confirmed before anything is written to disk
- ✋ Step 9: new files surfaced, but not committed without the user's go-ahead

## Output

`.snowflake/cortex/memory/config.json`, a seeded memory file, a memory
README, and (if requested) any combination of: a minimal conventions doc,
an ownership-map doc, a domain-vocabulary doc, a design-soul doc, and an
empty semantic-registry JSON — all git-tracked but uncommitted, ready for
the user's first `wrap-up`.
