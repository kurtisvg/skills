---
name: create-skill
description: Use when creating, updating, or reviewing an agent skill. Guides
  the skill's scope, description, structure, and verification.
---

# Create Skill

Every skill lives in its own directory with a required `SKILL.md` and optional
supporting resources:

```text
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter (name and description, read before activation)
│   └── Markdown instructions (read after activation)
├── scripts/ (optional)    executable code
├── references/ (optional) details loaded when relevant
└── assets/ (optional)     files used in the output
```

## Name and Description

The harness generally exposes only `name` and `description` to the agent
upfront, revealing the body only after activation. Because activation depends
on those two fields alone, they must clearly state when to activate the skill.

For `name`, use lowercase words separated by hyphens. Match the directory name,
and name the task or subject (such as `generate-release-notes`).

For `description`, start with the requests that should activate the skill,
using the words a user would use. Then state what the skill guides so the agent
can choose between skills with similar triggers.

**Before:**

```yaml
---
name: generate-release-notes
description: Helps with releases.
---
```

**After:**

```yaml
---
name: generate-release-notes
description: Use when drafting release notes or summarizing changes for a
  release. Guides grouping commits into user-facing highlights and upgrade
  notes.
---
```

The revised description gives the agent both a clear trigger and a specific
role.

## Structure and References

Skills load progressively: the harness exposes `name` and `description` upfront
and reveals the `SKILL.md` body after activation. The agent loads supporting
resources only when it explicitly chooses to read them.

Start with all instructions in `SKILL.md`, and keep `SKILL.md` under 500 lines
and 5,000 tokens. That default works whenever most uses need most of the
guidance. A skill can still include `scripts/` or `assets/` even when all
instructions stay in `SKILL.md`.

Keep information every use needs in `SKILL.md`. Move details into `references/`
only when they are optional or specific to inputs, domains, or variants that
most requests do not need. Link each reference at the step where it becomes
relevant:

```markdown
# Extract PDF Text

1. Inspect the document.
   - For scanned pages, read [OCR](references/ocr.md).
   - For pages with multiple columns, read
     [Reading order](references/reading-order.md).
2. Extract the text in page order. Preserve headings and paragraph breaks.
3. Compare the extracted text with the source for missing sections or mixed
   columns.
```

The same structure works for variants such as cloud providers (`aws.md`,
`gcp.md`, `azure.md`) or business domains (`sales.md`, `finance.md`). Tell the
agent how to choose, such as following the provider named by the user or
project configuration. A single request can also require more than one
reference, such as reading both sales and finance guides for a comparison.

Link every reference directly from `SKILL.md` with a clear condition for
reading it. Avoid chains that require opening one reference to discover
another. Include a table of contents at the top of any reference longer than
100 lines.

**Before:**

```markdown
See references/ for details.
```

**After:**

```markdown
If the API returns an error response, read [API errors](references/api-errors.md).
```

Include `assets/` or `scripts/` only when needed.

Use `assets/` for files that go directly into the output. For example, if a
report requires a supplied template, put that template in `assets/` and keep
the report's required sections in `SKILL.md`.

Use `scripts/` when an operation must produce the same result every time, or
when the agent would otherwise rewrite the same code on each run. State in
`SKILL.md` when to run each script and what it produces.

## Core Principles

### Keep Skills Focused

Focus each skill on one task or a cohesive workflow with a clear outcome, and
state what successful use should produce. Keep related steps together when they
build toward that outcome, such as inspecting, filling, and checking a form.
Split tasks that users request independently when they need different
instructions.

**Before:** One skill combines form filling and text extraction.

```yaml
---
name: pdf-tools
description: Use when filling PDF forms or extracting text from PDF research
  papers. Guides form completion and text extraction.
---
```

**After:** Each task has its own skill.

```yaml
---
name: fill-pdf-forms
description: Use when a user asks to fill a PDF form. Guides completing the
  form using the information they provide.
---
```

```yaml
---
name: extract-paper-text
description: Use when extracting text from PDF research papers. Guides
  producing readable text in the paper's reading order.
---
```

Form filling depends on field names and supplied values, while paper extraction
depends on reading order. These tasks need different instructions.

### Be Concise

Skills share context with the user's request, conversation history, and other
instructions. Assume the agent already understands common concepts, and include
what it needs to make a decision or avoid a plausible mistake.

Cut repeated guidance, generic background, and filler. Keep the facts,
conditions, and explanations that make the instructions usable, and prefer a
concrete example when it clarifies a choice better than extra prose.

**Before:**

```markdown
CSV files store tabular data. You should always make sure that dates in
these exports are interpreted as DD/MM/YYYY.
```

**After:**

```markdown
Interpret dates in these exports as DD/MM/YYYY.
```

### Use Concrete Examples

Base examples on real requests, inputs, and results. Generalize them so they
stand on their own without needing the original inputs, and preserve the
conditions that make each example valid.

Place each example next to the rule it clarifies. Show the context, the
intended action or output, and why it fits. Prefer examples that resolve
ambiguity or demonstrate a decision.

For example, a support-triage skill can show how to handle missing account
details:

> When a bug report omits the account ID:
>
> Ask for the account ID before querying logs. Guessing from the user's name
> risks pulling records from the wrong account.

### Match Control to the Task

Give the agent room for judgment when several approaches can produce the right
result. Specify exact steps when order or consistency matters, and explain
what each constraint protects.

When several approaches work, state the goal and what a useful result must
include:

> Explain the API change to its callers. Include compatibility effects and any
> migration steps they need.

The agent can choose the structure and level of detail.

When sequence prevents failure, specify the order:

> 1. Convert the document to a temporary file.
> 2. Verify that it opens and contains the expected pages.
> 3. Replace the requested output only after those checks pass.

This preserves the existing output if conversion fails.

When one approach is the norm and another applies in specific cases, give a
default with a clear condition for switching:

> Extract embedded PDF text when available. Use optical character recognition
> (OCR) for pages that contain only images.

The condition tells the agent when to change approaches.

## Skill Creation Process

### 1. Understand the Goal

Identify the use cases the skill should support and what successful use should
produce. Draw on requirements, examples, conversations, execution traces, and
earlier corrections that improved results. When reviewing or updating an
existing skill, read its instructions and relevant supporting resources before
deciding what to change.

Ask only about gaps that affect scope or expected results. Do not ask the user
to repeat information that is already available.

### 2. Draft and Edit

Choose the structure using `Structure and References`, adding supporting
resources only when needed. For a new skill, create its directory and
`SKILL.md`, then draft the instructions and examples around the workflow. For
an existing skill, preserve behavior outside the intended change.

A verbose first pass is fine. Then edit heavily, sentence by sentence. Cut
repetition and details that do not help the agent act, and keep clarity, useful
examples, and conditions that affect the result. Reread each section to check
that ideas connect and steps follow a clear order.

### 3. Check the Result

Check the skill against its goal:

- Check that YAML frontmatter is valid and includes `name` and `description`.
  When the client lists installed skills, check that it shows the intended
  description.
- Write requests that should activate the skill and similar requests that
  should not. Check that `description` matches only the first group.
- Check that `SKILL.md` stays under 500 lines and 5,000 tokens.
- Check that linked resources exist and their loading conditions are clear.
- Check that examples demonstrate the intended behavior without needing
  outside context.
- Run any new or changed scripts and inspect their outputs for the cases they
  must handle.

When reporting these checks, distinguish results you observed from judgments
made by reading, and state what remains untested.

### 4. Refine from Observed Execution

When execution traces or conversations that used the skill are available, use
them to improve it. Inspect actions and tool results as well as final outputs,
because a plausible answer can hide skipped steps or wrong results.

If the agent wastes time on unproductive steps, check for common causes:

- Vague instructions that cause the agent to try several approaches before
  finding one that works.
- Instructions that do not apply to the request, causing the agent to follow
  irrelevant steps.
- Options without a clear default, causing the agent to explore alternatives
  with no clear starting point.

Use what the trace shows to identify missing, unclear, or unnecessary guidance,
then make the smallest change that fixes the problem. For example, suppose a
CSV cleanup turns customer ID `00123` into `123`, and the trace shows the agent
converting IDs to numbers:

**Before:**

> Preserve customer IDs when cleaning the CSV.

**After:**

> Preserve customer IDs when cleaning the CSV. Treat IDs as text so leading
> zeros remain intact.

Rerun the task with the revised skill, and check related cases to confirm the
fix generalizes without breaking working behavior.
