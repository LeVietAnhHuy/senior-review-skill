# senior-paper-review

A Claude Code skill that reviews an academic LaTeX manuscript against our senior
reviewer's accumulated standards, distilled from every review round on the O-FH/TNSE
manuscripts (2026).

## The five standards

| # | Standard | One-liner |
|---|----------|-----------|
| S1 | One continuous narrative | Never "technical notes" / stitched markdown; flowing scholarly argument |
| S2 | Flat letter-style structure | No subsections; topic sentences and transitions carry the order |
| S3 | Notions explained, formalisms mapped | Unfamiliar terms defined at first use; explicit correspondence table for borrowed formalisms (e.g. G/G/1); name the 2 most similar papers |
| S4 | Figure/table discipline | 1-2 consolidated diagrams, zero overlaps, legible text; zoom insets at the divergence point; too-close plots become bold-best tables with % improvement; concise captions |
| S5 | Density and budget | Exact page budget; compress verbose sections without touching any result number; clean build |

## Usage

Install by placing this directory at `~/.claude/skills/senior-paper-review/`, then ask
Claude Code to *"senior review <manuscript>.tex"*. The skill runs a mechanical build
gate, fans out four reviewer lenses (narrative, clarity, figures/tables, density),
verifies every finding against the source, and emits a ranked MAJOR/MINOR/POLISH
report next to the manuscript. It never edits the paper.

## Layout

- `SKILL.md` - the skill: standards + review workflow.
- `references/review-history.md` - provenance: the actual senior review rounds each
  rule was distilled from.
