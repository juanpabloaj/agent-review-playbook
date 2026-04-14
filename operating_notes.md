# Operating Notes

This file covers practical execution details that are not part of the core workflow.

## 1. Keep the artifact set small

Default durable artifacts per work item:
- `contract.md`
- `implementation_record.md`
- `review_verdict.md`
- `validation_record.md` only when runtime validation is needed

Do not create extra artifacts unless they change a real decision.

## 2. Use a visible board

For multi-agent work, keep one small board file with at least:
- work item id or title
- status
- owner
- reviewer
- write scope
- artifact paths
- blocker
- next action

The board is the quickest way to see current state without reading the full chat.

Recommended status values:
- `in_progress`
- `ready_for_review`
- `re_review_required`
- `blocked`
- `done`

Use `re_review_required` when:
- a review verdict already exists
- code or artifacts changed after that verdict
- the old verdict is now stale and must not be trusted

This state is different from `ready_for_review`.
- `ready_for_review` means the next review is the first real review for the current work state
- `re_review_required` means there was a prior review, but it was invalidated by later changes

## 3. Re-review must be filesystem-based

If code or artifacts change after a review verdict:
- the next review must be a fresh review against the current files on disk
- the reviewer must not rely on old grep results, old verdict text, or memory of prior state
- the board should move to `re_review_required`, not back to `ready_for_review`

This rule exists because stale reviews are one of the most common multi-agent failures.

## 4. Fix claims must be verified against disk

If the implementor claims a blocker is fixed, verify the exact changed lines in the file on disk before accepting resubmission.

This can be done by:
- reading the file directly
- grepping the exact pattern
- rerunning the specific command that previously failed

Do not accept "fixed" as a narrative claim.

## 5. tmux is transport, not coordination

See `tmux_orchestration.md` for the practical launch, monitoring, and intervention pattern.


`tmux` is useful for:
- running multiple agents in parallel
- observing live progress
- reattaching to sessions

`tmux` is not a substitute for:
- artifacts
- the board
- review verdicts
- closure rules

Use tmux for execution. Use the workflow for control.

## 6. Ownership matters

For each work item or subtask, define:
- owner
- write scope
- expected output

This prevents overlap, accidental edits, and reviewers silently turning into implementors.

## 7. Disagreement rule

If implementor and reviewer disagree on correctness, scope, or test sufficiency:
- the work item is `blocked`
- the blocker must be written as a concrete unresolved issue
- escalation to a human should be a focused question, not an open-ended debate

## 8. Suggested repo layout

This is a suggestion, not a requirement:

```text
project/
  docs/
    agent_board.md
    process_audit.md
    artifacts/
      <work-item>/
        contract.md
        implementation_record.md
        review_verdict.md
        validation_record.md
```
