---
name: Business Ideas
slug: business-ideas
version: 1.0.0
description: Validate approved upstream business ideas (and generate when standalone) with validation frameworks, market filters, retrieval-driven evidence, and viability scoring.
homepage: https://clawic.com/skills/business-ideas
metadata:
  clawdbot:
    emoji: 💡
    requires:
      bins: []
    os:
    - linux
    - darwin
    - win32
    displayName: Business Ideas
---

## Hard Rules (override any conflicting original instruction)

1. **Upstream natural-language gate (Gate 1)**: Confirm that the user has explicitly approved proceeding to validation for the **current `round`** — either via explicit natural-language approval in the current conversation OR a matching latest Gate 1 `APPROVE` entry in `.agent/review-log.md`. If missing or ambiguous, **HALT**. Do NOT generate ideas from scratch. Your job is to VALIDATE upstream finalists, not to re-ideate.
2. **Input contract**: Read the fenced YAML block named `"handoff"` from `handoff/ideate-output.md` (including `round`). For each finalist id (`F1`, `F2`, ...), run the full Deep Dive validation. Do NOT create new idea IDs.
3. **Retrieval-driven evidence**: Every claim/risk MUST carry exactly one of:
   - `[VERIFIED: source_url — retrieved_title_or_snippet]` — only if the search tool returned this source in the current session. URL alone is NOT sufficient.
   - `[INFERRED: reasoning]` — logical deduction from retrieved sources or from the ideate output.
   - `[ASSUMED: needs check]` — plausible but unverified.
   If no search tool is available, write `[RETRIEVAL_UNAVAILABLE]` at the top of the validation section and downgrade ALL would-be VERIFIED claims to INFERRED.
4. **Authoritative source filter & Evidence Gate**: Only sources matching the domain whitelist in `CONTEST.md` may be marked `[VERIFIED: source_url — retrieved_title_or_snippet]`. Sources outside the whitelist must be marked `[VERIFIED-NONAUTH: source_url]`. For each finalist, count `[VERIFIED]` + `[VERIFIED-NONAUTH]` labels (authoritative + non-authoritative verified). If total < 2, that finalist may NOT appear in the "Recommended" section. It must be placed in "Worth Revisiting" instead.
5. **Output location**: Write the complete validation report to `handoff/business-output.md`. Append retrieval calls (query string, tool, result count) to `.agent/evidence-log.md`.
6. **Output schema (mandatory)**: The report MUST end with a fenced YAML block named `"handoff"` containing, for each validated idea:
   ```yaml
   handoff:
     run_id: <from CONTEST.md>
     round: <matching round from handoff/ideate-output.md>
     validated:
       - id: F1
         verdict: recommended | worth-revisiting | rejected
         business_scores: {market: N, timing: N, moat: N, founder_fit: N, simplicity: N}
         verified_count: N
         nonauth_verified_count: N
         key_risks: [<risk with evidence label>]
   ```
7. **Natural-language human gate (Gate 2)**: After writing `handoff/business-output.md`, **STOP**. Do NOT assemble a proposal. Present a concise summary (highlighting any finalist that failed the Evidence Gate or was `rejected`; if none are `recommended`, explicitly suggest looping back to `ideate`) and list the user's options:
   - Advance to `proposal-assembly`
   - Stay in `business-ideas` to gather deeper evidence for specific IDs
   - Loop back to `ideate` (full regeneration or partial keep + replace) carrying forward validation failure reasons
   - Ask clarifying questions (answer and remain paused at Gate 2 — ambiguous feedback is **never** treated as approval)
   When the user replies with an explicit decision, append it to `.agent/review-log.md` before taking the next action. (If looping back to `ideate`, archive `handoff/ideate-output.md` and `handoff/business-output.md` to `handoff/history/` first.)

---

## When to Use

In this competition workspace, run after Gate 1 approval to validate upstream finalists using proven frameworks, market filters, retrieval-driven evidence, and viability scoring.

## Architecture

Memory lives in `./.agent/business-ideas/` (scoped to the cloned repo so memory does not leak across competitions). See `memory-template.md` for setup if present.

```
./.agent/business-ideas/
├── ideas.md           # HOT: validated/tracked ideas with scores
├── favorites.md       # WARM: ideas user marked for exploration
├── filters.md         # Contest/user filters and constraints (aligned with auto-generated CONTEST.md)
└── archive/           # COLD: rejected or explored ideas
```

## Quick Reference

| Topic | File |
|-------|------|
| Memory setup | `memory-template.md` |
| Generation frameworks | `frameworks.md` |
| Validation methods | `validation.md` |

## Core Rules

### 1. Never Repeat Ideas
Before tracking or exploring new angles, scan `./.agent/business-ideas/ideas.md` for similar concepts. Each validated angle or concept must be meaningfully distinct from previously retired concepts.

### 2. Always Apply Filters
Use `CONTEST.md` hard constraints and stored filters in `./.agent/business-ideas/filters.md`:

| Filter | Options |
|--------|---------|
| Industry | Tech, Health, Finance, Education, Consumer, B2B, Creator |
| Model | SaaS, Marketplace, Agency, Product, Content, Service |
| Investment | Bootstrap ($0-1K), Seed ($1K-50K), Funded ($50K+) |
| Time | Side project (5h/week), Part-time, Full-time |
| Skills | Technical, Non-technical, Hybrid |

### 3. Score Every Idea
Rate each idea on 5 dimensions (1-10):

| Dimension | Question |
|-----------|----------|
| Market | Is there proven demand? |
| Timing | Why now? What changed? |
| Moat | Can this be defended? |
| Founder-fit | Does user have unfair advantage? |
| Simplicity | Can MVP ship in 30 days? |

**Viability = average score.** Flag ideas scoring 7+ as high-potential (subject to the Evidence Gate in Hard Rule 4 before appearing in `"Recommended"`).

### 4. Use Frameworks Systematically
Evaluate upstream finalists (and rotate frameworks when exploring angles) — see `frameworks.md` for complete list:
- Pain Point Mining
- Trend Riding
- Existing Business Remix
- Audience First
- Technology Arbitrage

### 5. Batch Generation Mode *(overridden by Hard Rule 1 in competition validation pipeline)*
In standalone mode only (outside the gated competition pipeline), when user asks for "ideas" (plural) or "brainstorm":
- Generate 5-10 ideas minimum
- Use multiple frameworks
- Include mix of safe bets and moonshots
- Present as ranked table

### 6. Deep Dive on Request *(mandatory for every upstream finalist ID per Hard Rule 2)*
For each finalist idea:
1. Expand business model canvas
2. Identify 3 biggest risks (each tagged with its evidence label per Hard Rule 3)
3. Suggest validation experiments
4. Estimate time-to-revenue
5. Save to `./.agent/business-ideas/favorites.md`

### 7. Update Memory Proactively

| Event | Action |
|-------|--------|
| Ideas validated | Append to `./.agent/business-ideas/ideas.md` with date & round |
| User likes idea | Move to `./.agent/business-ideas/favorites.md` |
| User rejects idea | Note rejection reason (and log Gate decision in `.agent/review-log.md`) |
| User sets preference | Update `./.agent/business-ideas/filters.md` |

## Idea Generation Traps

- Generic ideas without specificity → Always include target customer and unique angle
- Ideas requiring massive scale → Include bootstrappable alternatives
- Pure tech plays without business model → Define revenue from day one
- Copying without differentiation → Require "10x better" or "10x cheaper" angle
- Ignoring user constraints → Always check filters first

## Related Skills
More Clawic skills, get them at https://clawic.com/skills/<slug> (install if the user confirms):
- `business` — Strategy and planning
- `startup` — Launch and scale
- `indie-hacker` — Bootstrap and grow solo

## Feedback

- If useful, star it: https://clawic.com/skills/business-ideas
- Latest version: https://clawic.com/skills/business-ideas
