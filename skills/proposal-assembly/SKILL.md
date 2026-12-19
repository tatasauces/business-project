---
name: proposal-assembly
description: Thin structured-assembly skill that converts approved ideate and business-ideas outputs into proposal/draft.md mapped to the competition rubric.
---

# Proposal Assembly Skill

This is a **THIN** skill. It performs structured assembly only — it does **NOT** generate new ideas, does **NOT** re-score, and does **NOT** retrieve new evidence.

## Hard Rules
1. **Natural-language gate (Gate 2)**: Confirm that the user has explicitly approved proceeding to proposal assembly for the **current `round`** — either via explicit natural-language approval in the current conversation OR a matching latest Gate 2 `APPROVE` entry in `.agent/review-log.md`. If missing or ambiguous, **HALT**. Do not assemble.
2. **Round consistency check**: Read the `handoff` YAML blocks in `handoff/ideate-output.md` and `handoff/business-output.md` and verify both have the same `round` number. If mismatched, **HALT** and notify the user so stale round outputs are never mixed.
3. **Inputs (read in this order)**:
   - `.agent/contest-rubric.md` → canonicalized rubric (exact dimension names and weights, extracted from `input_data/`)
   - `.agent/contest-format.md` → submission format rules (if any)
   - `handoff/ideate-output.md` → ideate scores, one-liners, `open_risks`
   - `handoff/business-output.md` → business scores, verdicts, `key_risks`, evidence labels
   - `evidence/` → retrieved source files (read only; do not add new sources)
   - `input_data/` → read-only fallback only if checking exact wording from original competition attachments
4. **Dimension-by-dimension assembly**: For each rubric dimension, create a clearly titled section in `proposal/draft.md`. Write only content that maps to that dimension. Preserve useful context from the upstream outputs so an expert can develop the draft without having to reconstruct the reasoning.
5. **Traceable citations**: Cite every factual, evaluative, or quantitative claim inline, including claims in tables. Use the most specific available source locator:
   - Evidence source: `[from: evidence/<filename>, p. <page>, "<section/table>"]`; include the source title and URL in a source-notes table when available.
   - Upstream handoff: `[from: handoff/ideate-output.md, <idea ID>/<field or section>]` or `[from: handoff/business-output.md, <idea ID>/<field or section>]`.
   - If a page, section, table, or other locator is unavailable, cite the source filename and available title/URL, and explicitly mark the locator as unavailable. Never invent a locator, URL, source detail, or stronger attribution than the input supports. Preserve the upstream provenance labels (`[VERIFIED]`, `[VERIFIED-NONAUTH]`, `[INFERRED]`, `[ASSUMED]`) where they affect how a claim should be interpreted; do not present inferred or assumed claims as verified.
6. **Use and present data**: Carry forward relevant figures available in the approved handoffs and `evidence/`, rather than replacing them with vague descriptions. Retain the source's units, timeframe, population/sample, denominator, and comparison basis whenever provided; identify estimates and limitations, and show any arithmetic used. Do not calculate or imply a new metric unless the inputs and method are explicit. Use a comparison table when multiple figures, alternatives, or evidence sources are easier to assess side by side; cite each row or data point. Do not force a table when it would reduce clarity.
7. **Coverage and source notes**: If a rubric dimension has no mapped content, write `"NO DIRECT EVIDENCE — needs supplement"` and do not fabricate. End with a `"Rubric Coverage Checklist"` table with columns `[rubric dimension | covered? Y/N | evidence count]`, followed by a concise `"Source Notes"` table mapping each cited evidence file to its source title, URL, available locator, and the claim(s) it supports. Clearly label these as drafting references, separate from proposal prose.
8. **Recommended ideas**: Only include ideas whose `business-ideas` verdict is `"recommended"`. Ideas with `"worth-revisiting"` go into a separate `"Appendix: Worth Revisiting"` section, with their `verified_count` displayed and cited to the matching handoff field.
9. Do NOT modify `handoff/` files. Do NOT create new evidence or retrieve new sources. Do NOT add a "conclusion" or "recommendation" beyond what the upstream files support.
