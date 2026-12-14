# project-context-kit

## 1.3.1

### Patch Changes

- [`272438a`](https://github.com/ashleylmartin/project-context-kit/commit/272438a7f73c6bb4cafd4ed20d34ff5d651238d1) Thanks [@ashleylmartin](https://github.com/ashleylmartin)! - `qualityGate` entries can use a `{pluginRoot}` token (e.g. `node {pluginRoot}/scripts/check-semantic-registry.mjs .`), which `wrap-up` replaces with the single-quoted plugin root before running the command. The config can now be committed and shared across machines and install locations. `bootstrap` and `semantic-registry` write the token by default, and `doctor` offers to convert existing absolute or `~` plugin paths. Plain absolute paths still work.

## 1.3.0

### Minor Changes

- [`a6fdbab`](https://github.com/ashleylmartin/project-context-kit/commit/a6fdbab1d414863d50132d258b02fe68ff210d5a) Thanks [@ashleylmartin](https://github.com/ashleylmartin)! - Modernization pass: bug fixes, calmer prompting for current models, and
  harness-neutral wording.

  - **Advisory lock fixed.** It recorded the PID of an already-exited shell,
    so every lock read as stale. It now lives at
    `git rev-parse --git-path project-context-kit.lock` (normally
    `.git/project-context-kit.lock`) with a random session id, host, and
    timestamp; stale after 30 minutes or on another host; removed only by
    the session that wrote it. Defined once in `references/paths.md`. Old
    locks under `~/.snowflake/cortex/project-context-kit/cache/` are ignored.
  - **Local memory cache removed.** Nothing read it. `session-start`,
    `wrap-up`, and the optional hook no longer write it, the COLD START flag
    is gone, and `doctor` offers to delete leftover cache files.
  - **`session-start` no longer rebases unprompted.** It pulls with
    `--ff-only`; on a diverged branch it shows incoming and local commits and
    asks before rebasing or merging.
  - **Semantic-registry checker:** banned synonyms now match
    case-insensitively, inside kebab-case names (`customer-id`), and for
    terms that start or end with non-word characters (`c++`); camelCase
    embedding (`chargeCustomer`) is still not caught; `CHANGELOG.md` is always skipped; a new optional
    `ignore` glob list in the registry JSON skips more. Projects relying on
    case-sensitive matching may see new findings in their quality gate.
  - **Release notes default to markdown.** `releaseNotesFile` may be `.md`
    (new default) or `.html`; HTML now requires an `html-authoring` skill to
    be available instead of assuming one.
  - **Install-location independent.** Skills resolve the plugin root from
    their own path (`references/paths.md`); `doctor` reads the installed
    version there. Existing `qualityGate` entries with an absolute checker
    path keep working.
  - **Harness-neutral questions:** skills name CoCo's `ask_user_question`
    and Claude Code's `AskUserQuestion` as examples instead of requiring
    one.
  - **Optional `PreCompact` hook** documented next to the `SessionStart`
    hook in `references/session-start-hook.md`; still no `SessionEnd` hook
    for `wrap-up`, which needs confirmation before pushing.
  - **Prompting and structure:** emphatic all-caps rules rewritten as plain
    rules with reasons (push gate unchanged); `frontier-interview` now sizes
    rounds to the tree, answers one-lookup facts inline, and has an explicit
    stop condition; skill descriptions shortened to about half their
    previous total; wrap-up's lite/sprint modes and bootstrap's templates
    moved to `references/wrap-modes.md` and
    `references/bootstrap-templates.md`.
  - **Contradictions fixed:** config-schema lists every config writer and its
    fields; the lite-wrap trigger matches its steps; the budget check runs
    after a wrap's memory edit; `semantic-registry` runs on direct request;
    `design-soul` points at `domain-vocabulary`'s ADR-lite format instead of
    copying it; `doctor`'s CLAUDE.md/AGENTS.md check reflects Claude Code's
    documented default — it reads `AGENTS.md` only when no `CLAUDE.md` is
    on the project path — and offers the `@AGENTS.md` shim for older
    versions or sessions that can't read `AGENTS.md` directly.

  No `config.json` field changed meaning; `configVersion` needs no
  migration beyond doctor's usual visibility check.

## 1.2.0

### Minor Changes

- Review-driven improvements across the lifecycle skills.

  - **`doctor` gains three checks:** more than one Session State bullet
    (changelog drift), bullets over 300 characters (counting wrapped lines),
    and a `CLAUDE.md` that shadows `AGENTS.md` for Claude Code. `wrap-up`
    treats either memory lint as over budget.
  - **`bootstrap`'s memory template** now opens with a Key Principle header,
    keeps Session State to exactly one bullet, and documents optional
    `Blockers` / `Known Gaps` sections and pointing at dated canonical-doc
    entries instead of restating them.
  - **Consistency fixes:** `session-start` now takes the advisory lock around
    its git pull; both `session-start` and `wrap-up` skip fetch/push cleanly
    when there's no `origin` remote; the lite-wrap trigger no longer
    contradicts itself; `config-schema.md` and `memory-budget.md` now name
    the skills that actually read and write them; shared paths live in a new
    `references/paths.md`.
  - Removed the unverified `disable-model-invocation` frontmatter from
    `bootstrap`.

## 1.1.0

### Minor Changes

- Fix `doctor`'s stale-memory-dir check so it never claims a directory is
  "safe to delete" when it may be the live store for Cortex Code's built-in
  per-project memory tool — now checks recency and always defers to the
  user. Also drop the `budgetKB` (6KB) memory-size ceiling; `budgetLines`
  (80) is now the only memory budget.

## 1.0.0

### Major Changes

- [`6d35731`](https://github.com/ashleylmartin/project-context-kit/commit/6d35731962a67e15595c22ebd0f14db1edfe3569) Thanks [@ashleylmartin](https://github.com/ashleylmartin)! - 1.0: adopt mattpocock-skills' authoring discipline and add two new vocabulary skills.

  - **New `writing-for-agents` skill** — a shared authoring standard (context
    pointers, progressive disclosure, completion-criteria rigor, leading
    words, anti-duplication/anti-sediment pruning) used both by this plugin's
    own maintainers and by anyone writing their own `AGENTS.md`/skills.
  - **New `codebase-design` skill** — deep-module vocabulary (module,
    interface, depth, seam, adapter, leverage, locality) for designing a
    module's shape. Routes any hard trade-off it surfaces into
    `domain-vocabulary`'s ADR-lite decision log rather than keeping its own.
  - **`domain-vocabulary` gains three capabilities**: concrete-scenario
    stress-testing for fuzzy domain relationships, cross-referencing stated
    rules against actual code, and an explicit 3-part test for when an
    ADR-lite entry is warranted (hard to reverse, surprising without
    context, result of a real trade-off — replacing the previous vaguer
    criterion). Also adds optional multi-context support via a root
    `CONTEXT-MAP.md` for large repos with more than one bounded context.
    `design-soul`'s ADR trigger now points at the same 3-part test.
  - **`bootstrap`/`doctor` gain lightweight version-awareness**: `bootstrap`
    now records the installed plugin's version in `config.json`'s new
    `configVersion` field; `doctor` flags a mismatch against the currently
    installed version and points at `CHANGELOG.md` (visibility only — not a
    migration mechanism).
  - **`help` gains a "how the skills fit together" map** covering all 12
    skills.
  - Minor duplication fixes in `doctor` (cross-references `session-start`'s
    lock-file format and plan-directory conventions instead of silently
    re-deriving them).

## 0.2.0

### Minor Changes

- [`2693436`](https://github.com/ashleylmartin/project-context-kit/commit/2693436b64545156945311c324d710a1bd64f3a7) - Harden the git-sync path based on current cross-session/cross-machine
  agent memory best practices: `wrap-up` now fetches before asking to push
  and retries once via rebase on a rejected push, shows the actual content
  diff of the memory file/canonical docs (not just commit subjects) before
  push confirmation as a defense against memory-poisoning-style content,
  and writes an advisory (never blocking) same-machine concurrency lock that
  `session-start` and `doctor` also check. Also documents an opt-in
  `SessionStart` hook (`references/session-start-hook.md`) that automates
  the git-pull/cache-sync mechanics before a session starts.

## 0.1.1

### Patch Changes

- [`cf848bc`](https://github.com/ashleylmartin/project-context-kit/commit/cf848bcc35f7c40023a135955e5956f54f68031e) - Fix a data-loss bug where `session-start`/`wrap-up`/`doctor`'s local
  runtime memory cache shared a directory with the built-in Cortex Code
  memory tool's per-project topic files, and silently deleted them during
  cache sync. The cache now lives at a path exclusive to
  `project-context-kit`, so there's nothing else nearby to sweep.
