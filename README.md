# Agent Review Playbook

A small reusable playbook for software work done by multiple agents with limited shared context.

This repository is intentionally narrow. It is not a platform, framework, or full methodology. It is a compact operating model for one recurring problem:

- one agent implements
- another agent reviews independently
- work must be closed without relying on chat memory or human babysitting at every step

## What This Solves

This playbook is designed to prevent common multi-agent failure modes:

- implementor self-certifies its own work
- passing tests are treated as sufficient even when they are weak
- scope is followed literally even when it is wrong or incomplete
- residual issues are written down vaguely and then ignored
- important context is lost between agents or sessions
- review becomes stale after code changes
- bugs are fixed locally without searching for the same class elsewhere

## What This Does Not Solve

This playbook does not replace:
- task prioritization
- repo-specific engineering rules
- CI, deployment, or release processes
- practical execution tooling such as tmux, worktrees, or job runners

It provides the collaboration layer, not the whole delivery system.

## Core Pieces

- `agent_workflow.md`: the main workflow
- `operating_notes.md`: practical rules for orchestration and re-review
- `tmux_orchestration.md`: how to run the playbook with tmux without confusing transport for coordination
- `templates/`: minimal artifacts
- `project_addendum.template.md`: repo-local localization layer for tests, lint, validation, and sensitive areas
- `CHANGELOG.md`: updates to the playbook itself


## Adoption

If you want to use this in another repository without additional explanation, start with `QUICKSTART.md` and create a repo-local addendum from `project_addendum.template.md`.

## Recommended Use

Use this playbook when:
- work is non-trivial
- multiple agents are involved
- agents do not share reliable memory
- the human wants review pressure without manually reconstructing every decision

Do not use full ceremony for trivial edits. The workflow includes an abbreviated rule for that case.
