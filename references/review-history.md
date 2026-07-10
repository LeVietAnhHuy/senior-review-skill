# Provenance: the senior review rounds this skill distills

All rounds were given on the O-FH calibrated tail-reliability manuscripts
(IEEE TNSE track, `ofh-cppo` repo, 2026). Quotes paraphrased from Vietnamese.

## Round 1 — on `tnse_13p_claue.tex`

1. "Send the 2 most technically similar papers to this one." → S3 (similar-paper
   calibration; the pair also anchors the style target in Round 2).
2. "The paper is hard to read; several technical notions are unfamiliar." → S3
   (explain every unfamiliar notion at first use).
3. "The paper uses a G/G/1 queue - add a part explaining the correspondence: which
   components of the paper play which roles in G/G/1. Check this against queueing
   theory." → S3 (explicit formalism-correspondence, verified, ideally a mapping
   table). Implemented as a mapping table (arrival process per class -> lambda_k,
   c2_a,k; egress port -> single server; non-preemptive priority -> Cobham; Kingman
   two-moment wait; QNA departure-SCV propagation).
4. "If plotted values are too close, zoom in; if the difference is still too small
   after zooming, convert to a table, bold the best result, and add % improvement."
   → S4.

## Round 1 follow-ups (corrections while implementing Round 1)

5. "The zoomed panel shows only one green line - you must zoom where the three
   curves diverge, not where they coincide." → S4 inset rule (a).
6. "The zoom inset is drawn on top of the un-zoomed curves - fix it." → S4 inset
   rule (b): create headroom, place insets in empty space.
7. "The inset's y-ticks collide with the main plot's y-ticks." → S4 inset rule (c).

## Round 2 — major restructure, on `tnse_13p_claue_table.tex`

8. "This manuscript reads like technical notes - like markdown written chunk by
   chunk and then merged. The 2 papers you recommended are written in a completely
   different style." → S1 (the core standard).
9. "O-RAN papers like this use many diagrams, workflows, figures." + follow-up:
   consolidate into 1-2 diagrams (workflow/pipeline). → S4.
10. "In the current figures, text overlaps other text and the drawing." → S4
    diagram hygiene.
11. "Convert figures to tables when they do not show clear differences." → S4.
12. "Drop all subsections and subsubsections - write each as one section." → S2.
13. "Content must be consistent and continuous; paragraphs continuous and
    supporting each other." → S1/S2.
14. "Read letter-format papers for the style." → S2.

## Round 2 follow-ups (owner directives in the same round)

15. "Redraw Figure 1 - unclear, text too small." → S4 legibility.
16. "Caption for Figure 1: short and concise." → S4 captions.
17. "The Evaluation is too long-winded - compress it." → S5.
18. "Target exactly 13 pages." → S5 hard budget. (Orphan-line rule from the lone
    'reference [29]' line that once spilled to page 14.)
19. "Absolutely must not look like technical notes." → S1, stated as absolute.

## Standing house rules (project memory, bound the review itself)

- Every number in the paper must trace to committed artifacts; a review fix may
  never change or invent a result value.
- Claims about the manuscript cite file:line with a quote.
- Review and fix are separate phases; the skill only reviews.
