# tmux Orchestration

This file explains how to use `tmux` as the execution layer for the playbook.

## Purpose

Use `tmux` when multiple agents need to run in parallel in the same repository.

`tmux` is useful for:
- isolated long-running sessions
- parallel implementor / reviewer execution
- reattaching after interruption
- live monitoring of agent terminals

`tmux` is **not** a substitute for:
- artifact files
- the board
- review verdicts
- closure decisions

It is transport and visibility, not semantic coordination.

## Minimum Session Model

Recommended default:
- one tmux session per repository or trial
- one pane for the implementor
- one pane for the reviewer
- optional third pane for orchestrator notes or an additional validator

Suggested pane mapping:
- pane `0.0`: implementor
- pane `0.1`: reviewer

## Private Socket Pattern

Do not reuse the user's personal tmux server.
Use a private socket.

Example:

```bash
SOCKET="${TMPDIR:-/tmp}/agent-review-playbook/playbook.sock"
mkdir -p "${TMPDIR:-/tmp}/agent-review-playbook"
tmux -S "$SOCKET" new-session -d -s work -c /path/to/repo
```

## Suggested Launch Sequence

```bash
SOCKET="${TMPDIR:-/tmp}/agent-review-playbook/playbook.sock"
mkdir -p "${TMPDIR:-/tmp}/agent-review-playbook"

# create session

tmux -S "$SOCKET" new-session -d -s work -c /path/to/repo

# split reviewer pane

tmux -S "$SOCKET" split-window -h -t work:0 -c /path/to/repo

# attach later

tmux -S "$SOCKET" attach -t work
```

## State File

Before launching agents, write a small state file to durable local storage.

Example:

```text
# /tmp/tmux_agents_state.md
- session: work
- pane 0.0 -> implementor | task: WI-001 | status: running
- pane 0.1 -> reviewer | task: WI-001 | status: running
- repo: /path/to/repo
- board: docs/agent_board.md
```

The state file is not the source of truth for closure. It is only an operational aid for reattachment and monitoring.

## Sending Commands Safely

For long prompts or prompts with special characters, send text literally and press Enter separately.

Example:

```bash
tmux -S "$SOCKET" send-keys -t work:0.0 -l -- "$PROMPT"
sleep 1
tmux -S "$SOCKET" send-keys -t work:0.0 Enter
```

Why:
- literal send avoids shell mangling of complex prompts
- sending Enter separately reduces truncated or partially submitted prompts

## Monitoring

Capture panes by joining wrapped lines.

Example:

```bash
tmux -S "$SOCKET" capture-pane -p -J -t work:0.0 -S -120
```

Use this to inspect:
- whether the agent is progressing
- whether it is blocked on a prompt
- whether it is repeating stale reasoning

## What Counts As Progress

A quiet pane does **not** prove useful progress.
A pane showing a progress spinner does **not** prove correct progress.

Count real progress only when one of these happens:
- a required artifact is written or updated
- the board changes state meaningfully
- a concrete reviewer verdict is produced
- a blocker is resolved in the file on disk

If tmux output and the filesystem disagree, trust the filesystem.

## Required Orchestrator Interventions

The orchestrator should intervene when any of the following appears:

1. The implementor keeps changing code but does not write required artifacts.
2. The reviewer repeats an old verdict after files changed.
3. An agent claims a fix that is not present in the file on disk.
4. A pane is blocked on an interactive prompt and cannot continue unattended.
5. Review findings are soft notes instead of `accepted risk`, `deferred debt`, or `scope insufficiency`.
6. The board says `ready_for_review` but the artifacts or code do not support that state.

## Permission Guidance

Do not launch agents with broader permissions than necessary.

Recommended default:
- implementor with workspace-write and approval-on-request behavior
- reviewer with normal permissions unless a stronger mode is explicitly justified

Do not default to bypass or dangerous modes just to reduce friction.

## Re-review Rule

If the reviewer has already issued a verdict and the code or artifacts changed afterward, the next review must be a fresh review against the current filesystem state.

In practice:
- reread the current files on disk
- do not rely on old grep output
- do not rely on memory of prior blocked findings
- replace stale blocker text instead of appending to it

## Final Rule

A tmux session is only healthy if its state matches the repository state.

If the panes say one thing and the board, artifacts, or files say another, the session is not trustworthy until reconciled.
