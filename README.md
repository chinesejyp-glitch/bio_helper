# LobeHub Biomed Skills

Biomedical research writing and review skills packaged in a LobeHub-compatible skill format.

## Included Skills

- `biomed-manuscript-writer`
- `biomed-results-figures`
- `biomed-reviewer`

## Local Install

LobeHub skill packages use `SKILL.md` as the core format.

Install one skill manually by copying its folder into a local skills directory such as:

- `~/.claude/skills/<skill-name>/`

For example:

- `~/.claude/skills/biomed-manuscript-writer/`
- `~/.claude/skills/biomed-results-figures/`
- `~/.claude/skills/biomed-reviewer/`

Each skill folder already contains:

- `SKILL.md`
- optional `references/`
- optional `agents/openai.yaml`

## Suggested Usage

Examples:

```text
Use $biomed-manuscript-writer to draft an English Results section from these notes.
```

```text
Use $biomed-results-figures to turn these flow cytometry results into a figure plan and legend.
```

```text
Use $biomed-reviewer to review this biomedical manuscript draft and rank the main publication risks.
```

## Packaging

Prebuilt zip packages are stored in `dist/`.

## Notes

- This repository is optimized for biomedical and translational research writing rather than CS or AI conference papers.
- The skills are designed to avoid unsupported claims, invented statistics, and mechanistic overreach.
