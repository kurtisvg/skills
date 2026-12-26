---
name: how-to-commit
description: Use when writing or reviewing commit messages, preparing or sizing
  a commit, or making an authorized commit. Guides small atomic commits,
  Conventional Commits messages, and commit verification.
---

# How to Commit

Make small, focused commits that a reviewer can read, test, and revert one at a
time.

## Make Small, Atomic Commits

An atomic commit contains one coherent change. Keep the implementation, its
tests, its docs, and the matching manifests and lockfiles together. Split
independent changes instead of splitting one change by file type. Do not defer
required tests or prerequisites to a later commit.

Keep `.gitignore` entries and documentation (such as `README.md` or
`DEVELOPMENT.md`) scoped strictly to what exists in the commit. Do not add
ignore rules or documentation for future commits.

For example, a fix for expired password-reset links belongs with its regression
test and any required docs. An unrelated login-page redesign belongs in another
commit.

Before choosing what goes in a commit, inspect the request, the code, and all
staged, unstaged, and untracked changes. Preserve unrelated work.

### Keep Commits Small

Target under 250 added lines per commit, with a hard limit of 500 added lines
across code and tests. Run `git diff --cached --numstat` before committing, or
compare against the parent commit when amending. If a commit or amendment would
cross 500 added lines, stop and split the change instead of exceeding the
limit.

Avoid tiny orphan commits that have only one caller. Fold a small helper commit
into its sole consumer when the combined commit stays under the size limit.

### Split Large Changes

When a single feature grows past 500 added lines, split it along working
boundaries so every commit compiles and passes its own tests:

- Refactor existing code first in a small `refactor:` commit with no behavior
  change, then add the feature on top.
- Land a thin vertical slice end to end for one minimal case, then add
  remaining fields, resource types, or hardening in later commits.
- Land a large new internal package with its own unit tests first, then wire
  the caller in the next commit.

For example, adding an `export` command that fetches API data and writes
profiles, labels, and rulesets in one commit can reach 1,000 lines. Split it
into working commits:

1. `feat: add API client for repository metadata` (HTTP client and unit tests).
2. `feat(export): export repository profiles` (minimal end-to-end `export`
   command and tests).
3. `feat(export): include labels in export output` (labels fetch, formatting,
   and tests).
4. `feat(export): include rulesets in export output` (rulesets fetch,
   formatting, and tests).

If you already wrote an oversized change, stage one slice at a time with
explicit paths or `git add -p`, and test each slice before committing. Unstage
its files first if they are staged. If the change is already in an unpushed
local commit and rewriting it is authorized, run `git reset --soft HEAD~1`
before re-staging.

## Write the Message

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
unless the repository follows a different pattern established by written
guidance, tooling such as commitlint, or consistent recent history. Match the
types, scopes, and wording of similar earlier commits.

```text
type(scope)!: description
```

The type and description are required. Choose the type from the effect of the
change:

| Type       | Use                                                             |
| ---------- | --------------------------------------------------------------- |
| `feat`     | A new feature.                                                  |
| `fix`      | A bug fix, with its regression tests.                           |
| `refactor` | A restructure that does not change behavior.                    |
| `perf`     | A change that improves performance.                             |
| `docs`     | A change to documentation only.                                 |
| `test`     | A change to tests only, such as coverage for existing behavior. |
| `build`    | A change to the build system or dependencies.                   |
| `ci`       | A change to CI configuration or its scripts.                    |
| `chore`    | Maintenance with no other type, such as a `.gitignore` update.  |
| `revert`   | A commit that undoes an earlier one. State which and why.       |

Types other than `feat` and `fix` are conventions. Check which types the
repository allows and whether a type affects releases.

### Scopes

Omit the scope by default (`chore:`, `ci:`, `feat:`, `fix:`, `docs:`). Add a
scope only when it helps the audience reading the changelog or commit log. That
audience is end users for an application or CLI, or developers for a library or
internal repository.

When the audience is end users, reserve scopes for a small, predefined list of
product features, commands, or pages (such as `lint`, `plan`, or `export`).
Never name scopes after internal files or implementation helpers (such as
`client` or `sync`). When the audience is developers, use a package or module
name when it helps them scan changes.

Always omit the scope for shared, cross-cutting, CI, chore, or general
documentation commits. Reuse the existing scope name for a part instead of
adding a synonym. Never use a commit type (such as `test` or `docs`) as a
scope.

### Descriptions and Bodies

Write a short imperative description with no final period, keeping the casing
of identifiers. Describe the resulting behavior or technical purpose, not the
files edited or your work history.

**Don't:**

```text
fix: update writer.go and add tests
```

**Do (end-user audience):**

```text
fix(export): write dates in UTC
```

**Do (developer audience):**

```text
fix(csvwriter): write dates in UTC
```

The first description lists files. The other two state the behavior that
changed. An end user knows the `export` command, while a developer working with
the codebase or library knows the `csvwriter` package.

Add a body only when it explains reasons, tradeoffs, or migration steps.
Separate the first line, body, and footers with blank lines. Never add a
`Co-Authored-By` trailer.

### Breaking Changes

Any type can introduce a breaking change. Mark it with `!` before the colon, a
`BREAKING CHANGE:` footer, or both, matching repository convention. When using
`!` alone, state the incompatibility in the description. If a squash merge
replaces the commit message, preserve the migration details in the final
message.

For example, removing a CLI flag breaks scripts that pass it. The body gives
the reason, and the footer tells end users how to migrate:

```text
feat(export)!: remove the --out flag

The --output flag replaced --out in v1.4. Since then, --out has printed a
deprecation warning.

BREAKING CHANGE: export no longer accepts --out. Use --output with the
same value.
```

## Verify and Commit

Do only what the user authorized:

- A request for a message or a split proposal does not authorize a commit.
- A request to commit does not authorize rewriting history, pushing, or
  merging.
- Follow the user's choice between amending and creating a new commit.

### Commit Steps

1. Stage explicit paths or reviewed hunks, preserving unrelated staged work. If
   you cannot tell which change a staged file belongs to, ask before unstaging
   it.
2. Read the staged diff and check its line count with
   `git diff --cached --numstat` (or against the parent commit when amending).
   Confirm that the change is correct, stays within the 500-line limit, and
   matches the commit message.
3. Run the relevant checks on the staged contents. If unstaged changes could
   affect the checks, test the staged contents in isolation without disturbing
   the unstaged work. Reuse earlier results that are still valid.
4. Run the repository's message tooling (such as commitlint) when installed.
   Fix a rejected message without bypassing hooks or weakening rules.
5. Create the commit, then verify that it contains only the staged changes and
   leaves unrelated work intact.

Report these items:

- The commit ID and its first line, or the proposed message when you did not
  commit.
- The checks you ran and any checks that were unavailable.
- Any unresolved findings.
