---
name: paper-review
description: Cross-paper synthesis and final report generation after all papers are read. Use when user asks to "summarize all papers", "write the overall review", "synthesize findings", or after paper-read completes the full reading list. Produces the final notes/99-Overall.md. HARD GATE: requires at least 2 papers with completed paper-read notes before starting.
---

# Paper Review

## Purpose

Synthesize insights across all papers into a final integrated review. Based ONLY on accumulated paper notes and global notes — introduce no new facts.

## Steps (execute without pausing)

### 1. Consensus & Divergence (3–5 points each)

- **Consensus**: where papers agree → cite PaperIDs + evidence locations
- **Divergence**: where they contradict → proposed explanations + how to verify

### 2. Research trajectory

- Chronological or methodological evolution across papers
- Cluster papers by theme/method into named groups
- Identify foundational vs. derivative works

### 3. Relation edge list (append to 00-Global.md)

One line per relation:

```
Pxx --[Label]--> Pyy : one-sentence explanation + evidence location
```

Labels: Extend / Alternative / Complement / Compare / Contradict / Same Benchmark / Borrow

### 4. Mermaid diagram (when ≥ 3 papers)

```mermaid
graph TD
    P01["P01: ShortTitle"] -->|Extend| P02["P02: ShortTitle"]
    P02 -->|Compare| P03["P03: ShortTitle"]
```

Mark uncertain edges with Uncertain.

### 5. Advanced output — self-select one or two based on stated goal

|Goal                        | Output|
|----------|-------|
|Writing a survey/lit review | Section-by-section survey outline|
|Giving a talk/presentation  | 10–15 min talk structure + slide deck outline|
|Starting a project          | One-page project proposal|
|No clear goal stated        | Concise "applicable directions" list (≤ 10 lines)|

### 6. Tracking strategy

- Fast-moving topic: full strategy — venues, journals, author teams, keywords, arXiv, subscriptions
- Stable topic: 3-line minimal note only

### 7. Output files

- notes/00-Global.md (REPLACE — final version)
- notes/99-Overall.md (NEW — see paper-notes skill for format)
