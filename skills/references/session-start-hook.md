# Optional hooks

Two opt-in Cortex Code hooks that automate mechanical parts of this kit's
lifecycle: a `SessionStart` hook for the git pull, and a `PreCompact` hook
that reminds the agent to save Session State before context is
summarized. Both events are documented for CoCo CLI and Desktop
([extensibility](https://docs.snowflake.com/en/user-guide/cortex-code/extensibility),
[Desktop hooks](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code-desktop/hooks)).

## What hooks can and can't do

A hook runs a shell command; its stdout comes back as plain text or JSON.
It can't invoke a skill or exercise judgment, so these hooks only cover
deterministic steps. Plan hygiene, the drift check, and every write to
memory still happen in `session-start` / `wrap-up`.

Keep hook output to a short status line. A hook that fires often (any
per-tool hook) prints nothing on success — output there lands in context
on every call.

There is deliberately no `Stop` or `SessionEnd` hook for `wrap-up`. Those
events can't gather confirmation, so anything they run is unattended —
incompatible with `wrap-up`'s confirm-before-push review of the memory
diff. Committing and pushing stay a human-confirmed, agent-run action.

## SessionStart: fast-forward pull

Save as `.snowflake/cortex/hooks/session-start-sync.sh` (project-local)
and `chmod +x` it:

```bash
#!/bin/bash
# SessionStart hook: fast-forward pull only; leaves anything else for session-start.
set -euo pipefail

CONFIG=".snowflake/cortex/memory/config.json"
[ -f "$CONFIG" ] || exit 0   # not a project-context-kit project — no-op

MEMORY_FILE=$(node -pe "require('./$CONFIG').memoryFile" 2>/dev/null) || exit 0
[ -n "$MEMORY_FILE" ] || exit 0

STATUS="no remote"
if git rev-parse --is-inside-work-tree >/dev/null 2>&1 && git remote get-url origin >/dev/null 2>&1; then
  git fetch origin --quiet 2>/dev/null || true
  BRANCH=$(git branch --show-current)
  if [ "$(git rev-parse HEAD)" = "$(git rev-parse "origin/$BRANCH" 2>/dev/null)" ]; then
    STATUS="up to date"
  elif git merge --ff-only "origin/$BRANCH" --quiet 2>/dev/null; then
    STATUS="fast-forwarded"
  else
    STATUS="diverged or local-ahead — left for session-start"
  fi
fi

SESSION_STATE=$(grep -A1 '## Session State' "$MEMORY_FILE" 2>/dev/null | tail -n +2 || true)
printf 'project-context-kit: %s (%s).\nLast recorded session state: %s\n' \
  "$(git branch --show-current 2>/dev/null || echo unknown)" "$STATUS" "$SESSION_STATE"
```

It never rebases or forces: a hook can't ask the user how to resolve a
divergence, so it fails closed and reports it.

## PreCompact: save Session State first

Compaction summarizes the conversation, which can drop details the next
`wrap-up` needs. This hook prints a reminder; the agent decides whether
anything changed. Save as `.snowflake/cortex/hooks/pre-compact-reminder.sh`
and `chmod +x` it:

```bash
#!/bin/bash
# PreCompact hook: remind the agent to record Session State before compaction.
CONFIG=".snowflake/cortex/memory/config.json"
[ -f "$CONFIG" ] || exit 0
MEMORY_FILE=$(node -pe "require('./$CONFIG').memoryFile" 2>/dev/null) || exit 0
printf 'project-context-kit: before compacting, if active work or Next items changed, update the Session State bullet in %s (wrap-up Step 1 rules).\n' "$MEMORY_FILE"
```

The docs confirm `PreCompact` fires before compaction and can't block it;
they don't state whether a `PreCompact` hook's stdout reaches the agent
before the summary is written. If the reminder doesn't appear in your
sessions, this hook does nothing harmful — remove it.

## Wiring them up

Add to `.snowflake/cortex/settings.json` (or `.cortex/settings.json`) in
the project — workspace-scoped, since the scripts assume they run from the
project root. Include only the hooks you want:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "",
        "hooks": [
          { "type": "command", "command": "./.snowflake/cortex/hooks/session-start-sync.sh", "timeout": 15 }
        ]
      }
    ],
    "PreCompact": [
      {
        "matcher": "",
        "hooks": [
          { "type": "command", "command": "./.snowflake/cortex/hooks/pre-compact-reminder.sh", "timeout": 5 }
        ]
      }
    ]
  }
}
```

The `SessionStart` hook's stdout becomes context for the new session; run
`session-start` anyway for plan hygiene and the full report.

## Why this is opt-in, not installed by `bootstrap`

Hooks are a user/workspace setting that changes what runs around every
session in a project. `bootstrap` points at this file and leaves the
install to the user, consistent with the rest of this plugin's
confirm-first behavior.
