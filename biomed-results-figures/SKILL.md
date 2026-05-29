---
name: biomed-results-figures
description: Turn biomedical experimental results, tables, stats, figure panels, assay outputs, or rough plotting ideas into results-section text, figure plans, multi-panel storyboards, figure legends, table titles, caption sets, and plotting recommendations. Use when the user wants to narrate data, choose plot types, structure figures, write legends, compare groups, summarize omics findings, describe microscopy or animal phenotypes, or align visuals with biomedical manuscript conventions without inventing significance or overclaiming mechanism.
---

# Biomed Results Figures

## Overview

Convert raw biomedical results into figure logic and manuscript-ready result narration.
Keep the statistical and biological interpretation bounded by the actual data that the user provides.

## Workflow

1. Classify the data and the intended story.
2. Decide what each figure or table needs to prove.
3. Choose the visual form that matches the data structure.
4. Write the accompanying legend or results text.
5. Flag missing metadata and interpretation risks.

### 1. Classify the input

Recognize the input type before writing:

- Numeric comparison table
- Time-course or dose-response data
- Animal phenotype summary
- Histology or microscopy observations
- Flow cytometry or cell-state analysis
- Western blot or molecular readout
- Survival or clinical association data
- Bulk omics or single-cell summary
- Multi-panel figure already planned by the user

If the input mixes several of these, separate them into panel-sized claims.

### 2. Define the local claim

For each planned panel, legend block, or results paragraph, identify:

- What biological question it answers
- What comparison or readout supports that answer
- What interpretation is safe
- What interpretation would overreach

Do not let a panel carry multiple loosely related claims if they should be split.

### 3. Non-negotiable result-writing rules

Follow these rules strictly:

1. Never invent significance, trends, sample sizes, replicate counts, statistics, staining intensities, or effect magnitudes.
2. Separate visual observation from mechanistic interpretation.
3. Keep the strongest claim tied to the strongest evidence panel.
4. If metadata such as `n`, replicate type, normalization method, or statistical test are missing, surface the gap.
5. When recommending a plot, match the plot to the biological and statistical question rather than aesthetic preference.
6. Avoid misleading scaling, normalization, or cherry-picked panel ordering.
7. If the data are associative, do not write legends or results prose as though causality is established.

### 4. Standard deliverables

Choose whichever deliverable the user asked for:

- `Figure storyboard`: panel-by-panel plan with question, data source, plot type, and take-home message
- `Figure legend`: concise but complete legend text with model, readout, groups, and key qualifiers
- `Results paragraph`: manuscript-ready paragraph that links experiment, observation, and bounded interpretation
- `Table package`: title, row or column suggestions, and footnote text
- `Plotting guidance`: recommended visual form, axis logic, labeling, and risk notes

### 5. Final audit

Before finalizing, check:

- Does each panel or paragraph answer a clear biological question?
- Is any claim stronger than the evidence allows?
- Are the required metadata present, or clearly marked as missing?
- Does the proposed figure sequence tell a coherent story instead of a readout inventory?
- Is the language suitable for manuscript insertion?

## Reference Routing

Load [figure-playbooks.md](./references/figure-playbooks.md) when you need:

- A panel storyboard template
- Figure-legend composition rules
- Plot selection by assay type
- Table-title or footnote conventions
- Results-paragraph structure

## Output Expectations

- Put the manuscript-ready artifact first.
- If important information is missing, append a short `Missing metadata` block.
- If the main risk is interpretive overreach, append a short `Interpretation risk` block naming the specific overclaim to avoid.
