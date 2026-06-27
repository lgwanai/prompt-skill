# 提示词模式索引

本文件是所有萃取模式的总索引。每次学习新 Prompt 后必须更新此索引。

---

## 索引

### 结构类模式

> 关于 Prompt 如何组织结构的模式。

- **[角色-任务-约束（RTC）](../references/prompt-patterns.md#模式-1角色-任务-约束rtc)** — 最经典的三段式结构，适用于大多数任务型 Prompt | 标签: #结构 #入门 #通用
- **[分步引导](../references/prompt-patterns.md#模式-2分步引导step-by-step)** — 将复杂任务拆解为有序步骤 | 标签: #结构 #复杂任务 #推理
- **[约束优先](../references/prompt-patterns.md#模式-5约束优先constraints-first)** — 先讲禁区再给任务，适用于高风险场景 | 标签: #结构 #安全 #合规
- **[分块信息注入](../references/prompt-patterns.md#模式-6分块信息注入context-chunking)** — 组织大量背景信息的方法 | 标签: #结构 #长上下文 #组织

### 推理类模式

> 关于如何引导 AI 思考的模式。

- **[思维链触发](../references/prompt-patterns.md#模式-3思维链触发chain-of-thought)** — 引导 AI 先思考再回答 | 标签: #推理 #决策 #数学
- **[Few-Shot 示例驱动](../references/prompt-patterns.md#模式-4few-shot-示例驱动)** — 通过示例来教 AI 行为模式 | 标签: #示例 #推理 #格式控制

### 角色与风格类模式

> 关于如何定义 AI 角色、语气、风格的萃取模式。

- **[角色精准锚定](patterns/role-anchoring.md)** — 立体化定义角色：能力、边界、语气、关系 | 标签: #角色 #入门 #通用 #语气 | 添加日期: 2026-06-23

### 输出控制类模式

> 关于控制 AI 输出格式和质量的模式。

- **[格式模板](../references/prompt-patterns.md#模式-7格式模板template-fill)** — 提供精确输出模板 | 标签: #输出控制 #格式化 #团队协作

### 技巧类模式

> 具体的 Prompt 编写技巧。

- **[正反例对比](../references/prompt-patterns.md#技巧-1正反例对比)** — 同时给出好和不好的示例 | 标签: #技巧 #示例 #校准
- **[渐进式约束](../references/prompt-patterns.md#技巧-2渐进式约束)** — 将约束分层优先级 | 标签: #技巧 #约束 #灵活性
- **[元指令](../references/prompt-patterns.md#技巧-3元指令)** — 在 Prompt 中嵌入自检和澄清指令 | 标签: #技巧 #自检 #健壮性
- **[输出自检](../references/prompt-patterns.md#技巧-4输出自检)** — 要求 AI 在输出后自我检查 | 标签: #技巧 #质量控制 #自检
- **[视角锚定](../references/prompt-patterns.md#技巧-5视角锚定)** — 明确定义 AI 的视角和知识范围 | 标签: #技巧 #角色 #知识边界
- **[困难标记](../references/prompt-patterns.md#技巧-6困难标记)** — 要求 AI 标注不确定的内容 | 标签: #技巧 #反幻觉 #可靠性

---

## 待萃取

> 以下是从实际使用中发现但尚未系统萃取的潜在模式。如果你遇到体现这些模式的优秀 Prompt，请使用学习模式萃取。

- [ ] **多轮对话管理**：如何在 Prompt 中设计多轮交互流程
- [ ] **个性化适配**：如何让 Prompt 根据用户特征调整输出
- [ ] **知识检索增强（RAG 集成）**：如何在 Prompt 中有效利用检索到的文档
- [ ] **工具调用编排**：如何在 Prompt 中设计多工具协同调用的逻辑
- [ ] **安全护栏设计**：如何设计内容安全和合规检查的 Prompt

---

## 更新日志

| 日期 | 更新内容 |
|------|---------|
| 2026-06-23 | 初始创建，录入基础模式库和技巧库 |
