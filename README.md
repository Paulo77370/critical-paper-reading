# critical-paper-reading

> 科研文献批判性阅读 Skill：把 AI 从“摘要复述机”变成“筛选与判断助手”。
> 审稿专家四问 · 文献矩阵法 · 核心图表自读 · 审稿人挑刺

一个面向科研新手（同样适用于任何需要高效读论文的人）的 AI Agent Skill。它不教 AI 替你读论文，而是约束 AI 只做最该做的事：**筛选、判断、挑刺、沉淀**。

## 它解决什么问题

大多数人用 AI 读论文的方式是“帮我总结这篇文献”。结果往往是：你以为提高了效率，实际上 AI 只是把摘要换了一种说法。读完后你确实知道作者做了什么，但——

- 这篇文章的创新点在哪里？
- 最大的漏洞是什么？
- 对我自己的课题有没有价值？

可能还是答不上来。

这个 Skill 把讲座中两位老师的方法固化成一个可执行的工作流，让 AI 在你读论文的每一步扮演正确角色：

| 阶段 | 你做什么 | AI 做什么 |
|---|---|---|
| 初筛 | 自己读摘要 | 用「审稿专家四问」判断值不值得读、怎么分配阅读时间 |
| 入库 | 提供论文（每批 ≤5 篇） | 用「文献矩阵法」按 7 维整理，沉淀为可检索的文献管理手册 |
| 精读 | 自己看方法架构图和结果表 | 只给“看图任务单”，不替你读数；你核对后再帮你录入图表卡 |
| 批判 | 带着怀疑读作者结论 | 用「审稿人挑刺」找你最该警惕的漏洞和“美化”痕迹 |
| 复用 | 写论文 / 设计实验 / 做 PPT | 从矩阵按关键词检索可复用素材，并提醒回原文核对 |

## 核心理念

- **科研阅读最大的成本不是读不懂，而是读错了。** 高度相关的核心论文花两小时精读都值得；标题相关但研究逻辑完全不同的文章，花 40 分钟也是浪费。所以 AI 的第一件事是筛选和判断，不是总结。
- **摘要自己读。** 作者花最大功夫写的摘要，一定比 AI 总结得好。
- **核心图表自己看。** 方法逻辑架构图展现核心思路和证据链；结果表里的样本量、P 值、误差决定结论是否成立。AI 整理图表比整理文字更容易出错。
- **不要全信作者说的话。** 论文会适当美化、隐藏最大漏洞和关键问题。用审稿人视角和 AI 一起挑刺，练自己的批判性思维。
- **矩阵要沉淀。** 把每篇论文按固定维度整理进一套体系，下次写作、设计实验、做 PPT 直接搜关键词调取。

## 四条红线

1. 不替用户读摘要，不输出“摘要复述式总结”。
2. 一次最多处理 5 篇；超过必须拆批。
3. 核心图表不交给 AI 读数；未确认数值一律标 `待人工核对`。
4. 区分“作者声称”与“证据支持”；每条质疑给原文定位和验证方式，不编造文献或数据。

## 安装

把整个仓库作为一个 Skill 文件夹放入你的 Agent skills 目录即可（保留 `SKILL.md`、`references/`、`assets/` 的结构）：

- Claude Code：`~/.claude/skills/critical-paper-reading/`
- 豆包 / 字节工作区：`workspace/.user_skills/critical-paper-reading/`
- 其他支持 `SKILL.md`（YAML frontmatter + Markdown）的 Agent 框架：放入其 skills 目录，或直接把 `SKILL.md` 作为系统提示/自定义指令加载。

也可以只把 `references/prompts.md` 里的提示词复制到任何对话模型中使用，不依赖 Skill 机制。

## 使用示例

直接对加载了本 Skill 的 Agent 说：

- “帮我读这篇论文，用审稿专家四问判断值不值得精读。” + PDF
- “把这 5 篇论文整理成文献矩阵，重点标出样本量和 P 值需要我核对的地方。”
- “用审稿人视角给这篇文章挑刺，列出最容易被质疑的 5 个问题。”
- “这是我论文的架构图和结果表，给我一份自读任务单，不要替我读数。”
- “我要写引言，主题是三相 T 型三电平逆变器，从我的文献矩阵里找可复用素材。”

完整可复制指令见 [`references/prompts.md`](references/prompts.md)（中文 + English）。

## 仓库结构

```text
critical-paper-reading/
├── SKILL.md                              # Skill 主体：红线、模式路由、五个工作流
├── references/
│   ├── prompts.md                        # 可直接复制的提示词模板（中英）
│   └── literature-matrix.md              # 文献矩阵 7 维定义、填写规范、示意行
├── assets/
│   └── literature-matrix-template.csv    # 文献矩阵 CSV 模板
├── README.md
└── LICENSE
```

## 方法来源与说明

- 本 Skill 整理自用户提供的两段讲座录音转写稿：《科研新手文献阅读与AI工具使用方法辅导讲解》（2026-12-18）与《AI辅助科研论文高效阅读方法讲解》（2026-12-18）。已按原讲座逻辑重新组织、补全可执行步骤与输出规范，未引入原文之外的具体研究数据。
- 原始转写中“文献矩阵法”提到的“7 个方向”具体措辞被截断。本仓库依据同一讲座上下文（科学问题、核心贡献、方法、数据、结果、质疑点、课题价值）重建为 7 个维度，见 [`references/literature-matrix.md`](references/literature-matrix.md)；如你有原始课件，可按原表述调整列名。
- 示意行中的文献数据为虚构示例，仅用于演示填法。

## English Summary

**critical-paper-reading** is an agent skill that turns an LLM from an "abstract paraphraser" into a screening and judgment assistant for academic papers. Instead of summarizing papers for you, the agent works through five modes: (A) a four-question peer-review triage (real scientific question, core contribution, most vulnerable points, reading-time allocation), (B) a 7-dimension literature matrix with a hard limit of 5 papers per batch, (C) a reviewer-style critique that flags overclaiming and hidden weaknesses, (D) a self-reading checklist for core figures/tables where the agent never guesses numbers, and (E) keyword retrieval from your accumulated matrix for writing, experiment design, or slides. Core rule: the human reads abstracts, figures, and tables; the AI screens, questions, structures, and remembers.

## License

[MIT](LICENSE)
