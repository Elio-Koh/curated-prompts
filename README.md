# Curated Prompts

个人原创与精选优质 AI Prompts 聚合库，按主题分类沉淀，兼顾人类阅读检索与程序化调用（`prompts.json`）。

## 分类总览

当前共收录 **36** 条 Prompt：

| 分类 | 目录 | 数量 | 说明 |
| --- | --- | ---: | --- |
| [学习](#学习) | `prompts/learn/` | 6 | 拓展认知边界、交互式辅导、情景模拟与深度研究 |
| [思辨](#思辨) | `prompts/think/` | 9 | 批判性思考、创意发散、决策推演与多视角分析 |
| [认识自己](#认识自己) | `prompts/self/` | 3 | 天赋挖掘、人生设计与自我探索 |
| [Coding](#coding) | `prompts/coding/` | 13 | AI 编程协作、工程质量、调试与性能优化 |
| [写作与翻译](#写作与翻译) | `prompts/writing/` | 3 | 去 AI 味润色编辑与高质量本地化精翻 |
| [信息提炼](#信息提炼) | `prompts/research/` | 1 | 播客、长访谈与高密度资料的结构化提炼 |
| [元提示词](#元提示词) | `prompts/meta/` | 1 | 用于生成、重构与优化其他 Prompt 的提示词工程模板 |

- **结构化索引**：[prompts.json](prompts.json)（与全部 Markdown 文件保持 1:1 同步，方便脚本、Agent 或工作流直接读取）

---

## 提示词索引

### 学习

| 标题 | 简介 / 关键词 | 类型 | 作者与出处 |
| --- | --- | --- | --- |
| [打破认知盲区](prompts/learn/blind-spots.md) | 每天讲一个你没听过、但学得会的知识 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/blind-spots) · [原文](https://mp.weixin.qq.com/s/afNjkHJ3AQbKXQ2EzngMvw) |
| [双层解释法](prompts/learn/explain-twice.md) | 先用大白话讲一遍，再用专业的话讲一遍 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/explain-twice) · [原文](https://mp.weixin.qq.com/s/NAdhdFrUq9-BKelqzqpwBQ) |
| [反向拆解](prompts/learn/reverse-engineer.md) | 看到做得好的东西，拆开看它好在哪 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/reverse-engineer) · [原文](https://mp.weixin.qq.com/s/NAdhdFrUq9-BKelqzqpwBQ) |
| [横纵分析法](prompts/learn/deep-research.md) | 半小时弄懂一家公司、一个行业或一项技术 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/deep-research) · [原文](https://mp.weixin.qq.com/s/NAdhdFrUq9-BKelqzqpwBQ) |
| [AI 交互式苏格拉底导师（Updated Tutoring Prompt）](prompts/learn/mollick-ai-tutor.md) | 沃顿商学院经典教学提示词：先逐题摸底，再以启发式提问与类比引导学习者自己建构知识，绝不直接代答 | 精选 | Lilach Mollick & Ethan Mollick (Wharton) · [More Useful Things](https://www.moreusefulthings.com/student-exercises) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [交互式情景模拟与角色扮演生成器（Simulation Creator）](prompts/learn/mollick-simulation-creator.md) | 引导你定制谈判、招聘、路演等高难度情景模拟（AI Game Master），6 轮实战后退出角色给出专业复盘反馈 | 精选 | Lilach Mollick & Ethan Mollick (Wharton) · [More Useful Things](https://www.moreusefulthings.com/instructor-prompts) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

### 思辨

| 标题 | 简介 / 关键词 | 类型 | 作者与出处 |
| --- | --- | --- | --- |
| [苏格拉底式提问](prompts/think/socratic-questions.md) | 最多问你六个问题，帮你找到真正想问的那个 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/socratic-questions) · [原文](https://mp.weixin.qq.com/s/NAdhdFrUq9-BKelqzqpwBQ) |
| [双向钢人论证](prompts/think/steelman.md) | 纠结的时候，把两边的理由都说到最强 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/steelman) · [原文](https://mp.weixin.qq.com/s/NAdhdFrUq9-BKelqzqpwBQ) |
| [第一性原理](prompts/think/first-principles.md) | 拆回最基本的事实，重新推一条路出来 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/first-principles) · [原文](https://mp.weixin.qq.com/s/NAdhdFrUq9-BKelqzqpwBQ) |
| [专家会诊](prompts/think/expert-panel.md) | 找三个互补的专业视角，让它们互相挑毛病 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/expert-panel) · [原文](https://mp.weixin.qq.com/s/NAdhdFrUq9-BKelqzqpwBQ) |
| [跨领域借解](prompts/think/borrow-solutions.md) | 去别的行业，找早就解决过这类问题的办法 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/borrow-solutions) · [原文](https://mp.weixin.qq.com/s/NAdhdFrUq9-BKelqzqpwBQ) |
| [用最小实验替代空想](prompts/think/smallest-experiment.md) | 设计一个七天能做完的小试验，看结果再决定 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/smallest-experiment) · [原文](https://mp.weixin.qq.com/s/NAdhdFrUq9-BKelqzqpwBQ) |
| [和 AI 辩论](prompts/think/debate.md) | 让它用尽办法证明你是错的，把你的观点补牢 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/debate) · [原文](https://mp.weixin.qq.com/s/a_-EMSjN0ldsrKCIk6nxuQ) |
| [预演失败](prompts/think/premortem.md) | 假设项目已经搞砸了，提前写一篇复盘 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/premortem) · [原文](https://mp.weixin.qq.com/s/a_-EMSjN0ldsrKCIk6nxuQ) |
| [突破均值思维的创意发散法（Prompting Diverse Ideas）](prompts/think/prompting-diverse-ideas.md) | 沃顿商学院创意方差实验提示词：强制先生成 100 个短标题→逐条审查去重并改写得更大胆差异化→展开描述 | 精选 | Lennart Meincke, Ethan Mollick & Christian Terwiesch (Wharton) · [More Useful Things](https://www.moreusefulthings.com/other-prompts) |

### 认识自己

| 标题 | 简介 / 关键词 | 类型 | 作者与出处 |
| --- | --- | --- | --- |
| [挖掘隐藏天赋](prompts/self/hidden-talents.md) | 聊半小时，拿到一份你的天赋使用说明书 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/hidden-talents) · [原文](https://mp.weixin.qq.com/s/NAdhdFrUq9-BKelqzqpwBQ) |
| [人生设计术](prompts/self/life-design.md) | 看清现在的处境，推演三个完全不同的五年 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/life-design) · [原文](https://mp.weixin.qq.com/s/NAdhdFrUq9-BKelqzqpwBQ) |
| [设计人生的意义](prompts/self/meaning-of-life.md) | 从最近一周的小事里，找出被忽略的意义 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/meaning-of-life) · [原文](https://mp.weixin.qq.com/s/d-MoIMsMdxtR9qw3dn-8sg) |

### Coding

| 标题 | 简介 / 关键词 | 类型 | 作者与出处 |
| --- | --- | --- | --- |
| [找到根因再修](prompts/coding/fix-the-root-cause.md) | bug / 报错 / 修bug / 修复 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/fix-the-root-cause) · [原文](https://mp.weixin.qq.com/s/SD5q9kVK5gXyTHVQjNPnoA) |
| [先对齐喜好，再出三版](prompts/coding/three-versions.md) | 方案 / 喜好 / 审美 / 提问 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/three-versions) · [原文](https://mp.weixin.qq.com/s/SD5q9kVK5gXyTHVQjNPnoA) |
| [别默认我的问题是对的](prompts/coding/question-my-question.md) | 先让它看看你有没有问错，再动手解决 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/question-my-question) · [原文](https://mp.weixin.qq.com/s/SD5q9kVK5gXyTHVQjNPnoA) |
| [推演二阶、三阶影响](prompts/coding/second-order.md) | 改之前往后多想两步，看会不会牵连别处 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/second-order) · [原文](https://mp.weixin.qq.com/s/SD5q9kVK5gXyTHVQjNPnoA) |
| [去别的领域找最优解](prompts/coding/other-fields.md) | 类比 / 创意 / 跨界 / 灵感 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/other-fields) · [原文](https://mp.weixin.qq.com/s/SD5q9kVK5gXyTHVQjNPnoA) |
| [先假设方案是错的](prompts/coding/assume-its-wrong.md) | 让它站到反对者那边，先把自己的方案推翻一遍 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/assume-its-wrong) · [原文](https://mp.weixin.qq.com/s/SD5q9kVK5gXyTHVQjNPnoA) |
| [清掉历史包袱](prompts/coding/legacy-baggage.md) | 翻一遍 Git 历史，找出哪些老设计现在能放心删 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/legacy-baggage) · [原文](https://mp.weixin.qq.com/s/SD5q9kVK5gXyTHVQjNPnoA) |
| [假设明天有人接手](prompts/coding/next-engineer.md) | 找出新人看不懂的代码，给一份简化方案 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/next-engineer) · [原文](https://mp.weixin.qq.com/s/SD5q9kVK5gXyTHVQjNPnoA) |
| [找出最慢的 PR](prompts/coding/slowest-prs.md) | 性能 / 卡顿 / 变慢 / 提速 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/slowest-prs) · [原文](https://mp.weixin.qq.com/s/SD5q9kVK5gXyTHVQjNPnoA) |
| [同样的坑不踩第二遍](prompts/coding/same-mistake-once.md) | 复盘最近的 Bug 和返工，把根因写进规则 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/same-mistake-once) · [原文](https://mp.weixin.qq.com/s/SD5q9kVK5gXyTHVQjNPnoA) |
| [复杂留给系统，别留给用户](prompts/coding/complexity-is-ours.md) | 拿八条体验原则，把整个项目审一遍 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/complexity-is-ours) |
| [动效做到苹果那种丝滑](prompts/coding/apple-smooth-motion.md) | 界面上每一处变化都过一遍，审完直接改 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/apple-smooth-motion) |
| [把一切优化 100 倍](prompts/coding/100x.md) | 不满足于快一点点，逼它跳出现有做法重新想 | 精选 | 卡兹克 · [AIHOT](https://aihot.news/prompts/100x) · [原文](https://mp.weixin.qq.com/s/1Ba9eTDe6_FeLZMoarSNqQ) |

### 写作与翻译

| 标题 | 简介 / 关键词 | 类型 | 作者与出处 |
| --- | --- | --- | --- |
| [Humanizer-zh（中文去 AI 味写作编辑）](prompts/writing/humanizer-zh.md) | 系统识别并清除中文文章中的空话、模板化句式与 AI 写作痕迹，保留事实与作者声音 | 精选 | 归藏 (op7418) / 基于 blader/humanizer · [GitHub](https://github.com/op7418/Humanizer-zh/blob/main/SKILL.md) · [仓库](https://github.com/op7418/Humanizer-zh) · `MIT` |
| [Humanizer（英文去 AI 味写作编辑）](prompts/writing/humanizer-en.md) | Rewrite AI-sounding English prose so it reads naturally like the human writer without altering meaning | 精选 | Siqi Chen (blader) · [GitHub](https://github.com/blader/humanizer/blob/main/SKILL.md) · [仓库](https://github.com/blader/humanizer) · `MIT` |
| [宝玉精翻工作流（分析→初译→审校→修订→润色）](prompts/writing/baoyu-translate.md) | 通过内容分析、术语统一、初译、批判性审校与母语级润色，彻底消除机翻感 | 精选 | 宝玉 (JimLiu / @dotey) · [GitHub](https://github.com/JimLiu/baoyu-skills/tree/main/skills/baoyu-translate) · [仓库](https://github.com/JimLiu/baoyu-skills) · `MIT` |

### 信息提炼

| 标题 | 简介 / 关键词 | 类型 | 作者与出处 |
| --- | --- | --- | --- |
| [宝玉播客与长访谈读者视角提炼](prompts/research/baoyu-podcast-summary.md) | 以读者视角客观提炼播客、长访谈与会议记录中的核心洞见，保留说话人归属且不擅自脑补 | 精选 | 宝玉 (JimLiu / @dotey) · [GitHub](https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-podcast-summary/SKILL.md) · [仓库](https://github.com/JimLiu/baoyu-skills) · `MIT` |

### 元提示词

| 标题 | 简介 / 关键词 | 类型 | 作者与出处 |
| --- | --- | --- | --- |
| [Anthropic 官方 Meta-Prompt（提示词生成器与优化器）](prompts/meta/anthropic-metaprompt.md) | 输入一句任务目标与可选变量名，自动套用 XML 结构、长输入前置、先论证后打分等最佳实践生成生产级 Prompt 模板 | 精选 | Anthropic (Claude Cookbooks) · [GitHub](https://github.com/anthropics/claude-cookbooks/blob/main/misc/metaprompt.ipynb) · [仓库](https://github.com/anthropics/claude-cookbooks) · `MIT` |

---

## 目录结构与字段规范

```text
curated-prompts/
├── README.md                  # 总索引与使用说明
├── prompts.json               # 全量结构化数据（便于程序/Agent 调用）
└── prompts/
    ├── learn/                 # 学习与交互式辅导 / 情景模拟
    ├── think/                 # 思辨、创意发散与决策推演
    ├── self/                  # 认识自己与人生设计
    ├── coding/                # AI 编程与工程协作
    ├── writing/               # 去 AI 味写作润色与本地化精翻
    ├── research/              # 播客、长访谈与高密度信息提炼
    └── meta/                  # 元提示词与提示词工程模板
```

每条提示词均使用统一的 YAML Frontmatter 区分原创与外部精选来源，便于长期扩充：

- `origin`：`original`（个人原创）或 `curated`（精选收录）
- `author`：作者或整理者署名
- `license`：原始协议（如 `MIT`、`CC BY 4.0` 等，无开源协议条目明确标注）
- `source_site` / `source_url`：收录来源站点与页面链接（原创可省略）
- `article_title` / `article_date` / `article_url`：原始出处文章 / 仓库 / 协议链接（如有）
- `keywords`：检索关键词列表

## 出处与版权说明

- 本仓库定位为**个人原创 + 精选公开提示词**的学习归档与检索索引库，不统一附加覆盖性开源协议；各第三方条目沿用其原始署名与许可协议：
  - **AIHOT · 卡兹克的 Prompt 合集**（28 条，来源：[aihot.news/prompts](https://aihot.news/prompts)）：版权归原作者卡兹克及原始出处作者所有，仅作学习整理与索引。
  - **Humanizer-zh / Humanizer / baoyu-skills / Anthropic Claude Cookbooks**（5 条，来源：[op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh)、[blader/humanizer](https://github.com/blader/humanizer)、[JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills)、[anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks)）：均基于 **MIT License** 开源，保留原作者署名与仓库链接。
  - **More Useful Things**（Wharton，Lilach Mollick & Ethan Mollick）：`Updated Tutoring Prompt` 与 `Simulation Creator` 遵循 **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)** 协议收录；`Prompting Diverse Ideas` 来自论文实验示例（来源页明确标示非 CC 协议，版权归原作者所有）。
- 如任意原作者不希望被收录，请提交 Issue 或联系删除。
