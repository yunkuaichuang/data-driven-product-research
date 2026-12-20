---
name: data-driven-product-research
description: Data-Driven Product Research
---

# Data-Driven Product Research

Design a product whose features must be derived from large-scale data evaluation and comparison, not from intuition or anecdotes. Turn a subjective experience into measurable indicators, screen them with a paired experiment, and ship only what survives falsification.

## When to use

- The user wants to build a product whose core value is quality judgement, scoring, detection, or grading, such as de-AI-flavour editing, report quality, translation quality, review standards, or ranking.
- The user proposes a feature list, a banned-word list, or a prompt based on personal feel, and asks whether it holds up.
- The user has a subjective complaint, such as text reads like AI, reports feel unreliable, or recommendations feel off, and wants it turned into a product.
- Do not use this skill when there is no real reference baseline, when no indicator can be located to a specific place, or when the sample is only a handful of cases. Say so and suggest interviews, blind review, or A/B testing instead.

## Input

- The subjective experience to explain, in the user's words, with two or three real examples.
- The real reference baseline, such as human-written articles, expert reports, or historical real data, grouped by source so group stability can be checked.
- The system under test, such as a model, a pipeline, or a draft generator, and the conditions it runs under.

## Output

- A research plan with the three opening questions, the two-round experiment design, the admission criteria, and the kill list.
- A findings table with ratio or Cliff's delta, human reference, group stability, and the round that decided each item.
- A product shape: detect, report, confirm, minimal change, re-test, compare, with grading by edit risk.
- A checklist of what is still untested, what is uncalibrated, and what expires as models change.

## Workflow

### 1. Frame the research questions

- Write the three questions before collecting data: how to measure what scripts cannot count, what counts as a real standard, and how to stop the executor from over-correcting.
- Add the two product principles: every indicator must map to one locatable problem, and every before and after change must be quantifiable.
- If the experience cannot be split into locatable indicators, stop and say so; do not force it into this method.

### 2. Run round one, a broad comparison

- Use the same topics for both sides and align topic and genre; control generation conditions by giving only the topic, with no style instruction and no internet access.
- Use several models or sources, never one; a single model's habit will be misread as a general trait.
- Group the human side and report each group separately to check whether a difference is stable inside the human side.
- Treat round one as a candidate list only; discard small-sample ratios from the first few dozen cases after re-testing on the full corpus.

### 3. Run round two, a paired re-test

- Pair every case on topic, facts, and length: extract the facts from the human sample into a fact card and feed the same card to the system under test.
- Split results by model or source and never pool them; opposing directions cancel into a false negative when pooled.
- Test countable indicators with a paired test and Cliff's delta, using |δ| ≥ 0.33 as the significance line; report delta as the probability the tested side is higher minus the probability it is lower.
- Let round two kill: any round-one rule that reverses or goes to zero in round two goes on the never-do list with its evidence, not silently deleted.

### 4. Measure in three layers

- Assign countable surface features to scripts, such as punctuation, length, and structure, with regular expressions kept at the top of the script so they can be edited.
- Assign features that need meaning to a semantic layer: extract candidates first, then judge each candidate alone against a closed label set, with a fallback label for uncertain cases, a confidence, and one sentence of reason; save every judgement to JSON.
- Assign features machines cannot agree on to human review only, such as metaphor aptness; list them without a grade and let a person decide.
- Let one layer's significance settle an item; do not require all three layers to pass.

### 5. Apply the admission criteria

- Admit an indicator only when it passes all four gates: ratio at least 2.0, or 1.25 to 2.0 with a stable human side and enough volume; human-side group spread within five times; a trigger that locates the exact sentence or word to change; and a fix that does not violate a conservation rule, such as inventing facts or adding words that cannot be verified.
- Re-check every one-sided finding with a symmetric measure: count both directions of change, not only the direction that supports the claim.
- Before changing any rule, sample 20 hits and read them; choose the denominator by feature type, such as per thousand characters for words and punctuation, per hundred paragraphs for structure, or share of its own class for items that depend on a structure.

### 6. Ship it as detect, report, confirm, change, re-test

- Ship detection first, with results saved as JSON for the later comparison.
- Deliver a pre-edit report with the indicators, the research reference, located examples, the proposed fix, and the exclusions, then stop and wait for the user's reply.
- After confirmation, change only what was accepted, with minimal edits, conserved facts, and unchanged structure; record each change with its rule number.
- Re-test and deliver a before and after comparison; report structural indicators as numbers only and do not force them toward a target value.
- Grade by edit risk, not by feature strength: mechanical change, suggested change, report only, human review, never do, and per-model fingerprint.

## Rules

- Never turn a round-one finding into a product rule without a paired round two.
- Never pool models or sources with opposing directions.
- Never claim a single article is significant from corpus-level statistics, and never use these indicators to accuse an author of using AI.
- Write down the reference value, its round, and its measurement unit for every number; list uncalibrated items as uncalibrated instead of inventing a value.
- Say plainly when the corpus cannot be shared and the numbers cannot be verified directly; what can be reused is the method, the thresholds, and the operator definitions in the scripts.
- Note the expiry date: frequencies are observations at one point in time, and models converge toward human style over time.
