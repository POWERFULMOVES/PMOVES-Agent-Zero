# Codex CLI

Use Codex for repository inspection and explicitly scoped coding tasks. Headless runs default to a read-only sandbox with approvals disabled, so any action outside that boundary fails closed. Never use Codex's sandbox-bypass, full-access, or Git-repository-check-bypass flags through this orchestrator.

Set `WORKDIR` to the exact repository worktree assigned to the current lane. Do not share that worktree with another agent or job. If the configured sandbox cannot start, stop and report the runtime limitation instead of weakening the boundary.

## Install And Probe

```bash
command -v codex >/dev/null || npm install -g @openai/codex
codex --version
```

## Optional Plugin-Owned Login

If the settings screen connected Codex with plugin-owned device login, run Codex with:

```bash
export CODEX_HOME=/a0/usr/plugins/_orchestrator/data/codex
```

Keep this credential store separate from every external Codex CLI login. If Codex reports missing auth, prefer the plugin settings device-code login when available. Otherwise run `codex login`, relay the device/browser instructions to the user, wait for confirmation, and retry the smoke prompt.

## Worktree Preflight

```bash
test -n "${WORKDIR:-}" || { echo "WORKDIR is required"; exit 1; }
git -C "$WORKDIR" rev-parse --show-toplevel >/dev/null
```

## Smoke Prompt

```bash
cd "$WORKDIR"
codex exec --sandbox read-only --ask-for-approval never "Respond exactly: TERMINAL_AGENT_SMOKE_OK"
```

## Read-Only Task

```bash
cd "$WORKDIR"
codex exec --sandbox read-only --ask-for-approval never "$TASK"
```

## Explicitly Approved Workspace Write

Do not run a write task until the user gives explicit user approval for the exact task and worktree. Set `CODEX_ALLOW_WRITES=1` only for that invocation. Keep `never` as the headless approval policy so out-of-sandbox escalation is rejected rather than left waiting for an unavailable prompt.

```bash
test "${CODEX_ALLOW_WRITES:-0}" = "1" || { echo "Explicit write approval is required"; exit 1; }
git -C "$WORKDIR" rev-parse --show-toplevel >/dev/null
cd "$WORKDIR"
codex exec --sandbox workspace-write --ask-for-approval never "$TASK"
```

Inspect the diff and verify that no path outside the assigned worktree changed. Return the lane to read-only mode after the task. If the settings screen has a model override, add `-m "$MODEL"` before the prompt.
