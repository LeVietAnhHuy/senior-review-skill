# senior-paper-review

A Claude Code skill that reviews an academic LaTeX manuscript against our senior
reviewer's accumulated standards, distilled from every review round on the O-FH/TNSE
manuscripts (2026).

## The six standards

| # | Standard | One-liner |
|---|----------|-----------|
| S1 | One continuous narrative | Never "technical notes" / stitched markdown; flowing scholarly argument |
| S2 | Flat letter-style structure | No subsections; topic sentences and transitions carry the order |
| S3 | Clarity & apparatus | Unfamiliar terms defined at first use; correspondence table for borrowed formalisms (e.g. G/G/1); positioning/gap table vs prior work; notation table; standardization-constant table; algorithm steps cite equation numbers; name the 2 most similar papers |
| S4 | Figure/table discipline | 1-2 consolidated, right-sized diagrams, zero overlaps; zoom insets at the divergence point; too-close plots become bold-best tables with % improvement; tables hold distinguishing values only (constants to text); concise captions |
| S5 | Density and budget | Exact page budget; compress verbose sections without touching any result number; clean build; float area (not word count) often sets page count |
| S6 | Evaluation rigor & self-containment | Non-standard metrics justified + presentation stated; each result paragraph gives the theoretical mechanism; scenario/topology provenance (cite if reused, realistic if authored); Introduction fully motivates the gap |

## Usage

Install by placing this directory at `~/.claude/skills/senior-paper-review/`, then ask
Claude Code to *"senior review <manuscript>.tex"*. The skill runs a mechanical build
gate, fans out reviewer lenses (narrative, clarity/apparatus, figures/tables, density,
evaluation rigor), verifies every finding against the source, and emits a ranked
MAJOR/MINOR/POLISH report next to the manuscript. It never edits the paper.

## Layout

- `SKILL.md` - the skill: standards + review workflow.
- `references/review-history.md` - provenance: the actual senior review rounds each
  rule was distilled from.
