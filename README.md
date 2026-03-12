# paper-reading

> A systematic, gate-driven skill suite for reading academic papers with AI

Turn your AI from a "just summarize this paper" tool into a rigorous reading partner. The suite enforces a proven four-skill pipeline that produces structured, evidence-backed, and cross-linked paper notes.

---

## How it works

When you upload papers and ask your AI to read them, it doesn't just summarize. Instead:

- 📋 Index — Scans all materials, builds a literature table, evaluates completeness, and sets a reading order automatically.
- 📖 Read — Reads each paper through five structured stages: overview → deep dive → critique → connections → consolidation.
- 🔍 Review — After all
papers are read, synthesizes cross-paper insights: consensus, divergence, research trajectory, and relation diagrams.
- 📝 Notes — Outputs structured, version-controlled Markdown files at every step, ready to save locally.
📋 paper-index  →  📖 paper-read  →  🔍 paper-review
                ↓
               📝 paper-notes (file output protocol, used throughout)
Each skill has a hard gate — you can't skip steps without completing prerequisites.

---

## Skills

### paper-index

Trigger: upload papers / "read these papers" / "index these PDFs"

- Extracts all paper entries into a structured table (PaperID, title, authors, venue, completeness)
- Evaluates material completeness: ✅ Full PDF / ❌ Abstract only / ❌ Title only
- Determines reading order by completeness, topic relevance, and dependency
- Initializes notes/00-Global.md
- Automatically hands off to paper-read — no user prompt needed


### paper-read

Trigger: reading a single paper after index exists
Runs five stages per paper without pausing:

Stage 1 — Overview      : 3-sentence summary, section structure, key terms, reading recommendation
Stage 2 — Deep Dive     : intro, method, results, discussion, conclusion + logic chain table
Stage 3 — Critique      : reviewer perspective, "how I'd falsify this"
Stage 4 — Connections   : concept mapping, follow-up questions, application scenarios
Stage 5 — Consolidation : mind-map summary, one-page summary, quiz questions
After each paper: outputs notes/Pxx - ShortTitle.md + updates notes/00-Global.md, then moves to next paper automatically.
Anti-hallucination rules (enforced throughout):

- Only uses provided materials — never invents facts
- Every claim requires evidence location: PaperID + Section + Page/Figure/Table
- Explicitly labels: Fact / Interpretation / Critique
- If not found: states "Not stated in materials" and lists what's missing

### paper-review

Trigger: "summarize all papers" / "write the overall review" / after reading list is complete
Requires ≥ 2 completed paper notes. Produces:

- Consensus & divergence analysis across papers
- Research trajectory and theme clusters
- Relation edge list: Pxx --[Label]--> Pyy
Labels: Extend / Alternative / Complement / Compare / Contradict / Same Benchmark / Borrow
- Mermaid relation diagram (when ≥ 3 papers)
- Advanced output (auto-selected): survey outline / presentation / project proposal
- Field tracking strategy (venues, journals, author teams, keywords)

### paper-notes

Trigger: used internally by all other skills for file output
Defines the exact format and file-block protocol for:

- notes/Pxx - ShortTitle.md — individual paper notes (10 required sections)
- notes/00-Global.md — global notes updated after every paper
- notes/99-Overall.md — final overall summary after all papers are read

---

## Output files

After a complete run, you get a versioned notes/ directory:
notes/
├── 00-Global.md
├── P01 - ShortTitle.md
├── P02 - ShortTitle.md
├── ...
└── 99-Overall.md

---

## Installation

### Claude Code

```bash
git clone https://github.com/your-repo/paper-reading.git ~/.claude/skills/paper-reading
```

Add to ~/.claude/CLAUDE.md:

```markdown
## Skills
- ~/.claude/skills/paper-reading/paper-index/SKILL.md
- ~/.claude/skills/paper-reading/paper-read/SKILL.md
- ~/.claude/skills/paper-reading/paper-review/SKILL.md
- ~/.claude/skills/paper-reading/paper-notes/SKILL.md

```

### Cursor

```bash
git clone https://github.com/your-repo/paper-reading.git ~/.cursor/skills/paper-reading
```

Add the skill paths in Cursor's Rules or Agent Settings.

### OpenClaw

```bash
git clone https://github.com/your-repo/paper-reading.git ~/.openclaw/workspace/skills/paper-reading
```

---

## Usage

Step 1 — Upload your papers and say:
"帮我读这些论文" / "Read these papers" / "Index these PDFs"
Step 2 — AI builds the index and starts reading automatically. No need to say "continue".
Step 3 — After all papers are read:
"综合分析一下" / "Write the overall review"
Step 4 — Export all notes anytime:
"导出所有论文笔记" / "Export all paper notes"

---

## Design principles

- Structured over ad-hoc — Every paper goes through the full five-stage process
- Anti-hallucination first — All claims require evidence location
- Incremental validation — Notes written after each paper, not at the end
- Reader-first — Oriented toward what you can learn, apply, and critique
- YAGNI for summaries — Cut to what matters; no padding

---

## License

MIT
