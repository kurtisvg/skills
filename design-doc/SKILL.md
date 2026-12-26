---
name: design-doc
description: Use when planning or designing a feature, multi-component change,
  or contract-changing fix before implementation, or when writing or revising a
  design document. Guides requirements, public interface, component boundaries
  and graphs, component contracts, major alternatives, open
  questions, and ordered milestones.
---

# Design Document

Write a design document before coding a new feature, a multi-component change,
or a fix that changes a contract. Skip it for small fixes that touch one
function and change no contract.

Match the document's length to the change: half a page for a small feature,
most sections for a new system. Focus on contracts, invariants, and tradeoffs
rather than implementation code that goes stale. Work from the outside in,
starting with requirements and what callers see before internal boundaries.

## Clarify Requirements

Read the request, repository guidance, and affected code before writing. Ask
questions upfront only when missing requirements or constraints block a useful
draft. For other open choices, pick a sensible default, design around it, and
record the question and any unverified assumptions in `Open Questions`.

Spell out three things:

- Goals: observable outcomes rather than vague qualities ("rejects invalid
  config offline with line numbers", not "good developer experience"). Rank
  goals when they can conflict, such as security over convenience.
- Hard constraints: non-negotiable limits such as security boundaries,
  compatibility, performance, or dependency budgets. Do not trade these away.
- Non-goals: related outcomes you are leaving out, such as managing repository
  visibility or deleting repositories.

Guard scope while designing. Build only for stated requirements and real
constraints, not speculative features, extra hardening, or "just in case"
extensibility. Leave unrequested adjacent ideas out or list them in
`Non-Goals`. Later milestones are only for stated requirements that earlier
milestones defer.

## Define the Public Interface

Start with what end users or callers see. For a change to an existing
interface, show only what changes. Depending on the project, describe:

- CLI commands, flags, defaults, output, and exit codes.
- Configuration or file formats, with a short example.
- HTTP endpoints, request and response shapes, or UI flows.
- Exported library types, functions, and options.

State key invariants and caller-visible errors. Leave out speculative flags,
config knobs, or auto-detection until a concrete requirement demands them.

For example, a repository-settings CLI exposes three commands and a small YAML
file:

```text
gh-iac lint  [--config .github/config.yaml]
gh-iac plan  [--config .github/config.yaml] [--repo <owner/name>]
gh-iac apply [--config .github/config.yaml] [--repo <owner/name>]
```

```yaml
version: 1
repository:
  description: Decentralized GitHub repository settings CLI
```

## Design the System

Skip this section for a single-component change. Otherwise, inspect existing
components and their callers first, and follow existing boundaries instead of
moving responsibilities just to simplify new code. Leave out internal
implementation details.

Pick the simplest design that meets the requirements. Favor the standard
library over new dependencies. Stick with library defaults (such as parser
limits or HTTP timeouts) unless a real requirement proves they fall short.

Focus on core abstractions and components rather than every utility module. A
component may map to an abstraction, a package, or a service. List each new,
modified, or relevant existing component with its status, responsibility, key
boundaries (what it does not do), and owned resources. For example, adding live
`plan` and `apply` to an existing CLI:

- CLI (`cmd`, Modified): parses flags, formats diffs, and sets exit codes. Does
  not call the GitHub API directly.
- Config (`internal/config`, Unchanged): loads and validates
  `.github/config.yaml`. Has no network dependencies.
- GitHub Client (`internal/github`, New): owns the HTTP transport, calls the
  GitHub REST API, and computes or applies diffs.

Add a component graph (ASCII or Mermaid) showing how core abstractions depend
on and interact with each other:

```mermaid
graph LR
  CLI -->|loads| Config
  CLI -->|plans| GitHubClient[GitHub Client]
  CLI -->|applies| GitHubClient
  GitHubClient -->|reads| Config
```

This graph shows that `Config` stays independent of `GitHub Client` and that
dependencies flow in one direction, without clutter from small helper modules.

Skip step-by-step call chains for ordinary flows. Add a short ordering or
failure note only when cross-component recovery is non-trivial (such as
rerunning `plan` after an `apply` failure to see the remaining diff).

## Design Each Component

Write a focused contract for each new or modified component. Start with the
component the entry point calls so caller needs shape the components beneath
it. Skip any component whose full contract is already in `Public Interface`
(such as a single-package library or thin CLI entry point).

State everything a caller can rely on:

- Exported operations, with signatures and one typical call.
- Caller-visible errors and key invariants.
- Owned data and resources, and when the component releases them.

Include only the operations the interface needs, with no fields, columns, or
methods for speculative future work.

For example, the new `internal/github` package exports:

```go
// New returns a client bound to one validated owner/name repository.
// Returns an error if token is empty or malformed.
func New(token string, repo Repo, opts ...Option) (*Client, error)

// Plan fetches live GitHub state and returns changes needed to match cfg.
func (c *Client) Plan(ctx context.Context, cfg config.Config) (ChangeSet, error)

// Apply executes changes against GitHub in safe order.
func (c *Client) Apply(ctx context.Context, changes ChangeSet) error
```

Typical call: `changes, err := client.Plan(ctx, cfg)`. Supported options are
`WithBaseURL` and `WithHTTPClient` (used in tests with `httptest.NewTLSServer`).
Caller-visible errors are input validation errors from `New`, transport errors,
and `*APIError` (HTTP status and message, never including the token). `Client`
owns its HTTP transport, holds no persistent local state, and needs no `Close`.

## Consider Alternatives

A choice is major when it is expensive to reverse after implementation or
affects more than one component. Compare two or three real options before
recommending one.

Weigh alternatives for choices such as:

- New dependencies (compare with the standard library and existing code, and
  check that the dependency is actively maintained).
- New components (compare with extending an existing component).
- Responsibility ownership across components.
- Storage location (database table, file, or memory).
- Execution timing (inline in a request or in a background task).
- Failure-prone step order and the state left after partial failure.
- Hard-to-change contracts (schema, file format, public API, or CLI).

For each major choice, describe every option in one sentence, name your pick,
and explain why it beats the rejected options. For example, deciding how
`apply` computes changes:

- Recompute the diff live during `apply` (chosen): avoids versioning and
  securing a plan file format and keeps `apply` idempotent against recent
  changes.
- Save `plan -o plan.json` and pass it to `apply` (rejected): adds a serialized
  artifact format to version and validate for a single-repo CLI.

Skip alternatives for routine choices, and do not pad the list with strawman
options.

## Optional Sections

Include these sections only when they matter for the change. Leave out any
section that does not apply instead of writing boilerplate.

Include `## Risks` when the change brings real security, safety, or operational
risks. Common triggers include untrusted input, secrets, persistent state,
resource limits, or external side effects. Focus on trust boundaries and
failure modes that shape the design.

Include `## Migration` only when changing an existing public API, file format,
schema, or deployed service. Cover backwards compatibility, migration steps,
and rollback.

Include `## Verification` when testability shapes the design. For example, test
`internal/github` against an `httptest.NewTLSServer` fake via `WithBaseURL` and
`WithHTTPClient` instead of adding test hooks to production code.

## Outline Milestones

Outline ordered milestones instead of per-commit line estimates, which go stale
once coding starts. Skip this section for a small single-milestone change.

Start with the smallest set of milestones that delivers a working vertical
slice and real value, then build up incrementally. Each milestone should
deliver one clear, testable outcome and leave the system working, with full
failure handling for the behaviors it adds. Separate read and write
capabilities when practical (for example, `plan` before `apply`), and reserve
later milestones for broader coverage and secondary stated requirements. Note
dependencies only when they differ from list order.

For example, adding live `plan` and `apply` to the existing CLI:

1. Minimal `plan`: `gh-iac plan` fetches live state and prints the diff for
   `repository.description` without mutating GitHub.
2. Minimal `apply`: `gh-iac apply` updates `repository.description` on GitHub
   so a follow-up `plan` reports no changes.
3. Remaining repository settings: extend `plan` and `apply` to topics and
   repository feature flags.

## Document Structure

Write the design to a local file by default, unless the user asks to keep it in
the conversation. Prefer `DESIGN.md`, or follow a path the user names or the
repository's existing design-doc convention. Revise an existing document for
the same feature instead of creating a duplicate, and never overwrite a design
for a different feature.

The outline below shows common sections, not a rigid checklist. Choose,
rename, or omit sections judiciously based on what the change needs:

```markdown
# Design: <Title>

- Status: Draft | Accepted | Rejected | Superseded
- Created: YYYY-MM-DD
- Depends on: <links to related designs, omit if none>

## Summary
Problem and chosen design in one paragraph.

## Problem
Current behavior, then what is wrong or missing.

## Goals
Verifiable goals (ranked if conflicting) and hard constraints.

## Non-Goals
Related outcomes explicitly left out.

## Design
### Overview
The approach in a few sentences before details.
### Public Interface
End-user or developer API, file formats, invariants, and errors.
### System Design
Core abstractions and component graph.
### Component Designs
Contracts for new or modified components not already in Public Interface.

## Alternatives Considered
Options, choice, and rationale for major choices.

## Risks
Security, safety, or operational risks and failure modes.

## Migration
Compatibility, migration steps, and rollback.

## Verification
Testing constraints that shape the design.

## Milestones
Minimal, incremental, ordered milestones.

## Open Questions
Unresolved choices with options, recommended defaults, and assumptions.
```

Frame each item in `Open Questions` with concrete options and your recommended
default so the user can approve or override it quickly. For example:

- Should `plan` and `apply` also fall back to `git remote origin` when `--repo`
  and `GITHUB_REPOSITORY` are unset?
  - Option A (recommended): require `--repo` or `GITHUB_REPOSITORY` to avoid
    git subprocess parsing in v1.
  - Option B: parse `git remote origin` as a fallback.

Move long calculations or supporting evidence to an `## Appendix` section at
the end.

Status values for the header metadata:

| Status     | Meaning                                                  |
| ---------- | -------------------------------------------------------- |
| Draft      | The design is open for changes.                          |
| Accepted   | The user approved the design. Work may still be ongoing. |
| Rejected   | The user declined the design.                            |
| Superseded | A later design replaces this one. Link to that design.   |

After saving the document, reply with the file path, a brief summary, and each
open question with its recommended default. Writing a design document does not
authorize implementation, commits, or pushes. Wait for approval unless the user
already authorized the work.
