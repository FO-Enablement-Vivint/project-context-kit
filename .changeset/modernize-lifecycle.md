---
"project-context-kit": minor
---

Modernization pass: bug fixes, calmer prompting for current models, and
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
