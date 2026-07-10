# Update brief: fold senior-paper-review into manuscript-polish

**Purpose.** This file is the merge brief for updating the `manuscript-polish` skill
(`~/.claude/skills/manuscript-polish/`) with everything `senior-paper-review` knows.
Hand this file to the session that performs the update; each patch below names the
exact target file and what to add. Nothing in manuscript-polish needs to be removed.

**Why update.** manuscript-polish edits sentence-by-sentence, bottom-up, with a
generic style contract. The first run of senior-paper-review (2026-07-10, on
`tnse_13p_claude_2nd.tex`, report `tnse_13p_claude_2nd_senior_review.md`) caught
whole classes of defects that manuscript-polish's current checklists do not look for:

| Caught by senior skill | Why polish misses it today |
|---|---|
| Cross-section contradiction (line 409 "default = independence" vs 509 "default = Hölder") | whole-manuscript pass checks notation/claims, not declared-default consistency of method variants |
| A1–A8 bold note-header register re-arguing body content | no "note-header" or duplicated-caveat detector in writing-style.md or style_lint.py |
| Learn-then-Test / EVT never explained at first use | no notion-audit (first-use gloss) procedure |
| Borrowed formalism without a correspondence table (G/G/1 mapping) | no such concept anywhere in polish |
| Figure arrow-label overlapping box borders (found by pixel-zoom of the rendered PDF) | polish only greps the .log for Overfull; it never inspects the rendered PDF visually |
| Page budget exact-hold, unicode-dash, subsection count | not in polish's Step 3 checks |

## The source skill in one screen

`senior-paper-review` (repo: `~/.claude/skills/senior-paper-review`, v1 = 62763df)
distills three senior review rounds (+ every follow-up correction) into five
standards; provenance per rule in `references/review-history.md` of that repo.

- **S1 — one continuous narrative, never "technical notes".** Detector symptoms:
  abrupt section openings (header doing the transition), runs of 1–3-sentence
  paragraphs, lists carrying argumentation, bold/italic inline note-headers used as
  scaffolding, the same caveat/definition repeated near-verbatim in 2+ places,
  terminology/notation drift, paragraphs that pick up nothing from their predecessor.
- **S2 — flat letter-style structure.** No subsections/subsubsections; topic
  sentences and transitions carry the internal order; standard letter arc.
- **S3 — notions explained, formalisms mapped.** Every notion a domain-adjacent
  reviewer may not know gets a plain-terms gloss at FIRST use; every borrowed
  formalism gets an explicit correspondence (paper component ↔ formalism element),
  verified against textbook theory, ideally as a mapping table; name the 2 most
  technically similar published papers.
- **S4 — figure/table discipline.** 1–2 consolidated diagrams; zero overlaps and
  print-legible text (verify on the RENDERED PDF, at zoom); zoom insets must (a) zoom
  where curves DIVERGE, (b) not overlap the main curves (make headroom), (c) not let
  inset ticks collide with main-axis ticks; a plot whose difference stays invisible
  becomes a table with bold-best per row (bold ALL printed-precision ties) and a
  stated % improvement; captions 1–2 sentences, no internal artifact paths; every
  float referenced AND interpreted.
- **S5 — density and exact page budget.** Hold the venue budget exactly; compress the
  verbose section (habitually Evaluation) preserving every result number, equation,
  citation, label; kill cross-section duplicate caveats; no orphan lines; build
  hygiene = 0 overfull, 0 undefined/multiply-defined, 0 unicode dashes.

Mechanical gate (run before any reading):

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error MAIN.tex
pdfinfo MAIN.pdf | grep Pages                      # == stated budget, exactly
grep -c "Overfull" MAIN.log                        # 0
grep -iE "undefined (ref|cit)|multiply defined" MAIN.log   # none
grep -cP "[\x{2014}\x{2013}]" MAIN.tex             # 0 (ASCII -- in source is fine)
grep -cE '\\(sub)+section' MAIN.tex                # 0 when S2 applies
```

## Patch map (file by file in manuscript-polish)

### 1. `SKILL.md`
- Step 0 (recon): add the mechanical gate above as item 6; record the numbers before
  editing and re-run them in Step 3. Add "exact page budget" to the things to ask the
  user for (alongside tracked-changes preference).
- Step 3 (check & commit): extend the log checks with the dash / subsection / page
  count lines; add "no orphan lines on the final page" to the visual check.
- Modes: note that when the user says "senior review" / "review like the senior",
  polish should run in REVIEW-ONLY mode — findings + fixes proposed, no edits —
  i.e. delegate to or emulate senior-paper-review, then edit only on explicit request.

### 2. `references/writing-style.md`
Append an "anti-technical-notes" contract section = the S1 detector-symptom list
verbatim (7 symptoms). Add two rules the current contract lacks:
- Note-headers: `\textbf{Label.}` / `\emph{Label.}` opening a paragraph or embedded
  as scaffolding is a defect; replace with a topic sentence (keep labels only when
  cross-referenced, and then compress their bodies to one-clause pointers).
- Duplicated caveats: any qualifier/caveat/scope statement may appear in full ONCE;
  later occurrences become bare back-references. (Evidence: "simulator-internal"
  appeared 4x, "not an unconditional upper bound" 2x in the first-run manuscript.)

### 3. `references/paper-structure.md`
Add a "flat letter-style variant" subsection (S2): when the venue/senior demands it,
sections carry no subsections; internal order is topic-sentence-driven; the section
re-read must additionally check that each paragraph picks up its predecessor. Add the
notion-audit procedure to the section-level checklist: list technical notions in
order of first use, verify each has a plain-terms gloss AT first use (a gloss that
arrives in a later section is a finding). Add the formalism-correspondence rule
(S3): a borrowed formalism needs an explicit mapping — component ↔ element, verified
against the standard theory, ideally a compact table — plus the "name the 2 most
similar published papers" calibration item for the whole-manuscript pass.

### 4. `references/figures-tables-supplement.md`
Append the S4 rules not already present:
- The three zoom-inset placement rules (divergence region / headroom no-overlap /
  tick-collision) — origin: three consecutive senior corrections on one figure.
- Plot→table conversion recipe: bold best per row, bold ALL values tied at printed
  precision, state % improvement in caption or body (never both — that is a
  duplicate), define every column abbreviation (e.g. "GT").
- Diagram hygiene: zero overlaps verified on the rendered PDF at pixel zoom; panel
  `fit=` boxes must enclose every annotation they visually claim; legends must not
  wrap orphan items.
- Captions: 1–2 sentences; no internal artifact paths (`e02/REPORT.md`-style) in
  camera-ready captions; caption must not restate the body's interpretation sentence.
- Rendered-PDF inspection is MANDATORY for the float pass: Read the PDF pages
  visually (and zoom-crop dense figures); the .log catches overfull boxes, not
  label-on-border overlaps.

### 5. `references/review-panel.md`
Map the four senior lenses onto the panel as an alternative 4-lens configuration for
"senior gate" passes: R1 narrative (S1+S2), R2 clarity (S3, includes the notion audit
and theory-verification of correspondence tables), R3 figures/tables (S4, rendered-PDF
inspection), R4 density (S5, duplicates + orphans + budget slack report). Keep the
existing 5-persona panel for deep review; the lenses are cheaper and targeted.
Finding format to adopt for these passes:
`SEVERITY | file:line | "exact quote" | standard | concrete fix` — findings without a
grep-verifiable quote are discarded; severity = MAJOR (senior bounces) / MINOR
(draws a comment) / POLISH (wording).

### 6. `scripts/style_lint.py`
New checks to implement (names follow the existing hit-label convention: overclaim,
ai-voice, weasel, transition, semicolon, long-sentence, comma-heavy, abstract-*):
- `note-header`: paragraph-initial `\\(textbf|emph)\{[^}]{2,40}[.:]\}` in prose.
- `dup-caveat`: repeated long n-grams (e.g. 8-gram shingles, case-folded, math
  stripped) appearing in 2+ distinct sections; report both locations.
- `unicode-dash`: any U+2013/U+2014 in prose lines.
- `subsection-count`: count `\subsection`/`\subsubsection`; report (0 required only
  in letter mode — make it a reported metric, not a hard failure).
- `acronym-first-use`: ALL-CAPS token of length ≥2 whose first occurrence is not
  preceded/followed by a parenthesized expansion on the same line (heuristic; skip
  math and a small allowlist: units, venue names).
- `caption-restates-body`: caption sentence sharing an 8-gram with body prose.
- `list-abuse`: `itemize`/`enumerate` outside the Introduction whose items average
  under ~15 words (definitional bullets that belong in prose).
All heuristics stay advisory ("where to look, never what to conclude"), matching the
existing scripts/README.md philosophy.

## Ground rules to keep during the merge

- manuscript-polish's non-negotiables stay supreme: never change math/claims/numbers;
  surgical edits; preserve/branch; report honestly. The senior standards ADD review
  criteria; they do not license heavier rewriting.
- Polish EDITS, senior-review REVIEWS. Do not turn polish into a review-only skill;
  add the review-only "senior gate" as an explicit mode/trigger instead.
- Provenance: when porting a rule, keep a one-line origin note (which senior round) —
  the origins live in `senior-paper-review/references/review-history.md`.

## Acceptance test for the update

Re-run the updated manuscript-polish in review-only mode on
`/home/huylva1/ofh-cppo/tnse_13p_claude_2nd.tex` and check it independently rediscovers
at least: the A1–A8 note-header register (`:250`), the 4x simulator-internal caveat,
the missing LTT/EVT glosses (`:62`/`:614`), and — with rendered-PDF inspection — the
Figure 1 arrow-label/border overlap. That is the regression suite this brief was
distilled from.
