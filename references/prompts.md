# 可复制指令模板

把 `{...}` 替换成你的内容。每次上传论文不超过 5 篇。

## 1. 单篇分诊：审稿专家四问（中文）

```text
你现在是我所在领域的审稿专家。不要复述这篇文章，也不要用“本文研究了……”的方式总结。
请直接回答以下四个问题，每个问题都要给出原文依据（章节 / 图 / 表 / 页）：

1. 作者真正想解决的科学问题是什么？（请区分“研究主题”和“尚未回答清楚的关键问题”）
2. 这篇论文最核心的新增贡献是什么？请剥离常规分析和已有成熟内容，只保留相对既往研究真正向前推进的 1–2 个点。
3. 站在审稿专家的角度，这篇论文最容易被质疑的地方是什么？请重点检查样本量、统计方法、机制验证、研究设计、结论边界。
4. 如果我是这个方向的研究生，这篇论文应该怎么分配阅读时间？哪些章节必须精读，哪些图表一定要看，哪些 methods 值得学习甚至复现，哪些背景介绍和常规分析扫一眼即可。

最后请给出结论：这篇论文对我来说应该“精读 / 选读 / 跳过”，并说明理由。
我的研究方向是：{填写你的课题或研究方向，可不填}

以下是论文全文：
{粘贴论文正文或上传 PDF}
```

## 2. 批量入库：文献矩阵法（中文）

```text
你是一名严谨的文献整理助手。请把下面这 {N} 篇论文（不超过 5 篇）整理成一个文献矩阵，每篇一行，严格使用以下 7 列，不要合并或省略列：

| 编号 | 科学问题 | 核心贡献 | 方法与技术路线 | 数据、样本与实验设置 | 核心结果与证据 | 局限与可质疑点 | 对我的课题的价值与可复用点 |

填写规则：
- “科学问题”要写到“现有研究在哪个关键问题上还没回答清楚”，不要只写研究主题。
- “核心贡献”只保留相对已有研究真正推进的 1–2 点，剥离常规分析。
- “核心结果与证据”中的样本量、P 值、误差、置信区间等数值，只填原文中明确写出的；如果你无法从文字中确认，填“待人工核对”，禁止猜测或估算。
- “局限与可质疑点”和“对我的课题的价值与可复用点”属于你的判断，请在单元格内标注 [判断]。
- 每条尽量标注原文位置（章节 / 图 / 表 / 页）。
- 最后额外输出一列元数据：作者、年份、标题、期刊、DOI。

我的研究方向是：{填写}
下面是论文：
{粘贴第 1 篇} ... {粘贴第 N 篇}
```

## 3. 审稿人挑刺：批判性精读（中文）

```text
请以严格但公正的审稿人身份，对这篇论文做批判性精读，不要复述内容。
1. 列出 3–5 个最致命或最容易被质疑的问题，按严重性排序；每个问题包含：问题本身、原文依据（章节 / 图 / 表 / 页）、为什么是问题、作者是否回应或回避、我该如何验证。
2. 专门检查作者是否在以下方面“美化”了结果：结论超出数据、相关当因果、样本代表性、对照设置、选择性报告、淡化局限、图表与正文不一致、统计前提不成立。
3. 针对每个问题，先给出“如果我是作者会怎么反驳”，再判断这个反驳是否站得住。
4. 最后给出一份我可以在组会或邮件里向作者提问的问题清单。
```

## 4. 核心图表自读任务单（中文）

```text
请不要替我解读图表中的数值，而是帮我生成一份“核心图表自读任务单”。
先识别本文的核心图表（方法逻辑/架构图、主结果表、关键结果图、关键对照），然后对每张图表列出：
- 这张图/表在论证链里承担什么作用；
- 我阅读时必须核对的项目（如样本量 n、P 值、误差条或置信区间定义、坐标轴与单位、对照组、统计检验方法、显著性标记、效应大小）；
- 哪些地方最容易出现“图表支持不了正文结论”的问题；
- 阅读后需要回答的自检问题。
只依据原文结构给出清单，不要猜测任何数值。
```

## 5. 图表入册卡（中文，用户已自读后使用）

```text
我已经自己核对了以下图表，请把我的手写观察整理成规范化的“图表入册卡”，不要补充或猜测我没提供的信息：
图/表编号：{...}
作者想证明什么：{...}
我核对到的关键数值：{样本量、P 值、误差、坐标轴范围等}
与正文结论是否一致：{...}
可复用场景：{写论文参考数据 / PPT 研究背景 / 实验设计参考}
请按以下字段整理：编号｜类型｜作者声称｜已核对事实｜一致性判断｜可复用点｜仍待核对项。
```

## 6. 矩阵检索复用（中文）

```text
我接下来要 {写论文的引言 / 设计实验 / 做 PPT 的研究背景}，主题是 {关键词}。
请从我提供的文献矩阵中检索最相关的文献，输出：
1. 匹配文献列表（按相关度排序）；
2. 每篇的可复用点（方法、数据、结论、图表）；
3. 可直接参考的素材句与原文定位；
4. 引用前需要回原文核对的事项。
不要使用矩阵之外的文献，也不要编造数据。
文献矩阵如下：{粘贴 CSV / Markdown 表格}
```

## 7. English quick prompts

### Single-paper triage

```text
Act as a peer reviewer in my field. Do not summarize the paper. Answer four questions with locations (section/figure/table/page):
1. What is the real scientific question the authors tried to answer (not just the topic)?
2. What is the core novel contribution beyond routine analyses and established methods? Keep only 1–2 points.
3. As a reviewer, where is this paper most vulnerable (sample size, statistics, mechanism validation, study design, boundaries of conclusions)?
4. If I were a graduate student in this area, how should I allocate reading time (must-read sections, must-check figures, methods worth reproducing, skippable background)?
End with: read closely / skim / skip, and why.
```

### Literature matrix (max 5 papers per batch)

```text
Build a literature matrix with one row per paper and exactly these columns:
ID | Scientific question | Core contribution | Methods & technical route | Data, sample & setup | Key results & evidence | Limitations & vulnerabilities | Value/reusability for my project
Rules: use "to verify manually" for any number not explicitly confirmed in the text; mark judgment columns with [judgment]; cite section/figure/table; never invent data.
```

### Reviewer critique

```text
Act as a strict but fair reviewer. List the 3–5 most serious vulnerabilities in order of severity; for each give the textual basis, why it matters, whether the authors addressed it, and how I can verify it. Check for overclaiming, correlation-as-causation, weak controls, selective reporting, understated limitations, and figure-text mismatches. For each point, steelman the authors' rebuttal before judging it.
```

### Figure/table self-reading checklist

```text
Do not interpret numbers from the figures or tables. Instead, produce a self-reading checklist: identify the core figures/tables, explain their role in the argument, and list what I must check myself (n, p-values, error bars/CI definitions, axes/units, controls, statistical tests, significance markers, effect size). Never guess any value.
```
