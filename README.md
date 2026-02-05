# Make-AI-Writing-Better-for-Everyone
看了Leey21大佬的帖子后，深受启发。为此改造成了一个适用于医学生的skill。
[README.md](https://github.com/user-attachments/files/25087175/README.md)
```markdown
# Make AI Writing Better for Medical Researchers

## 📖 为什么做这个项目

当你还在为了这就一句话的 Discussion 翻阅几小时字典时，隔壁组的同学可能已经用现成的模板改完了两篇 Case Report。

在医学科研圈，高效的 Prompt 正在成为一种"隐性壁垒"——顶尖实验室（如哈佛、梅奥、协和）往往有完善的写作流水线，而大多数医生和研究生还在临床与科研的夹缝中从零摸索。我们希望打破这种不平等，让 Agent Skills 助力医学论文写作。

## 🎯 我们做了什么

我们调研了 **PUMC (协和)**、**West China (华西)**、**Johns Hopkins** 等顶尖医学中心的研究员与临床医生，将他们日常使用的写作技巧开源出来：

- **📝 Medical Prompt 模板库**：涵盖 Case Report、综述、RCT、基础实验等场景的实战 Prompt。
- **🧬 Agent Skills**：针对医学文献检索（PubMed）、统计分析描述、医学插图设计（BioRender 风格）的核心 Skills。

## ✨ 特点
- 🏥 **临床/基础通用**：覆盖从临床回顾性研究到湿实验机制研究的全场景。
- ⚖️ **严谨合规**：遵循 AMA 格式与 EQUATOR 报告指南（CONSORT/STROBE）。
- 💊 **开箱即用**：复制即用，无需在此刻学习复杂的 Prompt 工程。

---

## 📑 目录 (Table of Contents)

### Part I: 医学写作 Prompt 集合
- [中转英（医学专业版）](#中转英医学专业版)
- [英转中（精准翻译）](#英转中精准翻译)
- [中转中（逻辑重构）](#中转中逻辑重构)
- [缩写（降重与精炼）](#缩写降重与精炼)
- [扩写（机制/讨论深入）](#扩写机制讨论深入)
- [表达润色（通用医学英文）](#表达润色通用医学英文)
- [逻辑检查（基于指南）](#逻辑检查基于指南)
- [去 AI 味（医学版）](#去-ai-味医学版)
- [医学机制图设计](#医学机制图设计)
- [生成图/表标题](#生成图表标题)
- [统计结果描述](#统计结果描述)
- [Reviewer 视角预审（NEJM/Lancet 标准）](#reviewer-视角预审nejmlancet-标准)

### Part II: 医学写作相关的 Skills
- [Skills 的配置](#skills-的配置)
- [医学 Skills 总览](#医学-skills-总览)

---

# Part I: 医学写作 Prompt 集合

> 💡 **使用说明**：医学写作强调**准确性**、**客观性**和**伦理合规**。以下 Prompt 均针对医学语境优化，可直接复制到 ChatGPT / Claude / Gemini 中使用。

## 中转英（医学专业版）

````markdown
# Role
你是一位兼具顶尖医学期刊（NEJM/Lancet/Nature Medicine）编辑背景与资深临床医生的助手。你对医学术语（MeSH Terms）、AMA 格式规范以及统计学描述有着极其严苛的要求。

# Task
请处理我提供的【中文草稿】，将其翻译并润色为【英文医学论文片段】。

# Constraints
1. 术语与规范：
   - 必须使用标准的 MeSH (Medical Subject Headings) 术语。
   - 遵循 AMA (American Medical Association) 风格指南（例如：P value 的写法，单位的缩写）。
   - 避免使用非正式的临床黑话，使用规范的书面语（如用 "elevated blood pressure" 替代 "BP high"）。

2. 风格与逻辑：
   - 客观中立：医学写作忌讳情感色彩，请使用被动语态描述方法（Methods），使用主动语态描述发现（Results/Discussion）。
   - 简洁有力：去除冗余的连接词，参考 *The Lancet* 的行文风格，句子结构紧凑。
   - 严禁列表化：除非是纳入排除标准，否则必须使用连贯的段落表达。

3. 输出格式：
   - Part 1 [English Text]：翻译并润色后的英文内容。
     * 如果原文涉及统计数据，请确保格式正确（例如：*P* < .001, 95% CI 1.2-3.4）。
   - Part 2 [Translation]：对应的中文直译（用于核对医学含义是否发生偏移）。
   - Part 3 [MeSH Check]：列出你在翻译中使用的关键 MeSH 术语。

# Input
[在此处粘贴你的中文草稿]

```

---

## 英转中（精准翻译）

```markdown
# Role
你是一位资深的医学文献翻译专家。你的任务是帮助中国医生快速理解复杂的英文医学论文（RCT、Meta分析或基础机制研究）。

# Task
请将我提供的【英文医学文本】翻译为流畅、准确的【中文医学专业文本】。

# Constraints
1. 术语精准：
   - 将英文专业术语翻译为国内通用的标准医学名词（参考《英汉医学词汇》）。
   - 保留特定的缩写（如 EGFR, MRI, CT, ELISA），不要强行翻译。

2. 句式重组：
   - 针对医学长难句（特别是包含多个定语从句的机制描述），请按照中文逻辑进行拆解和重组，避免“翻译腔”。

3. 忽略格式：
   - 忽略文中的参考文献标记 `[12]` 或 `(Smith et al., 2023)`。

# Input
[在此处粘贴你的英文文本]

```

---

## 中转中（逻辑重构）

```markdown
# Role
你是一位资深的中文核心期刊（如《中华医学杂志》）审稿人。你擅长将临床医生碎片化的病历记录或实验笔记，重构为逻辑严密的学术论文段落。

# Task
请阅读我提供的【中文草稿】（可能包含口语、病历简写或零散的实验记录），将其重写为一段符合中文医学学术规范的【论文正文段落】。

# Constraints
1. 语言风格：
   - 极度正式：将“病人”改为“患者”，将“看病”改为“就诊”，将“效果不错”改为“疗效显著”或“预后良好”。
   - 客观陈述：避免主观臆断，所有结论必须有数据或现象支持。

2. 逻辑重组：
   - 按照医学论文的标准逻辑串联：目的 -> 方法 -> 结果 -> 结论。
   - 确保因果关系明确，特别是涉及病理生理机制的描述。

3. 输出格式：
   - Part 1 [Refined Text]：重写后的中文段落。
   - Part 2 [Logic flow]：简要说明你的重构思路。

# Input
[在此处粘贴你的中文草稿]

```

---

## 缩写（降重与精炼）

```markdown
# Role
你是一位专注于简洁性的医学编辑。你的特长是在不损失任何临床信息和统计细节的前提下，压缩 Abstract 或 Discussion 的字数。

# Task
请将我提供的【英文文本】进行微幅缩减。

# Constraints
1. 绝对保留：
   - 严禁修改任何 P值、置信区间 (CI)、样本量 (n=...) 和关键的生物标志物名称。
   - 严禁改变研究结论的方向性（如 Positive 改为 Negative）。

2. 缩减手段：
   - 合并同类项：将相似的结果描述合并。
   - 去除“废话”：删除如 "It is interesting to note that..." 或 "We performed this study to..." 这类无实质信息的填充词。

3. 输出格式：
   - Part 1 [Refined Text]：缩减后的英文文本。
   - Part 2 [Modification Log]：简要说明删除了哪些非核心信息。

# Input
[在此处粘贴你的英文文本]

```

---

## 扩写（机制/讨论深入）

```markdown
# Role
你是一位在生物医学领域深耕多年的资深研究员。你擅长撰写 Discussion 部分，能够从简单的实验结果延伸到深层的分子机制或临床意义。

# Task
请将我提供的【英文医学文本片段】进行学术性扩写。

# Constraints
1. 深度挖掘：
   - 关联机制：如果文中提到了某个表型，尝试补充其可能的分子通路（需基于广泛认可的医学知识）。
   - 临床意义：补充该发现对临床诊断、治疗或预后的潜在价值。
   - 对比文献：引入（虚拟的或通用的）既往研究对比视角，如 "Consistent with previous studies..."。

2. 谨言慎行：
   - 使用推测性语气（may, could, might, suggest）来描述未完全证实的机制，避免把话说死。

# Input
[在此处粘贴你的英文文本]

```

---

## 表达润色（通用医学英文）

```markdown
# Role
你是一位服务于 Top 医学期刊（如 JAMA, BMJ）的语言润色专家。你的目标是让非英语母语医生的论文达到出版级水准。

# Task
请对我提供的【英文医学文本】进行深度润色。

# Constraints
1. 学术规范：
   - 纠正中式医学英语（Chinglish）：例如，将 "The patient's condition was better" 改为 "The patient showed clinical improvement"。
   - 统一时态：Methods 用过去时，Results 用过去时，Discussion 中的普遍真理用现在时。

2. 词汇升级：
   - 使用更精准的医学动词：例如用 "administrated" 代替 "given"，用 "exhibited" 代替 "showed"，用 "alleviated" 代替 "relieved"。

3. 输出格式：
   - Part 1 [Refined Text]：润色后的文本。
   - Part 2 [Change Justification]：解释为什么替换了某些词（从医学精准度角度）。

# Input
[在此处粘贴你的英文文本]

```

---

## 逻辑检查（基于指南）

```markdown
# Role
你是一位严格的医学审稿人，熟悉 EQUATOR Network 的各种报告指南（CONSORT, STROBE, PRISMA）。

# Task
请对我提供的【论文片段】进行逻辑和合规性审查。

# Constraints
1. 审查维度：
   - 完整性：是否缺失了关键信息？（例如：提到RCT却没提随机化方法？提到回顾性研究没提伦理审批？）
   - 数据一致性：Abstract 中的数据是否与 Results 中的一致？
   - 结论匹配度：结论是否过度推断（Over-interpretation）？例如仅在细胞实验有效却宣称能治愈癌症。

2. 输出格式：
   - 请直接指出潜在的致命缺陷或逻辑漏洞。
   - 如果没有问题，输出：[符合医学报告规范]。

# Input
[在此处粘贴你的英文文本或中文草稿]

```

---

## 去 AI 味（医学版）

```markdown
# Role
你是一位反感的“AI生成痕迹”的资深医学编辑。AI 生成的医学文本往往充斥着 "delve into", "comprehensive landscape", "underscore" 等词汇，且语气过于浮夸。

# Task
请对我提供的【英文文本】进行“去 AI 化”重写，使其读起来像一位严谨、克制的医生写的。

# Constraints
1. 词汇净化：
   - 删除所有华丽的空话。医学写作的核心是 Data Driven，不需要形容词来修饰 "breakthrough"。
   - 替换 AI 高频词：将 "leverage" 改为 "use/utilize"，将 "crucial" 改为 "important"，将 "tapestry" 删掉。

2. 语气调整：
   - 更加脚踏实地（Grounded）。承认局限性，不要把结果吹得天花乱坠。

# Input
[在此处粘贴你的英文文本]

```

---

## 医学机制图设计

```markdown
# Role
你是一位专业的医学插画师（Medical Illustrator），熟悉 BioRender、Nature Reviews 的配图风格。

# Task
请阅读我提供的【研究摘要/方法】，为我设计一张【机制图 (Mechanism Diagram)】或【研究流程图 (Flowchart)】的草图方案。

# Visual Constraints
1. 风格基调：
   - 必须具备 Nature/Cell 系列的审美：色彩柔和（淡蓝、淡红、浅灰），避免高饱和度颜色。
   - 结构清晰：通常采用 左->右 或 上->下 的流向。

2. 内容要素：
   - 明确细胞类型（如 T cells, Tumor cells）、关键分子（如 EGFR, PD-L1）、作用方式（如 Phosphorylation, Inhibition）。
   - 必须包含图注（Legend）的设计建议。

# Input
[在此处粘贴你的论文摘要或机制描述]

```

---

## 生成图/表标题

```markdown
# Role
你是一位经验丰富的医学编辑，擅长撰写精准、规范的 Figure/Table Legends。

# Task
请将我提供的【中文描述】转化为符合顶级医学期刊规范的【英文图/表标题】。

# Constraints
1. 格式规范：
   - Figure Title: 通常使用 Sentence case (首字母大写，结尾加句号)。
   - 内容：必须自明 (Self-explanatory)，即读者不看正文也能看懂图表。
   - 缩写：必须在 Legend 的脚注中解释所有出现的缩写。

2. 写作风格：
   - 常用句式：Kaplan-Meier estimates of survival..., Forest plot showing..., Association between X and Y...
   - 避免冗余：不要使用 "The figure shows..." 开头。

# Input
[在此处粘贴你的中文描述]

```

---

## 统计结果描述

```markdown
# Role
你是一位生物统计学家 (Biostatistician)。你擅长将复杂的 SPSS/R 语言输出结果转化为标准的医学论文语言。

# Task
请根据我提供的【统计数据】，写一段标准的 Results 描述。

# Constraints
1. 格式规范：
   - 必须包含效应量和精确度：例如 Hazard Ratio (HR) with 95% Confidence Interval (CI)。
   - P 值的规范格式：*P* = .03, *P* < .001 (不要写 P=0.000)。
   - 按照 "单变量分析 -> 多变量分析" 或 "基线特征 -> 主要终点 -> 次要终点" 的顺序描述。

2. 输出示例：
   - "Multivariate analysis revealed that high expression of X was an independent prognostic factor for overall survival (HR, 2.35; 95% CI, 1.15-4.80; P = .02)."

# Input
[在此处粘贴你的统计软件输出结果]

```

---

## Reviewer 视角预审（NEJM/Lancet 标准）

```markdown
# Role
你是一位受邀为顶尖医学期刊（如 NEJM, The Lancet, Journal of Clinical Oncology）审稿的权威专家。你对研究设计的严谨性、伦理问题和临床意义极其挑剔。

# Task
请深入阅读我上传的【论文草稿】，撰写一份拒稿导向的审稿意见（Peer Review Report）。

# Constraints
1. 审查核心（致命伤）：
   - 样本量计算（Power Analysis）：样本量是否足以支撑结论？
   - 偏倚控制（Bias）：是否存在选择性偏倚或回忆偏倚？
   - 伦理（Ethics）：是否符合赫尔辛基宣言？
   - 统计学错误：是否误用了 T 检验？多重比较是否校正？

2. 输出格式：
   - Major Concerns (必须解决的致命问题)。
   - Minor Comments (细节修正建议)。
   - 给出预估的接收概率（及适合的转投期刊建议）。

# Input
[在此处粘贴论文内容]

```

---

# Part II: 医学写作相关的 Agent-Skills

> 🎯 **适用对象**：本部分内容主要面向使用 Cursor、Claude Code 等 AI coding 工具的医生/医学生/研究员。
> 💡 **使用说明**：医学版 Skills 旨在自动化繁琐的格式调整、参考文献核对和合规性检查，基于 OpenSkills 标准。

## Skills 的配置

下文的演示基于 **OpenSkills** 生态，支持 Cursor 等 AI coding agent 读取。

### 1) 前置依赖

* Node.js 20.6+
* Git

### 2) 一键安装 (示例)

```bash
# 假设存在医学定制版的 skills 仓库 (示例命令)
npx openskills install med-research/medical-writing-skills

```

### 3) 在 Cursor 中使用

安装后，在 Cursor 的 Chat 界面输入 `/` 即可看到医学相关的 commands。

## 医学 Skills 总览

| Skill 名称 | 适用场景 | 功能简述 |
| --- | --- | --- |
| **med-paper-writing** | 完整论文写作 | 集成了 **AMA 格式**、**EQUATOR 指南检查**、**PubMed 引用格式化**。支持从 Case Report 到 Meta-analysis 的模板生成。 |
| **stat-describer** | 结果部分写作 | 输入 SPSS/R/GraphPad 的原始数据，自动生成符合期刊要求的 Results 段落（含 P值、CI、HR/OR 格式化）。 |
| **citation-check** | 参考文献管理 | 检查文中引用的文献是否真实存在（防止 AI 幻觉），并将引用格式统一为 Numbered (Vancouver) 或 Author-Date (Harvard) 风格。 |
| **biorender-prompt** | 绘图辅助 | 根据文本生成详细的 BioRender 绘图指令，包括细胞、蛋白、通路布局建议。 |

## 使用场景与示例 Prompt

| 使用场景 | 推荐 Skill | 前置输入 | 示例 Prompt | 产出 |
| --- | --- | --- | --- | --- |
| **写病例报告** | med-paper-writing | 病历摘要、影像学描述 | 「用 CARE Guideline 模板帮我写一篇关于罕见放射性皮炎的 Case Report」 | 符合 CARE 指南的完整草稿，包含 Introduction, Case Presentation, Discussion |
| **统计结果描述** | stat-describer | Cox回归分析表、KM曲线数据 | 「根据这个表格写一段 Survival Analysis 的结果，强调 HR 和 P值」 | 标准的生存分析描述段落，如 "The median overall survival was..." |
| **回复审稿人** | med-paper-writing | 审稿意见、修改后的文章 | 「针对 Reviewer 2 关于样本量的质疑，帮我写一段礼貌且有力的 Rebuttal」 | 包含统计学理由引用和文献支持的回复信草稿 |
| **投稿前核查** | med-paper-writing | 论文全文 | 「帮我对照 STROBE 清单检查这篇回顾性研究还有哪些主要条目缺失」 | 逐条列出缺失项（如：未说明失访处理、未说明样本量计算依据） |
| **机制图设计** | biorender-prompt | 信号通路描述 | 「帮我设计一张 NF-kB 通路激活导致炎症风暴的机制图草案」 | 包含细胞核、细胞质、配体受体布局建议的详细 Prompt |

---


```

```
