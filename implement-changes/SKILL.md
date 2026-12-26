---
name: implement-changes
description: Use when implementing a feature, multi-step refactor or fix,
  milestone, or existing design document, breaking implementation into ordered
  commits, or stepping through commit-by-commit review. Guides incremental
  milestones, thin end-to-end paths, commit ordering, branch workflow, and
  commit-by-commit review.
---

# Implement Changes

Implement a feature, milestone, design document, or multi-step change in small,
reviewable commits. For a change that fits in one commit, follow
`how-to-commit` alone.

Read the design document if one exists (usually `DESIGN.md`), along with
repository guidance and affected files. Ask any open question that blocks the
current milestone before writing code.

## Build Incrementally

Follow the milestones in the design document when one exists. Otherwise, give
each milestone one clear, testable outcome. Separate read and write
capabilities when practical (for example, `plan` before `apply`) so each
milestone is easy to verify and revert.

Get one thin end-to-end path working before adding broader coverage or
secondary requirements. Keep required failure handling complete (such as
reporting a failed API call and exiting non-zero). Skip unrequested features or
extra hardening (such as retries nobody asked for).

For a multi-commit milestone, order commits in three stages. Skip stages that
do not apply, and fold small single-caller helpers into their consumer per
`how-to-commit`:

1. Build each large new component in its minimal form with tests through its
   contract, adding only the fields and operations the first end-to-end path
   needs.
2. Connect the components into one working end-to-end path before adding a
   second behavior to any component.
3. Add remaining behaviors to the working path, one commit at a time.

Each commit must work without later commits. Add a tool, test fixture, or
startup change in the first commit that needs it.

For example, a milestone adding live `plan` for repository description and
topics to a CLI that already has offline `lint`:

| #   | Stage             | Commit                                            |
| --- | ----------------- | ------------------------------------------------- |
| 1   | Minimal component | `feat: add GitHub client for repository metadata` |
| 2   | Connect           | `feat: add plan command for description diffs`    |
| 3   | Add behavior      | `feat(plan): include repository topics in diffs`  |

The client starts with a read-only call for repository description. The first
commit that needs topics or write calls adds them.

Treat any planned commit list as a guide, and adjust commit boundaries to fit
the actual diff. Follow `how-to-commit` for each commit's contents, size,
splitting, and message.

Verify every commit with concrete checks that test the expected outcome. For
example, "`plan` prints `~ repository.description` and the fake server receives
only `GET` requests" states the expected result, whereas "test `plan`" does
not.

When implementation shows that a documented contract or milestone outcome must
change, confirm user-visible or breaking changes with the user first. Then
update the design document, the component, and its callers together.

## Review Workflow

Do not commit, amend, rebase, or push without authorization. Stop after each
milestone and wait for approval unless the user already authorized continuing.
When commits are not authorized, stop after each commit-sized change and report
the checks you ran.

Put each separately reviewed commit or pull request on its own branch instead
of combining unrelated commits onto one branch. For dependent commits on
separate branches, base each branch on its predecessor (or rebase the next
branch after the earlier one merges).

When authorized to amend during commit-by-commit review, update only the
checked-out commit and note its previous ID if later commits sit on top of it.
Do not rebase later commits until the user asks to advance. When advancing,
rebase them onto the amended commit and rerun their checks.
