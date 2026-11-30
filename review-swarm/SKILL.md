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

Start 3 to 5 independent subagents in parallel.

- **Vary model families:** Pick the strongest available models across distinct
  families (for example, Anthropic, OpenAI, and Google). Different models catch
  different faults and reduce shared blind spots.
- **Use high thinking levels:** Enable high thinking or reasoning effort on
  each reviewer when the runtime supports it.

If fewer distinct models are available, use the strongest ones you have and
note that limit in the summary. Agreement between copies of the same model is
weak, correlated evidence.

## 2. Prepare a Self-Contained Prompt

Give every reviewer the same fixed snapshot of the target. Do not edit it while
reviews are running.

- **Include the target:** Inline the document, plan, or diff when it fits in
  context, since subagents may lack file or shell tools. When too large, pass
  file paths or a commit range only if reviewers can read them. Otherwise
  supply bounded excerpts and note what was omitted. Redact or exclude secrets
  in all cases.
- **Include the user's focus:** Pass along the user's goals, constraints, and
  focus areas in their own words when possible.
- **Do not bias the verdict:** Leave out your own conclusions and do not ask
  for a fixed number of findings.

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
- Higher-impact issues or better alternatives the work missed
- Correctness, edge cases, clarity, and alignment with goals

Be direct, specific, and concise. Cite exact locations, sections, or symbols.
Prioritize high-impact issues and skip trivial nitpicks.

Report:
1. Substantial findings: location, fault, evidence, impact, and smallest fix.
   Write "No substantial findings" if none.
2. Preferences, listed separately (suggestions that fix no fault).
3. What you could not verify.

<inlined target content, bounded excerpts, or readable paths / commit range>
```

## 3. Run in Parallel and Collect Full Responses

Run all reviewers concurrently with error isolation so one failed model does
not discard the other reviews. Wait for all reviewers before starting triage.

- **Check slow reviewers before canceling:** Confirm whether a slow reviewer is
  still making progress before stopping it. Reviewers running live checks take
  longer than static reads.
- **Handle failures:** A failed or timed-out review is not an approval. Retry
  once or substitute another model. If fewer than 2 to 3 reviews finish, mark
  the result partial.
- **Read every response in full:** Save or inspect each output separately so
  combined output does not truncate and hide findings.
- **Clean up:** Close finished reviewer sessions and remove any temporary files
  or test processes they left behind.

## 4. Triage Findings

Weigh every finding before acting:

1. **Group and count:** Merge overlapping findings and count mentions against
   completed reviews (`k/N`).
2. **Separate confidence from priority:** Multi-reviewer consensus raises
   confidence and sets verification order. Verification decides what is real.
   Impact decides what matters.
3. **Verify claims:** Reviewers lack your session context and may not have run
   code or checks. Inspect the target, check references, or run a quick test
   before acting. Verify even unanimous findings.
4. **Resolve conflicts:** When reviewers contradict each other, check the
   requirements and constraints, or defer the tradeoff to the user.
5. **Classify each finding:**
   - **Accept:** A real fault or clear, scoped improvement.
   - **Adapt:** A real problem where your broader context supports a better fix
     than the reviewer suggested.
   - **Reject:** Wrong, out of scope, conflicts with a user decision, or a
     preference that fixes no fault.
   - **Defer to user:** A structural flaw or tradeoff that needs a user
     decision before rewriting.

Examples:

- **Accept (1/4):** One reviewer flags a race condition and cites the exact
  code path. A quick test reproduces it. Fix the bug despite the single
  mention.
- **Adapt (2/4):** Two reviewers warn that copying a large dataset exceeds free
  disk space and suggest adding a staging disk. Because only two small
  subdirectories need to move, rename the dataset in place and move just those
  directories.
- **Reject (3/4):** Three reviewers flag an internal flag as unused and suggest
  deleting it. A search shows seven callers still read it in another module.
  Keep the flag and note why.
- **Defer (2/4):** Two reviewers suggest splitting a service into two to remove
  coupling, while the plan favors one deployment for simplicity. Report the
  tradeoff and ask before restructuring.

## 5. Apply Selective Changes or Report Findings

For review-only or standalone review requests, report verified findings and
proposed changes without editing.

Edit when the user asked to apply improvements or when revising your own
authorized in-progress work:

- Apply accepted and adapted fixes that do not depend on unresolved structural
  decisions.
- Preserve existing user decisions and unrelated content.
- Run relevant checks after editing (tests, linters, type checks, or a full
  reread) to confirm the edits introduce no new faults.

## 6. Report the Outcome

Keep the summary proportional to the work:

- **Reviewers:** Models used, completed count, and any failures, substitutions,
  or partial coverage.
- **Findings or Applied changes:** Verified findings and proposed fixes (for
  review-only runs), or changes applied (for edit runs), with consensus counts
  (`k/N`) and any adapted fixes. When you applied edits, note that no reviewer
  has seen them.
- **Rejected:** Substantial findings you skipped, with brief reasons.
- **Open decisions and verification:** Items deferred to the user, checks run,
  and anything nobody verified.
