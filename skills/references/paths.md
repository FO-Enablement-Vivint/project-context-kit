# Shared paths and conventions

The single definition of every machine-local path, shared snippet, and
shared list the lifecycle skills use. `session-start`, `wrap-up`, and
`doctor` point here instead of carrying their own copies — run the snippet
from this file when a step names it.

## Plugin root

The directory two levels above any `skills/<name>/SKILL.md` in this plugin
(the one holding `.cortex-plugin/` or `.claude-plugin/` and `scripts/`).
Resolve it from the path of the skill file you loaded, not from a fixed
install location — the plugin can be installed anywhere, by either harness.

- **Installed version**: `version` in `<plugin root>/.cortex-plugin/plugin.json`
  (or `.claude-plugin/plugin.json` if that's the one present; both carry
  the same version).
- **Drift checker**: `<plugin root>/scripts/check-semantic-registry.mjs`.
  `qualityGate` refers to it through the `{pluginRoot}` token (below), so
  the committed config works on every machine and install location.

### The `{pluginRoot}` token

A `qualityGate` entry may contain the literal token `{pluginRoot}`, e.g.
`node {pluginRoot}/scripts/check-semantic-registry.mjs .`. Before running
such an entry, replace every occurrence of the token with the plugin root
resolved above, **wrapped in single quotes** (any `'` inside the path
written as `'\''`), then run the result from the project root. Quoting the
root alone is enough even when the path contains spaces — the shell joins
`'/path with space'/scripts/...` into one word:

```
node '/Users/me/My Plugins/project-context-kit'/scripts/check-semantic-registry.mjs .
```

No environment variable is involved; the agent running the gate does the
substitution. Entries without the token run exactly as written, so older
configs with an absolute checker path keep working (`doctor` offers to
convert them).

## Advisory concurrency lock

`git rev-parse --git-path project-context-kit.lock` — normally
`.git/project-context-kit.lock`. Inside `.git/`, so it's never committed
and needs no `.gitignore` entry. Outside a git repo the path is empty and
every lock step is skipped (bootstrap requires git, so this is rare).

Contents, one `key=value` per line:

```
session=<random id for the session that wrote it>
host=<hostname>
epoch=<UTC seconds>
started=<UTC ISO-8601>
```

A lock is **live** when its `host` matches `hostname` and `epoch` is less
than 30 minutes (1800 s) old; anything else is **stale**. Advisory only: a
live lock produces a notice, never a block. A session removes a lock only
when its `session` value is that session's own id.

**Acquire** (prints the id — keep it for the release step, since each
shell call is a fresh process):

```bash
LOCK="$(git rev-parse --git-path project-context-kit.lock 2>/dev/null)"
SESSION_ID="$(od -An -N6 -tx1 /dev/urandom | tr -d ' \n')"
NOW="$(date -u +%s)"
if [ -n "$LOCK" ] && [ -f "$LOCK" ]; then
  L_HOST="$(sed -n 's/^host=//p' "$LOCK")"; L_EPOCH="$(sed -n 's/^epoch=//p' "$LOCK")"
  if [ "$L_HOST" = "$(hostname)" ] && [ $((NOW - ${L_EPOCH:-0})) -lt 1800 ]; then
    echo "NOTICE: another project-context-kit session holds the lock: $(tr '\n' ' ' < "$LOCK")"
  else
    rm -f "$LOCK"
  fi
fi
if [ -n "$LOCK" ] && [ ! -f "$LOCK" ]; then
  printf 'session=%s\nhost=%s\nepoch=%s\nstarted=%s\n' "$SESSION_ID" "$(hostname)" "$NOW" "$(date -u +%FT%TZ)" > "$LOCK"
fi
echo "SESSION_ID=$SESSION_ID"
```

**Release** (substitute the id the acquire step printed):

```bash
LOCK="$(git rev-parse --git-path project-context-kit.lock 2>/dev/null)"
[ -n "$LOCK" ] && [ "$(sed -n 's/^session=//p' "$LOCK" 2>/dev/null)" = "<SESSION_ID>" ] && rm -f "$LOCK"
```

**Check only** (`doctor`):

```bash
LOCK="$(git rev-parse --git-path project-context-kit.lock 2>/dev/null)"
if [ -n "$LOCK" ] && [ -f "$LOCK" ]; then
  L_HOST="$(sed -n 's/^host=//p' "$LOCK")"; L_EPOCH="$(sed -n 's/^epoch=//p' "$LOCK")"
  AGE=$(( $(date -u +%s) - ${L_EPOCH:-0} ))
  if [ "$L_HOST" = "$(hostname)" ] && [ "$AGE" -lt 1800 ]; then
    echo "LIVE (${AGE}s old): $(tr '\n' ' ' < "$LOCK")"
  else
    echo "STALE: $(tr '\n' ' ' < "$LOCK")"
  fi
fi
```

## Pre-1.3 machine-local files — leftovers only

Before 1.3.0 the plugin kept a mirror of the memory file and its
lock under `$HOME/.snowflake/cortex/project-context-kit/cache/`. Nothing
reads either any more; `doctor` offers to delete them.

## Old (pre-0.2) cache directory — not ours anymore

`$HOME/.snowflake/cortex/memory/projects/<sanitized-cwd>/` (leading `/`
stripped, remaining `/` replaced with `-`) — also the live store of Cortex
Code's built-in per-project memory tool. Never sweep or delete it; see
`doctor`'s migration check.

## Plan-directory conventions

Checked when `planSources` is empty (`session-start` Step 4, `doctor`
Step 3, `bootstrap` Step 2). Uses `find`, not shell globs — zsh errors on
an unmatched glob before the command runs:

```bash
for dir in .snowflake/cortex/plans specs changes docs/plans; do
  n=$(find "$dir" -maxdepth 1 -type f 2>/dev/null | grep -v /archive/ | wc -l | tr -d ' ')
  [ "$n" != "0" ] && echo "$dir: $n file(s)"
done
```
