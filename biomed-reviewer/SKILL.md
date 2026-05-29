---
name: biomed-reviewer
description: Review biomedical manuscript drafts, abstracts, figure legends, responses to reviewers, or planned submissions from the perspective of a rigorous journal reviewer or editor. Use when the user wants novelty assessment, evidence-chain critique, figure-manuscript consistency checks, likely reviewer attacks, a prioritized revision plan, response-to-reviewers drafting, rebuttal strategy, or help separating fixable presentation problems from structural scientific weaknesses.
---

# Biomed Reviewer

## Overview

Evaluate a biomedical manuscript like a demanding but useful reviewer.
Prioritize the issues that most threaten the paper's main claim, publication chances, or rebuttal posture.

## Workflow

1. Identify the paper type and target venue.
2. Extract the central claim and evidence chain.
3. Stress-test the paper by priority dimensions.
4. Separate fatal issues from fixable ones.
5. If requested, convert the review into a rebuttal or revision plan.

### 1. Scope the review correctly

Determine whether the input is:

- A full manuscript
- A single section such as the abstract or discussion
- Figure legends or selected figures
- A reviewer response draft
- A project plan before submission

Scale the confidence and specificity of the review to the material actually provided.

### 2. Review by threat level

Always identify the paper's main claim first, then ask what most threatens it.

Review dimensions to consider:

- Importance and novelty of the question
- Completeness of the evidence chain
- Causality versus correlation
- Adequacy of controls and comparators
- Fit between model system and claim scope
- Statistical and methodological credibility
- Figure-text consistency
- Discussion overreach
- Translational plausibility
- Writing clarity only after scientific risks are ranked

### 3. Non-negotiable review rules

Follow these rules strictly:

1. Lead with findings, not compliments.
2. Rank issues by severity and by how directly they threaten the main claim.
3. Separate scientific weakness from presentation weakness.
4. Distinguish fixable gaps from structural flaws that a rebuttal cannot solve.
5. Do not accuse the manuscript of missing experiments unless you can name the missing control, comparator, or validation step.
6. If the input is fragmentary, say which review judgments are underpowered.
7. Avoid generic criticism such as `the experiments are insufficient`; specify what type of evidence is missing and why it matters.

### 4. Default review structure

Unless the user requests another format, organize the output as:

- `Summary`
- `Strengths`
- `Major concerns`
- `Minor concerns`
- `Fixability`
- `Recommended next actions`

For author-side help, optionally add:

- `Rebuttal angle`
- `What to concede`
- `What to defend`
- `What new data would change the paper's odds most`

## Reference Routing

Load [review-rubric.md](./references/review-rubric.md) when you need:

- A review rubric by paper type
- A fixability matrix
- A rebuttal template
- A pre-submission risk checklist

## Output Expectations

- Put the most decision-relevant concerns first.
- Use concise, high-signal language.
- When the user wants rebuttal help, convert reviewer complaints into a response strategy rather than repeating the criticism verbatim.
- If the request is about dissecting a published paper's science rather than reviewing a draft for submission, a literature-analysis skill may be the better fit.
