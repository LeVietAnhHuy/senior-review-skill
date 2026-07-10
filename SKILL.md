---
name: senior-paper-review
description: Review an academic manuscript (LaTeX) against our senior reviewer's accumulated standards - reads-as-one-narrative (never technical notes), flat letter-style sections, unfamiliar-notion clarity, explicit formalism correspondence (e.g. G/G/1 mapping) plus positioning/notation/standardization tables and equation-referenced algorithms, figure/table discipline (right-sized diagrams, zoom insets at divergence, bold-best tables, distinguishing-values-only tables), evaluation rigor (justified metrics, per-result theoretical mechanism, scenario provenance), and a hard page budget. Use when asked to "senior review", "review like the senior", or audit a paper before sending it up.
---

# Senior Paper Review

Reviews a manuscript the way our senior reviewer does. The skill is distilled from
every review round the senior gave on the O-FH/TNSE manuscripts (2026), including the
follow-up corrections they made when a first fix missed the point. It is a **review
skill**: it produces ranked findings with concrete fixes. It does not edit the
manuscript unless the user explicitly asks for the fix phase afterwards.

The senior's reviews cluster into six standards. Internalize them, then run the
workflow below.

---

## The five standards (what the senior actually checks)

### S1 — One continuous narrative, never "technical notes"

The single most repeated criticism: *"this reads like markdown chunks written
separately and stitched together — the similar published papers are written in a
completely different style."* The manuscript must read as one flowing scholarly
argument, calibrated against the 2 most technically similar published papers
(letter/journal style).

Detector symptoms (each one is a finding):
- Section headers doing the work of transitions; a section that opens abruptly
  with no bridge from the previous one.
- Runs of 1-3-sentence paragraphs; fragmented prose that enumerates instead of argues.
- Bullet/enumerate lists carrying argumentation that belongs in prose (lists are for
  genuinely parallel items only, e.g. contribution bullets).
- "Note headers": bolded inline labels (**Setup.** **Result.** **Caveat.**) used as
  scaffolding instead of topic sentences.
- The same caveat or definition repeated near-verbatim in 2+ sections (signature of
  per-section drafting).
- Terminology or notation drifting between sections (same thing, two names).
- Paragraphs that do not pick up anything from the paragraph before them.

### S2 — Flat, letter-style structure

- **No subsections or subsubsections.** Every section is one flat, continuous unit
  whose internal order is carried by topic sentences and transitions, not headers.
- Sections follow the standard letter arc: Introduction, Related Work, Model,
  Method/Analysis, Evaluation, Conclusion (names may vary).
- Paragraphs inside a section must be continuous and mutually supporting: each one
  advances the argument of the previous one.

### S3 — Unfamiliar notions explained; borrowed formalisms mapped

- Every technical notion a domain-adjacent reviewer may not know (nonstandard terms,
  project-specific constructs, unusual estimators) must be explained in plain terms at
  first use. *"Reading this is hard; several technical notions are unfamiliar"* is a
  bounce.
- When the paper borrows a standard formalism (queueing model, concentration bound,
  conformal method...), there must be an **explicit correspondence**: which component
  of the paper maps to which element of the formalism, verified against the standard
  theory (textbook-grade), ideally as a compact mapping table. (Origin: the senior
  required a section explaining exactly how the paper's components map onto G/G/1,
  "check this against queueing theory".)
- The paper should name the 2 most technically similar published papers; the review
  should list them (or flag that they are missing) so the author can send them along.
- **Positioning / gap table.** The paper should carry a table that places it against
  prior *published* work: one row per prior line (with citations), columns for the
  capabilities that matter, and a final "This work" row, making explicit which residual
  gaps of the prior work this paper closes. A Related-Work section that only narrates is
  a finding; the comparison belongs in a table the reader can scan.
- **Notation table.** A symbol-heavy paper needs a consolidated notation table so a
  reader can look up any symbol without hunting the prose. Missing it, in a paper with
  many symbols, is a finding.
- **Standardization / external-constant consolidation.** Values taken from standards or
  specifications (and assumed constants) that are otherwise scattered across the text and
  re-derived inline should be consolidated in one place - ideally a table with columns
  *quantity | value | source | where used* - and the inline derivations reduced to
  pointers. Scattering the same spec-sourced numbers across several sections is a finding.
- **Equation-referenced algorithms.** Every algorithm step that computes a modeled
  quantity must cite the specific equation number it evaluates (e.g. "compute the
  residual via (10)"), not describe it in generic prose ("compute the residual"). Generic
  steps read as unremarkable and are unreproducible; each vague step is a finding, and
  any load-bearing formula an algorithm needs but the paper never numbers should be given
  a numbered equation so the step can reference it.

### S4 — Figure and table discipline

- Systems/O-RAN papers carry **diagrams**: a workflow/pipeline or architecture figure.
  Prefer 1-2 consolidated diagrams over many small ones.
- Diagram hygiene: text large enough to read at print size; **zero overlaps** - no
  label over another label, no text over drawing elements, no legend over annotations.
- Curve plots where compared values sit too close: add a **zoom inset**. The inset
  must (a) zoom the region where the curves actually **diverge** - never a region
  where they coincide; (b) not overlap the main curves (create headroom, place the
  inset in empty space); (c) not let its tick labels collide with the main axes.
- If even a zoom cannot show a clear difference: **convert the figure to a table**,
  bold the best value per row/column, and state the % improvement.
- **Right-size figures.** A figure should be sized to its information content, not blown
  up to fill the width with oversized fonts. An over-large diagram (or one whose fonts
  dwarf the body text) is a finding, just as an illegibly small one is; the target is
  legible-but-not-dominating. A wide diagram forced into a single column until it is tiny,
  or a simple diagram spanning both columns for no reason, are both findings.
- **Tables hold distinguishing values, not constants.** A table should carry the values
  that *differ* across the compared cases (topologies, methods, settings). Constants
  common to every case do not belong in the table - state them once in text. A table
  padded with rows identical across all columns is a finding (move those rows to prose).
- Captions: concise, 1-2 sentences. No caption-as-paragraph. Captions carry no internal
  artifact paths (e.g. repository file names) and do not restate the body's interpretation.
- Every figure and table must be referenced and interpreted in the text.

### S5 — Density and page budget

- Hard page budget (the venue's, e.g. exactly 13 pages) - hold it exactly, not "about".
- Verbose sections get compressed (Evaluation is the habitual offender): cut duplicated
  caveats, merge fragmented paragraphs, delete connective filler. Compression must
  preserve **every** result number, equation, citation, and label.
- No orphan lines (a lone reference line spilling onto a new page is a finding).
- Build hygiene: 0 overfull hbox, 0 undefined / multiply-defined refs, 0 em/en-dash
  characters in prose (ASCII `--` in LaTeX source is fine).
- When the budget is hard and floats are many, note that **float area, not word count,
  often sets the page count**: a full-width `figure*`/`table*` reserves a two-column band,
  so converting an added full-width table to a single-column one, or right-sizing a
  figure, frees more space than cutting prose. Flag prose that was over-cut to win a
  layout battle a float change would have won without losing content.

### S6 — Evaluation rigor and self-containment

- **Justify non-standard metrics.** Any evaluation metric that is not standard/common
  must be justified - why this metric and not the usual one - and its presentation stated
  (which table/figure/number carries it, and how to read it). An unexplained bespoke metric
  is a finding.
- **Per-result theoretical mechanism.** Each results paragraph should not only report the
  observation but give the theoretical *why* - the mechanism, tied to the model's
  equations, that produces it. A results paragraph that states a number with no mechanistic
  explanation is a finding.
- **Scenario / topology provenance and realism.** The paper must state whether its
  evaluation scenarios (topologies, workloads, parameter sets) are constructed by the
  authors or reused from prior work; reused ones must be cited, and the paper should
  include at least some author-constructed scenarios grounded in realistic, deployable
  values. An uncited scenario of unclear origin, or a scenario set with no stated
  real-world grounding, is a finding.
- **Introduction depth.** The Introduction must fully motivate the problem, the tension it
  addresses, and the gap it closes - not a thin or truncated opener that jumps straight to
  contributions. A too-short Introduction that under-motivates is a finding.

House rules that bound the review itself:
- Every claim about the manuscript cites `file:line` and quotes the offending text.
- Never invent numbers; never propose a fix that changes a result value.
- Review only - no edits to the manuscript unless the user asks afterwards.

---

## Workflow

### Step 0 — Mechanical gate (always first)

Locate the main `.tex` (has `\documentclass` + `\begin{document}`). Build and measure:

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error MAIN.tex
pdfinfo MAIN.pdf | grep Pages                      # compare to the stated budget
grep -c "Overfull" MAIN.log
grep -iE "undefined (ref|cit)|multiply defined" MAIN.log
grep -cP "[\x{2014}\x{2013}]" MAIN.tex             # unicode dashes; expect 0
grep -cE '\\(sub)+section' MAIN.tex                # expect 0 under S2
```

Record the numbers. Any miss is automatically a MAJOR finding.

### Step 1 — Fan out the reviewer lenses

If the host supports parallel sub-agents, spawn the lenses concurrently on the same
manuscript; otherwise run them sequentially. Each lens gets: the manuscript path, the
built PDF path, its checklist from the standard above, and the instruction to return
findings as `{severity, location file:line, quoted text, why it fails the standard,
concrete fix}` - findings without a verifiable location are discarded.

- **R1 Narrative** (S1 + S2): read the whole paper start-to-finish for flow; run every
  detector symptom; check section openings/bridges, paragraph lengths, list abuse,
  duplicated caveats, terminology drift; check the Introduction fully motivates problem,
  tension, and gap (S6 intro-depth).
- **R2 Clarity & apparatus** (S3): list every technical notion in order of first use and
  mark each explained/unexplained at first use; verify the formalism-correspondence
  exists, is complete, and matches standard theory; identify (or flag missing) the 2 most
  similar papers; check for a **positioning/gap table**, a **notation table**, a
  **standardization-constant table**, and that **algorithm steps cite equation numbers**
  (flag any load-bearing formula the paper leaves un-numbered).
- **R3 Figures/Tables** (S4): read the rendered PDF pages visually. Check diagram
  legibility, **right-sizing** (not oversized/over-fonted, not needlessly full-width),
  and zero overlaps; inset placement rules; whether any plot should be a table (or vice
  versa); bold-best + % improvement in comparison tables; that tables hold **distinguishing
  values only** (constants moved to text); caption length and no artifact paths; and that
  every float is referenced and interpreted.
- **R4 Density** (S5): page budget, per-section length balance, duplicated content across
  sections, orphan lines, compressibility of the most verbose section; when floats are
  many, judge whether **float area rather than word count** is setting the page count.
- **R5 Evaluation rigor** (S6): for each metric, is it justified and its presentation
  stated; does each results paragraph give a theoretical mechanism, not just a number;
  is scenario/topology provenance stated (cited if reused, realistic if authored). This
  lens can be merged into R2/R4 when running sequentially.

### Step 2 — Verify

For each finding, confirm the quote exists at the cited location (`grep -n`) and that
the proposed fix does not touch any result number, equation, citation, or label.
Discard or downgrade anything that does not survive verification.

### Step 3 — Report

One report, ranked:

- **MAJOR** - the senior would bounce the draft (reads like notes; unexplained core
  notion; missing correspondence; illegible/overlapping figure; page budget missed).
- **MINOR** - would draw a comment (a weak transition, a long caption, one too-close
  plot without an inset).
- **POLISH** - wording-level.

Each finding: location, quote, standard violated (S1-S6), concrete fix. End with the
mechanical-gate numbers, the 2-most-similar-papers note, and an explicit statement of
what was checked and found clean. Save the report next to the manuscript
(`<main>_senior_review.md`) and summarize in chat. Do not modify the manuscript.
