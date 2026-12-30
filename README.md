# roommate-match

一个帮助合租前"把话说在前面"的 AI Agent Skill。
An AI agent skill that helps future roommates talk through the things that usually cause fights — before they sign the lease.

## 为什么做这个 / Why

很多合租矛盾不是从卫生或噪音开始的，而是从边界开始的：说过不要碰的东西被碰了，被指出后对方反过来指责你。同校、同城、同时出发的两个人，也不一定适合住在一起。

Most roommate conflicts don't start with dishes or noise — they start with boundaries. Being classmates, or arriving in the same city at the same time, doesn't make two people good roommates.

这个 skill 不是筛选器，而是一个对话框架：它不替你决定"合不合适"，而是把双方的差异摆到桌面上，帮你们谈清楚，最后写成双方认可的规则。

It isn't a filter. It doesn't tell you whether to live together — it lays out where you differ, helps you agree on the details, and turns the result into rules you both accept.

## 能做什么 / What it does

| 模式 Mode | 说明 Description |
|---|---|
| 1. 我的画像 My profile | 用同一份问卷整理自己的底线和习惯 Clarify your own deal-breakers and habits |
| 2. 生成问卷 Questionnaire | 中英双语问卷，25 题约 10–12 分钟，可加入你自己的问题 Bilingual (Chinese/English), 25 questions, ~10–12 min, with room for your own questions |
| 3. 分析匹配 Match analysis | 红线冲突、边界与相处、软性项三档对比、谈判清单、试谈观察点、可转发给对方的摘要 Red lines, boundaries, three-tier comparison, negotiation list, conversation cues, a shareable summary |
| 4. 合租公约 Flat agreement | 把谈妥的事写成双方确认的中英双语公约 Turn what you agreed into a bilingual flat agreement |

## 设计原则 / Principles

- **红线优先**：任何一条底线冲突都单独标出，不被其他项的良好匹配抵消。 **Red lines first** — a deal-breaker is never averaged away.
- **不打总分**：只分"高度一致 / 需要谈 / 明显差异"三档。 **No overall score** — only three tiers.
- **问行为，不问态度**：不问"你爱干净吗"，而问"做完饭多久洗锅"。 **Ask about behaviour, not attitudes.**
- **双向**：对方也能看到对比，也能提问。 **Two-way** — both people see the comparison and can ask questions.
- **不存储数据**：问卷和回答只在你们两人之间传递。 **Nothing is stored** — answers only pass between the two of you.

## 文件结构 / Structure

```
roommate-match/
├── SKILL.md                    # 指令正文 / skill instructions
├── assets/questionnaire.md     # 双语问卷模板 / bilingual questionnaire
├── references/scoring-rules.md # 匹配规则 / matching rules
└── tests/                      # 模拟回答和预期结果 / mock answers and expected results
```

## 使用 / Usage

把整个文件夹添加到支持 Agent Skills（SKILL.md 格式）的 AI 助手中，然后说"帮我生成一份室友问卷"或粘贴对方的回答即可。
Add the folder to an AI assistant that supports Agent Skills (the SKILL.md format), then say "make me a roommate questionnaire" or paste a candidate's answers.

## 相关项目 / Related

- [overseas-rental-ops](https://github.com/zhuz7-YUAN/overseas-rental-ops)：海外学生找房流程 skill。找到室友之后，可以一起用它找房。 A skill for the student flat-hunting workflow — once you've found a roommate, use it to find a place together.
