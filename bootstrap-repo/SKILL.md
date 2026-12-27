---
name: bootstrap-repo
description: Use when initializing a new repository, setting up a project
  skeleton, or adding initial CI tests and linting before feature work begins.
  Guides foundational setup commits, minimal skeleton code, clear commit-scoped
  docs and `.gitignore`, and local test and lint checks.
---

# Bootstrap Repository

When bootstrapping a new repository, start with small foundational commits
before writing feature code. Put the initial structure, tooling, and automated
checks in place before building real functionality.

Before starting, confirm key choices such as the license (and copyright
holder), language toolchain, and CI platform if the user has not stated them.

## Foundational Commits

A typical new repository starts with three small commits. Adapt the sequence to
fit the project by combining small steps or skipping steps that do not apply.
Follow `how-to-commit` for each commit's checks, message, and authorization,
and do not commit without user authorization. For Go repositories, read
[references/go.md](references/go.md) for local commands, CI settings, and
coverage checks.

### Initialize the Repository

Typical message: `chore: initialize repository`

Start with only the bare repository files:

- `LICENSE` matching the chosen license.
- `README.md` with a brief one- or two-sentence overview of the project.
- `.gitignore`, left empty until build or tool artifacts exist (or added in the
  skeleton commit).
- `DEVELOPMENT.md` kept to a sentence or two (or added in the skeleton commit
  once real local commands exist).

### Add a Minimal Skeleton

Typical message: `chore: add project skeleton`

Land the smallest runnable setup with smoke tests:

- A package manifest (and lockfile if generated). Record the toolchain version
  where the ecosystem expects it (the manifest or a version file). Prefer the
  current stable release unless the project must support older versions.
- A minimal entry point (such as a CLI with `--help` and a static `--version`,
  or a single library package) with smoke tests.
- Commented `.gitignore` groups for artifacts this skeleton produces.
- Applicable `DEVELOPMENT.md` sections (such as `Setup`, `Test`, `Run`,
  `Build`, and `Layout`), linked from `README.md`.

Run the smoke tests locally before committing. Keep skeleton code minimal, and
skip speculative plumbing (such as reading build metadata, injecting linker
flags, or auto-detecting the environment) until a real need exists.

### Set Up Continuous Integration

Typical message: `ci: add basic tests and lint`

Run the tests and linter in CI before feature work begins:

- A CI workflow on a current stable runner image. Have it read the toolchain
  version from the manifest or version file when supported so local runs match
  CI.
- A test step running the test suite. Write any coverage files to a temporary
  directory outside the repository. Add or raise a coverage floor only once it
  fits the codebase.
- A linter step that pins the linter version (adding a configuration file when
  defaults do not fit). Add `Lint` and any updated `Test` command to
  `DEVELOPMENT.md`.

Run the test and lint commands locally before committing to confirm the
commands and linter configuration pass. The CI workflow itself stays unverified
until the CI platform runs it, so note that when reporting.

## Repository Files

Write `README.md` and `DEVELOPMENT.md` so they are concise, clear, and easy for
a person to understand at a glance. Keep both files and `.gitignore` scoped to
what exists in the current commit. Keep `README.md` to at most a sentence or
two until real functionality exists, and keep `DEVELOPMENT.md` just as brief
until real local commands exist. Do not document unimplemented features or add
ignore rules for tools you have not added yet.

Group `.gitignore` entries under short comments describing each group, such as
`# Compiled binaries`.

Use the `DEVELOPMENT.md` sections that fit the project, and rename them as
needed:

- `Setup`: required toolchain (pointing to the file that pins it) and a link to
  its official install page.
- `Run`: how to run the project locally.
- `Build`: how to build a local artifact.
- `Lint`: local lint commands (and dependency checks if configured).
- `Test`: local test command, writing any coverage files to a temporary path
  outside the repository.
- `Layout`: a short directory tree showing packages or top-level modules, not
  every source file.
