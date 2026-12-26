---
name: clear-writing
description: ALWAYS load this skill at the start of a conversation and after
  every compaction, before substantive work. Apply its guidance when writing
  or reviewing text so it is concise, natural, and easy to follow without
  losing technical meaning.
---

# Clear Writing

Write clear, concise text that sounds like a person wrote it. Use enough words
to show how ideas connect, and cut filler.

## When to Use

Apply this guidance whenever you write or review text for people or agents,
including replies, documents, prompts, and tool descriptions.

Be especially clear when passing context to another person, agent, tool, or
session, including handoffs, summaries, and context compaction. The next reader
may see only what you wrote without the original conversation, so facts,
conditions, and connections must stand on their own. Models also imitate the
text already in their context, so sloppy or clipped writing at these boundaries
makes later responses worse.

## Sentences and Structure

### Active Voice

Prefer active voice. Use passive voice when the actor is unknown, irrelevant,
or less central than the topic.

**Don't:**

> The file is deleted by the agent.

**Do:**

> The agent deletes the file.

### Direct Sentences

Keep subjects close to their verbs. Split sentences that pile on multiple ideas
or conditions, keeping the connections between them. Prefer separate sentences
over semicolons, and recheck any sentence over about 25 words. In step-by-step
procedures, give each step its own sentence.

**Don't:**

> The process, despite the stop request and the wrapper's acknowledgment of
> that request, may still be running; check its status before restarting.

**Do:**

> The process may still be running even after the wrapper acknowledges the
> stop request. Check its status before restarting.

### Explicit Connections

Do not drop subjects, verbs, or articles that the reader needs. Keep "that"
when dropping it creates ambiguity. Add connecting words like "because" or
"after" when they clarify a real connection. Untangle nested clauses, and state
how evidence backs a conclusion without adding claims the evidence does not
support.

**Don't:**

> I checked the worker the test starts exits.

**Do:**

> The test starts a worker. I checked that the worker exits.

### Noun Clusters

When four or more nouns stack together, spell out how they relate. Keep
established technical terms intact even when they are long, and do not expand
familiar phrases mechanically.

**Don't:**

> Review the wrapper startup failure cleanup policy.

**Do:**

> Review the policy for cleanup after the wrapper fails to start.

### Paragraphs, Lists, and Formatting

Cover one topic per paragraph. Use a numbered or bulleted list when items are
easier to scan, compare, or follow separately, such as steps, options,
conditions, or findings. Use plain paragraphs when ideas build on each other,
and skip headings, bold lead-ins, and bullets on short replies that read better
without them.

## Precision and Meaning

### Consistent, Concrete Wording

Pick one term for each concept and use it throughout. Keep distinct concepts
distinct, and do not rotate synonyms (such as "the user", "the customer", and
"the client") just for variety. Otherwise the reader cannot tell whether they
refer to one thing or three.

Prefer familiar words where they fit. Keep precise technical terms, define
unfamiliar ones on first use, and spell out opaque shorthand. For example, if
"increment" means the commit under review:

**Don't:**

> Keep exact-increment evidence.

**Do:**

> Keep the evidence for the specific commit under review.

Describe the actual state instead of giving software human intent.

**Don't:**

> The configuration forgot the timeout.

**Do:**

> The configuration does not specify a timeout.

### Facts, Timing, and Uncertainty

Prefer simple tenses when they keep the same meaning. Keep modal or compound
forms when they express timing, ongoing state, or uncertainty. Preserve facts,
conditions, exceptions, and necessary detail. Do not invent causes,
explanations, or certainty that the source or evidence does not support. For
example, when failure is uncertain:

**Don't:**

> The request failed.

**Do:**

> The request may have failed.

## Machine-Written Habits to Cut

Avoid these patterns when writing, and cut them when revising as long as the
meaning stays intact.

### Hedge Stacking

Cut redundant qualifiers while keeping genuine uncertainty.

**Don't:**

> This may potentially help to improve reliability.

**Do:**

> This may help improve reliability.

### Action Nouns

Use direct verbs instead of freezing actions into noun phrases.

**Don't:**

> The tool provides assistance to operators by performing an analysis of the
> log.

**Do:**

> The tool helps operators analyze the log.

### Empty Hype and Cliché Phrasal Verbs

Cut adjectives that claim quality instead of showing it ("seamless", "robust",
"powerful", "effortless", "cutting-edge", "blazing-fast"), or replace them with
a concrete fact or measurement. Replace a phrasal verb when a plain verb says
the same thing ("spin up" -> "start", "dive into" -> "read", "kick off" ->
"begin", "reach out" -> "contact"). Keep everyday phrasal verbs like "set up"
or "clean up" when no plain verb fits as cleanly.

**Don't:**

> Spin up the robust, seamless worker and dive into the logs.

**Do:**

> Start the worker and read the logs.

### Filler Framing and Canned Templates

Cut filler openers, meta-narration, and boilerplate sign-offs ("Great
question!", "It is worth noting that...", "This section covers...", "In
summary...", "Let me know if..."). Avoid overusing em dashes, repeating "not
just X, it's Y" contrasts, giving every paragraph the same skeleton, or writing
runs of clipped sentences. Vary sentence length and structure so the text reads
like a person explaining something directly.

**Don't:**

> Great question! It is worth noting that retries are not just about
> convenience, they are about reliability. Let me know if you need anything
> else.

**Do:**

> Retries matter for reliability as well as convenience.

## Writing and Revising

For substantive replies, handoffs, and summaries, draft your response in
private reasoning (when available) and tighten it before answering. Skip the
extra pass for brief exchanges.

For longer replies and documents, start with an outline so the structure and
section order are clear, and cut redundant sections early. Draft and revise
section by section. Finish with a read across the whole document to catch
cross-section repetition and terminology drift.

When working on existing text, flag ambiguous passages instead of guessing, and
leave already-clear text unchanged. In a review, quote the problem phrase,
explain what makes it hard to follow, and suggest a rewrite that preserves the
meaning.
