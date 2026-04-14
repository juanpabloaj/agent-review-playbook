# Quickstart

Use this file when adopting the playbook in a new repository.

## Goal

Set up the minimum structure so two agents can collaborate with:
- one implementor
- one reviewer
- durable state on disk
- a clear closure rule

## 1. Copy the minimum files into the target repository

Required:
- `agent_workflow.md`
- `operating_notes.md`
- `tmux_orchestration.md` if you will use tmux
- `templates/contract.md`
- `templates/implementation_record.md`
- `templates/review_verdict.md`
- `templates/board_entry.md`

Optional but recommended:
- `project_addendum.template.md`

## 2. Create the repository-local coordination files

Suggested layout:

```text
<repo>/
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

This layout is suggested, not required. Any equivalent durable layout is acceptable.

## 3. Create a board entry for the first work item

Copy `templates/board_entry.md` and fill in:
- work item title
- owner
- reviewer
- write scope
- artifact paths
- next action

A work item should not start without a visible board entry.

Suggested board states:
- `in_progress`
- `ready_for_review`
- `re_review_required`
- `blocked`
- `done`

Use `re_review_required` when the reviewer already issued a verdict and the code
or artifacts changed afterward. This prevents stale reviews from being mistaken
for current ones.

## 4. Add a local project addendum

Create one small repo-specific file using `project_addendum.template.md`.
It should answer only:
- where artifacts live in this repo
- how to run tests
- how to run lint/format
- what counts as runtime validation here
- which files or directories should never be edited casually
- which external integrations require extra caution

Do not rewrite the whole workflow in the addendum. Keep it local and short.

## 5. Start the work item

The implementor writes:
- `contract.md`

Then the implementor does the work and writes:
- `implementation_record.md`

Then the reviewer writes:
- `review_verdict.md`

If runtime validation is needed, someone writes:
- `validation_record.md`

## 6. Closure rule

Do not close the work item unless:
- the contract exists
- the implementation record exists
- the review verdict exists
- validation exists when required
- no `scope insufficiency` remains unresolved
- artifacts reflect the current code state

## 7. If using tmux

Follow `tmux_orchestration.md`.

Most important rule:
- tmux output is not proof of progress
- the board and artifacts are the source of truth

## 8. If a real bug is found

Do not only patch the local symptom.

Apply the bug response rule:
1. fix it
2. search for the same class elsewhere
3. add a regression test
4. note which workflow step should have caught it

## 9. If review becomes stale

If code or artifacts changed after review, the next review must be done from the current filesystem state only.

Before that review happens, move the board state to `re_review_required`.

Do not trust:
- old grep output
- old verdict text
- old memory of the code

## 10. Minimal success criteria

This playbook is working in a new repository if:
- the human does not need to reconstruct state by reading chat logs
- the reviewer catches gaps the implementor did not catch
- agents do not close work only because tests passed
- stale reviews and false fix claims are forced back to the filesystem for verification
