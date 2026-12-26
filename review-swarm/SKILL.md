---
name: review-swarm
description: Use when the user asks for a review swarm, a one-time parallel
  review by multiple subagents or models, or second opinions across models on a
  document, plan, or code change. Guides a single-pass review by 3-5
  high-capability subagents, consensus-weighted triage, and selective revision.
---

# Review Swarm

A review swarm gets independent feedback from 3 to 5 reviewers in one parallel
pass. You weigh every finding, verify claims against the work, and own the
final result.

## 1. Choose the Reviewers

Choose 3 to 5 independent subagents as reviewers. Pick the strongest available
models across distinct families (such as Anthropic, OpenAI, and Google) to
reduce shared blind spots. Enable high thinking or reasoning effort on each
reviewer when the runtime supports it.

If fewer distinct models are available, use the strongest ones you have and
note that limit in the summary. Agreement between copies of the same model is
weak, correlated evidence.

## 2. Prepare a Self-Contained Prompt

Give every reviewer the same fixed snapshot of the target, and leave the target
unchanged while reviews are running. Inline the document, plan, or diff when it
fits in context, since reviewers may lack file or shell tools. When the target
is too large, pass file paths or a commit range only if reviewers can read
them. Otherwise, supply bounded excerpts and note what you omitted. Redact or
exclude secrets in all cases.

Include the user's goals, constraints, and focus areas in their own words when
possible. Leave out your own conclusions, and do not ask for a fixed number of
findings.

Use this prompt structure for each reviewer:

```text
Review <target> critically. Do not modify project files or persistent system
state. Do not start subagents. When tools are available, you may run read-only
checks or isolated temporary experiments to test claims.

Context and goals:
<user goals, constraints, and settled decisions>

Focus areas:
- <user-requested focus areas, if any>
- Whether each proposed change is sound (confirm or refute with evidence)
- Unnecessary complexity, out-of-scope additions to remove, or simpler
  alternatives
- Clarity and readability for human readers
- Correctness, edge cases, security, and alignment with goals

Be direct, specific, and concise. Cite exact locations, sections, or symbols.
Focus on significant bugs, security vulnerabilities, unnecessary complexity,
and clear faults. Skip trivial nitpicks and speculative feature additions.

Report:
1. Substantial findings: location, fault, evidence, impact, and smallest fix.
   Write "No substantial findings" if none.
2. Preferences, listed separately (suggestions that fix no fault).
3. What you could not verify.

<inlined target content, bounded excerpts, or readable paths / commit range>
```

## 3. Run in Parallel and Collect Full Responses

Run all reviewers in parallel with error isolation so one failed model does not
discard the other reviews. Wait for all reviewers before starting triage.
Confirm whether a slow reviewer is still making progress before canceling it,
since reviewers running live checks take longer than static reads.

A failed or timed-out review is not an approval. Retry once or substitute
another model, and mark the result partial if fewer than 3 reviews finish.

Read each completed response in full and separately, because combined output
can truncate and hide findings. After reading all responses, close reviewer
sessions and remove any temporary files or test processes they left behind.

## 4. Triage Findings

Keep triage within the current scope. Do not add features or extra hardening
that reviewers suggest. Defer valid follow-ups to a later commit or report them
to the user.

Weigh every finding before acting:

1. Merge overlapping findings and count mentions against completed reviews
   (`k/N`).
2. Separate confidence from priority. Agreement across reviewers raises
   confidence and sets verification order. Verification decides what is real,
   and impact decides what matters.
3. Verify every claim, even unanimous ones. Reviewers lack your session context
   and may not have run code or checks. Inspect the target, check references,
   or run a quick test before acting.
4. When reviewers contradict each other, check the requirements and
   constraints, or defer the tradeoff to the user.
5. Classify each finding:
   - Accept: a significant bug, security vulnerability, unnecessary complexity,
     an out-of-scope addition to remove, or another clear fault within the
     current scope.
   - Adapt: a clear fault where your broader context supports a better fix than
     the reviewer suggested.
   - Reject: a false claim, an unneeded out-of-scope request, a conflict with a
     user decision, or a preference that fixes no fault.
   - Defer: a structural flaw or tradeoff needing a user decision before
     rewriting, or a valid follow-up feature or hardening change for a later
     commit.

Examples:

- Accept (1/4): One reviewer flags a race condition and cites the exact code
  path. A quick test reproduces it, so fix the bug despite the single mention.
- Adapt (2/4): Two reviewers warn that copying a large dataset exceeds free
  disk space and suggest adding a staging disk. Because only two small
  subdirectories need to move, rename the dataset in place and move just those
  directories.
- Reject (3/4): Three reviewers report an internal flag as unused and suggest
  deleting it. A search shows seven callers still read it in another module, so
  keep the flag and note why.
- Defer (2/4): Two reviewers suggest splitting a service in two to reduce
  coupling, while the plan favors one deployment for simplicity. Report the
  tradeoff and ask before restructuring.
- Defer (3/4): Three reviewers suggest adding rate limiting to a new endpoint.
  The hardening is valid, but the current change only adds the endpoint, so
  defer it to a later commit.

## 5. Apply Selective Changes or Report Findings

For review-only requests, or standalone reviews where the user did not ask for
edits, report verified findings and proposed changes without editing.

Edit when the user asked to apply improvements or when revising your own
authorized in-progress work:

- Apply accepted and adapted fixes. Defer any fix that exceeds a commit-size
  limit or depends on an unresolved structural decision, and report it.
- Preserve existing user decisions and unrelated content.
- Run relevant checks after editing (tests, linters, type checks, or a full
  reread) to confirm the edits introduce no new faults.

## 6. Report the Outcome

Keep the summary proportional to the work and include:

- Models used, how many reviews finished, and any failures, substitutions, or
  partial coverage.
- Verified findings and proposed fixes (for review-only runs) or applied changes
  (for edit runs), with consensus counts (`k/N`) and any adapted fixes. When
  you edit the work, note that no reviewer has seen those changes.
- Substantial findings you rejected, with brief reasons.
- Items deferred to a later commit or to the user.
- Checks run and anything nobody verified.
