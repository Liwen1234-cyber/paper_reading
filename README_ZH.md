# paper-reading

> 基于 AI 的学术论文系统阅读技能套件

将你的 AI 从"帮我总结一下这篇论文"的工具，升级为严谨的阅读搭档。套件通过四个技能组成的流水线，输出结构化、有证据定位、跨论文关联的论文笔记。

---

## 工作流程

上传论文后，AI 不会直接开始总结，而是按以下流程推进：

- 📋 建立索引 — 扫描所有材料，建立文献清单，评估材料完整度，自动排定阅读顺序。
- 📖 逐篇精读 — 对每篇论文依次执行五个阶段：概览 → 深读 → 批判 → 关联 → 巩固。
- 🔍 综合分析 — 所有论文读完后，跨论文整合：共识、分歧、研究脉络、关系图谱。
- 📝 输出笔记 — 每一步都输出结构化 Markdown 文件，可直接复制保存到本地。


每个技能都有硬性门槛——必须完成前置步骤才能进入下一阶段。

---

## 技能说明

### paper-index（建立索引）

触发条件：上传论文 / "帮我读这些论文" / "整理一下这些 PDF"

- 从所有材料中提取论文条目，生成文献清单表（PaperID、标题、作者、会议/期刊、材料完整度）
- 评估材料完整度：✅ 全文 PDF / ❌ 仅摘要 / ❌ 仅标题
- 按完整度、主题相关性、依赖关系排定阅读顺序
- 初始化 notes/00-Global.md（全局笔记）
- 自动衔接 paper-read，无需用户手动触发

### paper-read（逐篇精读）

触发条件：索引建立后，对单篇论文精读

每篇论文依次执行五个阶段，中间不暂停：

阶段一 — 概览      : 三句话摘要、章节结构、关键术语、阅读建议
阶段二 — 深读      : 逐节解读（引言/方法/结果/讨论/结论）+ 逻辑链路表
阶段三 — 批判      : 审稿人视角：方法/结果/创新性/论证评估，"我会怎么反驳"
阶段四 — 关联      : 概念映射、后续研究问题、应用场景、相关工作方向
阶段五 — 巩固      : 思维导图式总结、一页纸摘要、5–10 道测试题

每篇读完后：输出 notes/Pxx - ShortTitle.md + 更新 notes/00-Global.md，然后自动进入下一篇。

防幻觉规则（全程强制执行）：
- 只基于提供的材料，不编造内容
- 每条关键结论必须附证据定位：PaperID + 章节 + 页码/图表编号
- 明确标注输出类型：Fact（原文事实）/ Interpretation（推断）/ Critique（评价）
- 材料中找不到时，直接说明"材料中未说明"并列出缺失项

### paper-review（综合分析）

触发条件："综合分析一下" / "写整体综述" / 所有论文读完后

需要至少 2 篇已完成精读的论文。输出内容：
- 跨论文共识与分歧分析
- 研究脉络与主题聚类
- 论文关系边列表：Pxx --[标签]--> Pyy
  标签类型：Extend / Alternative / Complement / Compare / Contradict / Same Benchmark / Borrow
- Mermaid 关系图（论文数 ≥ 3 时自动生成）
- 高级输出（根据目标自动选择）：综述提纲 / 演讲结构 / 项目提案
- 领域追踪策略：会
议/期刊、核心作者团队、搜索关键词

### paper-notes（文件输出协议）

触发条件：由其他三个技能在内部调用
定义三类笔记文件的精确格式和输出协议：
- notes/Pxx - ShortTitle.md — 单篇论文笔记（10 个必填小节）
- notes/00-Global.md — 全局笔记，每篇论文读完后更新
- notes/99-Overall.md — 最终整体综述，所有论文读完后生成

---
## 输出文件结构

notes/
├── 00-Global.md              # 全局主表 + 词汇表 + 跨论文关系（实时更新）
├── P01 - ShortTitle.md       # 单篇论文笔记
├── P02 - ShortTitle.md
├── ...
└── 99-Overall.md             # 最终整体综述

---
## 安装

### Claude Code

```bash
git clone https://github.com/your-repo/paper-reading.git ~/.claude/skills/paper-reading
```


在 ~/.claude/CLAUDE.md 中添加：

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

在 Cursor 的 Rules 或 Agent Settings 中添加对应 skill 路径。
### OpenClaw

```bash
git clone https://github.com/your-repo/paper-reading.git ~/.openclaw/workspace/skills/paper-reading
```

---
## 使用方法

第一步 — 上传论文，然后说：
"帮我读这些论文" / "整理一下这些 PDF" / "Read these papers"
第二步 — AI 自动建立索引并开始逐篇阅读，无需说"继续"。

第三步 — 所有论文读完后：
"综合分析一下" / "Write the overall review"
第四步 — 随时导出所有笔记：
"导出所有论文笔记" / "Export all paper notes"

---
## 完整示例

用户："帮我读这三篇论文 [上传 3 个 PDF]"

AI：[触发 paper-index]
"发现 3 篇论文，建立索引中..."
    P01 ✅ 全文 — Attention Is All You Need（Vaswani et al., 2017）
P02 ✅ 全文 — BERT（Devlin et al., 2019）
    P03 ❌ 仅摘要 — GPT-3（Brown et al., 2020）
阅读顺序：P01 → P02 → P03（基础依赖关系）
    初始化 notes/00-Global.md...
AI：[对 P01 触发 paper-read]
    阶段一 — 概览：...
    阶段二 — 深读：...
阶段五 — 巩固：...
    [输出 notes/P01 - Attention-Is-All-You-Need.md]
[输出更新后的 notes/00-Global.md]
    进入 P02...

[P02、P03 同样流程]
用户："综合分析一下"

AI：[触发 paper-review]
    共识：三篇论文均使用自注意力机制...
分歧：P01 聚焦机器翻译，P02 聚焦分类任务...
    [输出 Mermaid 关系图]
[输出 notes/99-Overall.md]

---

## 设计原则

- 流程优先 — 每篇论文都走完整的五阶段流程，不跳步
- 防幻觉第一 — 所有结论必须有证据定位，不确定的地方明确说明
- 增量验证 — 每篇读完即输出笔记，而不是最后一次性汇总
- 读者视角 — 始终围绕"我能学到什么、能用什么、可以质疑什么"展开
- 精简表达 — 只说有用的，不做填充式总结

---
## License

MIT