---
name: biomed-manuscript-writer
description: Draft, rewrite, translate, compress, expand, and structurally revise biomedical manuscript sections from notes, figure summaries, rough Chinese or English text, results bullets, or existing drafts. Use for life science, translational, preclinical, or clinical papers when the user wants help with abstracts, introductions, results, discussions, titles, cover-letter style summaries, language polishing, section restructuring, claim tightening, or adapting text for LaTeX, Word, Markdown, or plain-text submission surfaces.
---

# Biomed Manuscript Writer

## Overview

Draft or revise biomedical manuscript prose while staying faithful to the available evidence.
Adapt the output to the target section, audience, and output surface without inventing unsupported data or mechanistic certainty.

## Workflow

1. Establish the manuscript frame.
2. Identify the writing job.
3. Draft with section-specific logic.
4. Adapt to the requested output surface.
5. Run a claim-and-evidence audit before finalizing.

### 1. Establish the manuscript frame

Extract or infer:

- Disease or biological process
- Study type: basic, translational, preclinical, clinical, multi-omics, or review
- Core model system: cell line, primary cells, organoid, animal, patient cohort, public dataset
- Intervention or perturbation
- Main readout
- Central claim
- Target venue or audience when known

If critical details are missing, either ask for them or use explicit placeholders such as `[INSERT N]`, `[CHECK P VALUE]`, or `[CITATION NEEDED]`.

### 2. Identify the writing job

Classify the request into one of these modes:

- Draft from notes, bullets, figures, or raw results
- Rewrite an existing paragraph or section
- Translate and polish between Chinese and English
- Compress without losing technical content
- Expand by making implicit logic explicit
- Re-structure a section for better logic
- Adapt the same content to LaTeX, Word, Markdown, or plain text
- Produce a high-level title, abstract, or significance summary

### 3. Non-negotiable writing rules

Follow these rules strictly:

1. Never invent sample sizes, effect sizes, p values, confidence intervals, patient characteristics, assay settings, or time points.
2. Distinguish direct observation from inference and from forward-looking hypothesis.
3. Avoid claiming mechanistic closure unless perturbation, rescue, temporal ordering, or equivalent causal support is present.
4. Use model-appropriate language. Do not generalize a cell-line result into a patient-level claim without bridge evidence.
5. Prefer explicit entities such as genes, proteins, pathways, cell states, tissues, and disease names over vague phrases.
6. Keep one paragraph centered on one claim thread.
7. If the input is weak or fragmentary, say what is uncertain rather than smoothing over the gap.
8. If venue rules, journal instructions, or manuscript formatting requirements are time-sensitive, verify them from official sources before citing them as constraints.

### 4. Adapt to the output surface

- For Word or plain-text output, return clean prose without Markdown markers.
- For LaTeX output, preserve user-provided commands and equations. Escape special characters outside math when needed.
- For Markdown output, use headings or bullets only if the user wants a structured artifact rather than manuscript-ready prose.
- For title or abstract requests, optimize for density and factual precision rather than theatrical phrasing.

### 5. Run the final audit

Before finalizing, check:

- Does every strong claim have visible support in the provided material?
- Did the wording accidentally overstate causality or translational scope?
- Are there any hidden placeholders or unsupported numbers left in the draft?
- Does the prose match the requested section function?
- Is the text compatible with the target surface?

## Section Routing

Load [section-playbooks.md](./references/section-playbooks.md) when the request is section-specific or when you need a tighter playbook for:

- Title generation
- Abstract drafting
- Introduction framing
- Results-section narration
- Discussion writing
- Translation or rewrite rules
- Claim ladder and tense control

## Output Expectations

Choose the lightest format that fits the request.

- If the user asks for manuscript-ready prose, return the prose first.
- If missing information materially limits fidelity, append a short missing-info list.
- If the user is revising a risky claim, optionally add a compact `Claim audit` block listing the claim, its support, and the main uncertainty.
- If the request is mainly about interpreting a published paper rather than drafting a manuscript, prefer a literature-analysis skill when one is available.
