---
name: contest-intake
description: Scan, parse, and canonicalize all competition materials dropped into input_data/ (any format) into CONTEST.md, .agent/contest-rubric.md, .agent/contest-format.md, and .agent/input-manifest.md, then pause at Gate 0 for confirmation.
---

# Contest Intake Skill

Single-entry ingestion stage. The user drops **all** competition attachments (any filename, any format) into `input_data/` without renaming or filling `CONTEST.md` manually. This skill extracts and canonicalizes the context, **never fabricates missing rules**, and pauses at **Gate 0** for natural-language confirmation.

## Hard Rules
1. **Empty input gate**: Scan `input_data/` (ignoring `.gitkeep`). If empty, **HALT** and ask the user to drop competition materials into `input_data/`.
2. **Read-only source**: Never modify, move, rename, or delete any file inside `input_data/`.
3. **Zero fabrication & strict provenance**: Every extracted field written to `CONTEST.md`, `.agent/contest-rubric.md`, or `.agent/contest-format.md` MUST cite its source file as `[source: input_data/<filename>]`.
   - If a field is not found in the materials, write `[MISSING — needs confirmation]`.
   - If scoring criteria/weights cannot be parsed, write `RUBRIC_PARSE_FAILED` in `.agent/contest-rubric.md` and `CONTEST.md`.
   - If `Authoritative Source Definition` is not stated in the materials, propose a sensible default whitelist (e.g. `.gov`, `.edu`, SEC filings, peer-reviewed journals, official industry reports) and tag it `[DEFAULT — confirm]`.
4. **Multi-format parsing strategy**: Attempt to parse every file in `input_data/`:
   - `.md`, `.txt`, `.csv`, `.json`, `.html`, `.pdf`, and images (`.png`, `.jpg`, `.jpeg`, `.webp`) → read directly (or visually inspect images/scanned PDFs).
   - `.docx`, `.pptx`, `.xlsx` → extract text and tables using available Python/CLI tooling in the environment.
   - Any encrypted, corrupted, or unsupported file MUST be marked `UNREADABLE` in `.agent/input-manifest.md` with the exact reason — **never silently skip a file**.
5. **Required outputs**:
   - `.agent/input-manifest.md` — inventory table of every file (`File | Format | Status | Mapped Sections | Notes`) plus a list of missing fields, conflicts, or unreadable files.
   - `.agent/contest-rubric.md` — canonicalized scoring dimensions, weights, and thresholds (or `RUBRIC_PARSE_FAILED`).
   - `.agent/contest-format.md` — submission format rules (file type, page/word limit, required sections, templates).
   - `CONTEST.md` — auto-populated `Run ID` (generate `YYYY-MM-<slug>` if absent), `Topic`, `Rubric`, `Hard Constraints`, and `Authoritative Source Definition`, keeping the `Stage Gates & Loop Policy` and `Retrieval Policy` intact.
6. **Natural-language human gate (Gate 0 — always pause)**: After writing the outputs above, **STOP**. Do NOT start `ideate`. Present a concise summary table of:
   - Parsed files & any `PARTIAL` / `UNREADABLE` files
   - Extracted `Run ID`, `Topic`, `Rubric` (and weight sum check), `Hard Constraints`, `Format`, and `[DEFAULT]` / `[MISSING]` items
   - Decision prompt:
     - Confirm and proceed to `ideate`
     - Provide corrections or missing details in natural language (agent updates `CONTEST.md` / `.agent/*`)
     - Add more files to `input_data/` and re-run `contest-intake`
   - Ambiguous feedback or clarifying questions do **NOT** count as approval — answer and stay paused at Gate 0.
   When the user replies with an explicit decision, append it to `.agent/review-log.md` before proceeding.

## Workflow
1. Inventory all files in `input_data/`.
2. Extract text/tables/visual content from each file; record status (`OK`, `PARTIAL`, `UNREADABLE`).
3. Cross-check across files for conflicts (e.g. different deadlines or rubric weights) and flag them explicitly.
4. Write `.agent/input-manifest.md`, `.agent/contest-rubric.md`, `.agent/contest-format.md`, and `CONTEST.md`.
5. **STOP** at Gate 0 and wait for explicit natural-language confirmation.
