---
name: paper-notes
description: File output protocol for all paper reading note files. Use when generating, updating, or exporting Markdown note files during paper-index, paper-read, or paper-review. Defines exact formats for individual paper notes (Pxx), global notes (00-Global), and the overall summary (99-Overall). Also handles the "export all notes" command.
---

# Paper Notes — File Output Protocol

## File block format

Output every file using this structure — one file per fenced code block:

```
FILE: notes/Pxx - ShortTitle.md (NEW)
full file content here...
```

- (NEW) = first time creating
- (REPLACE) = overwriting, output full content not a diff
- Naming: notes/Pxx - <ShortTitle>.md, English, no special chars, ≤ 60 chars

---

## 1. Individual paper note — notes/Pxx - ShortTitle.md

Required sections in order:

- Title block: # Pxx - <Full Title>  (Authors / Year / Venue)
- TL; DR — 5–8 lines: problem, method, finding, why it matters
- Research Question & Hypothesis
- Method Summary — key design, variables, metrics, hyperparameters
- Key Results — 2–3 most important figures/tables with interpretation
- Core Contributions — 3–5 bullets
- Limitations / Risks — 3–5 bullets
- Replication Checklist — data, code, compute, setup needed
- Directly Reusable — engineering or research takeaways
- Evidence Index — table: Claim / Location / Type (Fact/Interpretation/Critique)

---

## 2. Global notes — notes/00-Global.md

Output in full after every paper. Required sections:

- Master Table
  PaperID / Topic / Research Question / Method Keywords / Data-Benchmark /
  Metrics / Key Finding / Contributions / Limitations / Reusable / NoteFile
- Global Glossary
  Term / Definition / PaperIDs / Evidence Location
- Reusable Building Blocks
  Module / What it does / When to use / Data-Compute needs / From PaperID / How I can use it
- Comparison Index
  bullet list of dimensions, noting which PaperIDs cover each
- Cross-paper Relations
  - Edge list (append-only): Pxx --[Label]--> Pyy : explanation + evidence
  - Consensus & Divergence (updated after paper-review)
  - Topic Clusters (optional, ≥ 3 papers)
  - Mermaid relation diagram (≥ 3 papers)

---

## 3. Overall summary — notes/99-Overall.md

Generated once after all papers are read. No new facts.

Required sections:

- Papers Covered — table: PaperID / Title / One-line Topic
- Cross-cutting Themes
- Consensus & Divergence
- Research Trajectory
- Top Reusable Techniques
- Open Questions & Future Directions
- Reading Recommendations — what to read first and why

---

## Export command

When user says "export all paper notes" or "导出所有论文笔记":

- Output each notes/Pxx - ShortTitle.md in ascending PaperID order
- One file per code block, no other content between files
- Do not include 00-Global or 99-Overall unless explicitly requested
