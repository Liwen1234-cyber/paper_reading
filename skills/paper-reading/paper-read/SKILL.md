---
name: paper-read
description: Systematically read a single academic paper through five stages: overview, deep dive, critique, connections, and consolidation. Use when reading an individual paper after the index is built (paper-index). Produces a paper note file and updates the global notes after each paper. HARD GATE: requires a PaperID from an existing index before starting.
---

# Paper Read

## Anti-hallucination rules (enforce strictly)

1. Only use provided materials — never invent facts
2. Every key claim must include evidence location: `PaperID + Section + Page (or Figure/Table number)`
3. Explicitly label: **Fact** (from material) / **Interpretation** (your reasoning) / **Critique** (your evaluation)
4. If not found: say **"Not stated in materials"** and list what's missing

## Five Stages (run sequentially, no pausing between stages)

### Stage 1 — Overview

- 3-sentence summary of topic and research goal
- Chapter/section structure with 1-2 sentence description each
- Likely core contribution (with caveat if uncertain)
- 5–10 key terms with brief definitions
- Reading recommendation: which section to prioritize and why

### Stage 2 — Deep Dive

Work through each section systematically:

**Introduction**: problem statement, background, research questions, stated contributions (extract verbatim)

**Method**: approach/technique, execution steps, key variables/metrics/hyperparameters, limitations acknowledged, rationale for method choice

**Results**: key findings, 2–3 key figures/tables described, result-to-question mapping, unexpected findings, statistical validity (significance, ablations, confidence)

**Discussion**: author interpretation, comparison to prior work, theoretical/practical implications, limitations, future directions

**Conclusion**: core claims, restated contributions, connection back to intro questions, future outlook

Output a **Logic Chain Table**: `Research Question → Method → Key Result → Conclusion` (each cell must be locatable)

### Stage 3 — Critique

From a reviewer + replication perspective:

- Method: strengths, weaknesses, better alternatives
- Results: credibility, alternative explanations
- Innovation: novelty and contribution size relative to field
- Argument: logical soundness, weak links
- Summary table: Research Question / Method / Results / Discussion / Conclusion dimensions
- **"How I'd falsify this"**: concrete steps to challenge the conclusions; list missing info if materials insufficient

### Stage 4 — Connections

- Concept mapping to related knowledge (give multiple paths if background unknown)
- 3+ follow-up research questions (testable/experimentable)
- 2–3 application scenarios with prerequisites (data, compute, engineering needs)
- Related work directions: if no internet access, give search keywords, venues, and author teams instead of specific paper titles

### Stage 5 — Consolidation

- Mind-map style summary (nested bullet list)
- One-page plain-language summary (for non-specialist colleague)
- 5–10 quiz questions with answers

## After all five stages

1. Output paper note file: `notes/Pxx - ShortTitle.md` (see paper-notes skill for format)
2. Output updated `notes/00-Global.md` (full replace)
3. Without pausing, move to next paper in the reading order
