---
name: paper-index
description: Build a literature index from uploaded papers, PDFs, or a reading report. Use when user uploads multiple papers, a literature summary document, or asks to "read these papers" / "index these PDFs". This is the MANDATORY first step before any paper reading. HARD GATE: never start reading papers before the index is built and reading order is confirmed.
---

# Paper Index

## Purpose

Build a structured index of all papers before reading begins. This is the entry point to the paper reading workflow.

## Steps (execute without pausing for user input)

### 1. Extract all paper entries

Scan all provided materials (PDFs, reports, notes). For each paper, produce a row in this table:

| PaperID | Title | Authors/Year/Venue | Source | One-line Topic | Completeness |
|---|---|---|---|---|---|
| P01 | ... | ... | filename/section | ... | ✅ Full PDF / ❌ Abstract only / ❌ Title only |

### 2. Clarify only if critical (max 5 questions)

- Only ask if ALL papers lack abstracts/full text (cannot proceed at all)
- Default: proceed with what's available; mark gaps in placeholder notes
- Do NOT wait for answers — continue to step 3 immediately

### 3. Set reading order

Rank papers by:

1. Material completeness (full PDF first)
2. Relevance to the report's stated topic
3. Methodological representativeness
4. Dependency (foundational papers before dependent ones)

State the order and rationale in one sentence per paper.

### 4. Initialize Global Notes file

Output the initial `notes/00-Global.md` (see paper-notes skill for format).

### 5. Hand off automatically

After completing the index, immediately invoke the `paper-read` skill on the first paper. Do not stop.
