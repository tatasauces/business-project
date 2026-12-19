# Business Proposal Workspace

This repository is a reusable scaffold for business-proposal ideation, validation, and assembly. **Clone it fresh for each new competition.**

## Quick Start (Per Competition)

1. Drop **all** competition materials into `input_data/` — any filename, any format (`.pdf`, `.docx`, `.pptx`, `.xlsx`, `.csv`, `.txt`, `.md`, `.html`, `.png`/`.jpg`).
   - You do **not** need to rename files, split them, or fill out `CONTEST.md` manually.
2. Ask the agent to run `contest-intake` (or start directly — `ideate` triggers it automatically if `CONTEST.md` hasn't been generated yet).
3. Review the extracted summary at **Gate 0** and approve in natural language to begin ideation.

## Directory Structure

```text
business-proposal-workspace/
├── input_data/                 # DROP ALL competition files here (read-only, any format)
├── CONTEST.md                  # auto-generated per-competition context (from input_data/)
├── skills/
│   ├── contest-intake/SKILL.md # scans & parses input_data/ → CONTEST.md & .agent/*
│   ├── analysis/ideate/SKILL.md
│   ├── business-ideas/SKILL.md
│   └── proposal-assembly/SKILL.md
├── handoff/
│   ├── ideate-output.md        # latest ideate round finalists
│   ├── business-output.md      # latest business-ideas round validation
│   └── history/                # archived prior rounds (ideate-r{N}.md, business-r{N}.md)
├── evidence/                   # retrieved sources, one file per source
├── proposal/
│   └── draft.md                # assembled proposal (assembly stage writes here)
├── .agent/
│   ├── input-manifest.md       # file inventory, parse status & gaps from input_data/
│   ├── contest-rubric.md       # canonicalized rubric extracted from input_data/
│   ├── contest-format.md       # canonicalized submission format rules from input_data/
│   ├── evidence-log.md         # append-only log of retrieval calls (query, tool, result count)
│   └── review-log.md           # agent-maintained log of natural-language gate decisions & loop feedback
└── README.md
```

## Workflow & Natural-Language Stage Gates

This workspace uses **human-in-the-loop natural-language stage gates** with **iterative loopback**. You do **not** need to create any approval files manually — the agent pauses after each stage and automatically records your decision in `.agent/review-log.md`.

```text
input_data/ ──► contest-intake ──[Gate 0]──► ideate (round N) ──[Gate 1]──► business-ideas (round N) ──[Gate 2]──► proposal-assembly
                                                   ▲                              │
                                                   └─── loop back with feedback ──┘ (also available from Gate 1)
```

0. **Contest Intake** (`skills/contest-intake/SKILL.md`)
   - Scans and parses everything in `input_data/` (read-only).
   - Writes `.agent/input-manifest.md`, `.agent/contest-rubric.md`, `.agent/contest-format.md`, and `CONTEST.md`.
   - Always pauses at **Gate 0** for natural-language confirmation (e.g., *"確認無誤，開始 ideate"* or *"權重少了一項，應該補上..."*).
1. **Ideate** (`skills/analysis/ideate/SKILL.md`)
   - Requires Gate 0 confirmation for the parsed context (`CONTEST.md` & `.agent/contest-rubric.md`).
   - Writes finalists to `handoff/ideate-output.md` and pauses at **Gate 1**.
   - **Your natural-language options at Gate 1:**
     - Approve / advance: e.g., *"通過，進入驗證"* / *"Approve F1 and F2, proceed to validation."*
     - Loop back (full): e.g., *"這批不喜歡，往 B2B 方向重想"*
     - Loop back (partial): e.g., *"保留 F1，淘汰 F2 並補 2 個新點子"* (retired IDs are never reused)
     - Ask a question: agent answers and stays paused at Gate 1.
2. **Validate** (`skills/business-ideas/SKILL.md`)
   - Requires explicit natural-language approval from Gate 1 (checked in current conversation or `.agent/review-log.md`).
   - Uses the environment's search tool (or sets `RETRIEVAL_UNAVAILABLE=true` and downgrades claims to `[INFERRED]`).
   - Stores one file per retrieved source in `evidence/`, logs retrieval calls to `.agent/evidence-log.md`, writes validation results to `handoff/business-output.md`, and pauses at **Gate 2**.
   - **Your natural-language options at Gate 2:**
     - Approve / advance: e.g., *"通過，進入提案組裝"*
     - Re-validate: e.g., *"F1 證據還不夠，再多查一點"*
     - Loop back (full or partial): e.g., *"F2 不可行，保留 F1 回到 ideate 補新點子"*
     - Ask a question: agent answers and stays paused at Gate 2.
3. **Assemble** (`skills/proposal-assembly/SKILL.md`)
   - Requires explicit natural-language approval from Gate 2 (checked in current conversation or `.agent/review-log.md`).
   - Assembles only the matching latest `round` from `handoff/ideate-output.md` and `handoff/business-output.md` into `proposal/draft.md`, following `.agent/contest-rubric.md` and `.agent/contest-format.md`.
   - Keeps relevant figures and inline, source-locatable citations in the draft; uses comparison tables where they improve readability and ends with rubric coverage and source notes for expert follow-up.
