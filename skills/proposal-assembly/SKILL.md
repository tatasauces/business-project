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
4. **Assembly rule**: For each rubric dimension, create a section in `proposal/draft.md`. Under each dimension, write ONLY content that maps to that dimension, and tag the source of every claim as:
   - `[from: ideate]`
   - `[from: business-ideas]`
   - `[from: evidence/<filename>]`
   If a rubric dimension has NO mapped content, write `"NO DIRECT EVIDENCE — needs supplement"` and do not fabricate.
5. **Recommended ideas**: Only include ideas whose `business-ideas` verdict is `"recommended"`. Ideas with `"worth-revisiting"` go into a separate `"Appendix: Worth Revisiting"` section, with their `verified_count` displayed.
6. **Output**: Write `proposal/draft.md`. Include a `"Rubric Coverage Checklist"` at the end: a table with columns `[rubric dimension | covered? Y/N | evidence count]`.
7. Do NOT modify `handoff/` files. Do NOT create new evidence. Do NOT add a "conclusion" or "recommendation" beyond what the upstream files support.
