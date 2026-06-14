# AWS AgentCore + Bedrock + Strands — 内部知识问答服务可行性研究

> Author: Claude Code
> CST: 2026-06-14T16-00
> 注：本文是 `tech/` 时间戳文档的**样例**（展示一篇调查/选型笔记长什么样，对应 SOUL Section 8）。它回应 `issues/0001-internal-knowledge-qa-service.md`（GitHub #1）提出的需求，是「下一步任务」的技术选型；研究结论用于排进 `todos/TODO-2026-06-14T17-30.md`。
> 用途：评估「把 issue #1 提议的内部知识问答服务、部署在 AWS」这条线的技术栈可行性。本文是一次并行 research（AgentCore / Bedrock / Strands / 发布形态 四路 + 综合，引多处 AWS 官方文档/博客）的留档。

---

## 0. 需求约束（来自 issue #1）

- 私有源 = 该服务要问答的一份内部知识库（治理文档、方法论、决策记录之类），含可标识的私有信息——本研究用它作为「待保护语料」的示例。
- **目标**：让内部 team 通过一个服务**问答**这套知识，而不是把仓库直接给他们。
- **硬约束**：(1) 出口脱敏——答案去掉私有可标识信息；(2) 范围围栏——拒绝整段 dump / 逐字背原文，只答方法论问题；(3) 私有源内容永不离开服务端；(4) 部署在 AWS。
- 形态在评估：**MCP server**（内部同事在自己的 AI 工具里挂载，client LLM 生成）vs **网站**（自包含 chat UI，服务端跑 LLM 生成）。

---

## 1. Q1 —— 这套栈能做到吗？

**结论：能 —— 带一个诚实的限定。** 三个组件干净覆盖了「托管 + agent 循环 + PII 类脱敏 + 话题类围栏」。限定项：**最难的脱敏目标（领域专有名词、自由文本里的各类标识符 token）通用 ML PII 检测器抓不住**——必须靠自己写、自己测的**确定性 regex / denylist**，而且至少放两处。所以是「平台层面能做到，但定制标记的脱敏是你的代码，不是托管 feature」。

### 各组件分工（无重叠）

| 关注点 | 归属 | 怎么做 |
|---|---|---|
| **谁托管** | **AgentCore Runtime** | 每 session 隔离 microVM、HTTPS 端点、serverless scale-to-zero、VPC/PrivateLink 使私有内容留在账户内。可托管完整 agent（HTTP `/invocations`）**或** 原生 MCP server（`--protocol MCP`，`:8000/mcp`）。 |
| **谁喂知识** | **全文直接进 context（数据量小）/ Bedrock Knowledge Base（数据量大）** | 知识库不大时直接把全文塞进 system prompt，省掉向量化整层；大才上 KB（S3 ingest → chunk/embed/index → Retrieve）。 |
| **谁是 agent 循环** | **Strands SDK** | model + system prompt + 锁死的工具集。跑 plan→retrieve→synthesize 循环。部署到 AgentCore Runtime。**这步把生成 LLM 放在你服务端**——可保证脱敏的前提。 |
| **谁做 guardrail** | **Bedrock Guardrails**（+ 你自己的代码） | Sensitive Info Filter（PII MASK）、**自定义 REGEX** 实体（路径/hash/自定义 token）、Denied Topics（反 dump）、Word filters（精确名词——**免费**）、Contextual Grounding。通过 Strands `BedrockModel(guardrail_id=...)` 挂载，或独立调 `ApplyGuardrail`。 |

### 不适配 / 不成熟 —— 风险清单

- **定制标记脱敏不是自动的。** PII filter 是概率性、纯文本的，抓不住领域专有代号、各类结构化标识符 token，除非加显式 regex/word filter。**必须双保险**：(a) 入口/源头就脱敏；(b) 出口再做一遍确定性 regex。别只信 ML filter。
- **日志会泄漏。** Bedrock 模型调用日志 + Guardrail trace 的 `match` 字段**按设计存原始未脱敏文本**。必须关闭 verbose prompt 日志，或对 CloudWatch Logs 启用 data protection。
- **Contextual Grounding 有已知缺口**：官方文档说「对话式 QA / Chatbot 不支持」，且单次 grounding source 上限 10 万字符。可用但不能当 chat UI 的硬兜底。
- **成熟度**：AgentCore 2025-10-13 GA；部分能力仍 Preview；工具链有变动（`@aws/agentcore` CLI 已取代旧的 starter toolkit，很多教程已过时）。
- **AgentCore Memory ≠ 文档存储**。它只是对话上下文；私有语料应另放。

---

## 2. Q2 —— MCP server vs 网站，选哪个形态？

**一套 AWS 后端能同时服务两种形态——不是二选一。** 把 Strands 检索+回答 agent **建一次**作为共享核心模块，Guardrail 挂在它**内部**。注意：一个 AgentCore Runtime 固定**一种协议 + 一种入站鉴权模式**，所以「一套后端」是指**一个共享核心 + 两个薄部署**，不是字面上同一个端点。

| 维度 | MCP server（形态 1） | 网站（形态 2） |
|---|---|---|
| **LLM 在哪跑** | 同事自己的 AI 工具 | **你的**服务端（Bedrock） |
| **脱敏保证** | **弱** —— 只能管返回的 substrate，管不住 client LLM 怎么重新措辞，用户还能 prompt-inject「逐字粘贴工具输出」 | **强** —— 答案在你服务端生成+渲染，Guardrail OUTPUT filter 是用户前的最后一跳，可强制 + 可审计 |
| **反 dump 可执行性** | 弱，除非只吐预先摘要、预先脱敏、限长的片段 | 强 —— system prompt + Denied Topics + `BeforeToolCallEvent` hook 限制返回的 chunk 数 |
| **受众触达** | 只有跑 MCP 工具、愿意改 config + 管 token 的同事 | **任何有浏览器 + SSO 的人**——最广，零工具门槛 |
| **LLM 成本** | 便宜（同事的订阅付生成费） | 我们付 Bedrock token |
| **构建工作量** | 低（无前端） | 高（chat UI、API Gateway、CORS、会话状态） |

- **哪个能保证脱敏：网站。** 出口脱敏 + 反 dump 只有在**你控制生成步骤**时才成立。
- **哪个触达最广：网站。** 浏览器 + SSO 对非开发同事 > MCP 改 config + bearer token。

---

## 3. 推荐架构（提案）

**首选交付物：托管网站（形态 2）。** 绑定约束（保证出口脱敏 + 反 dump + 触达非开发同事）都指向同一个方向。可选：把**同一个后端**也暴露成 MCP server 给开发者子集——但只返回严格 substrate-only / 预脱敏 / 限长的内容。

**Guardrail 放哪 —— 纵深防御，三层（刻意冗余）：**
1. **入口层**：在内容进知识源前就脱掉原始可标识信息。（没被索引/注入，就不可能泄漏。）
2. **检索/工具层**：Strands hook 限返回 chunk 数（反 dump 结构化）+ Denied Topics 拒答非方法论问题。
3. **出口层**：Bedrock Guardrail OUTPUT 方向（PII MASK + 自定义 regex + word filter）作为可强制的最后一跳，**外加你自己的确定性 regex pass**。

**鉴权**：Cognito 同时管 web 登录和（若加）MCP runtime 的 JWT 入站鉴权。两种形态下**私有内容都留在服务端**，只有脱敏后的答案离开。

---

## 4. 动手前必须先验证的关键不确定项

1. **自定义 regex 的查准/查全**：针对真实文档里的路径和 hash。Guardrails regex **不支持 lookaround**；测假阴性（泄漏）和假阳性（过度遮蔽）。这是「保证」的最大单点风险。
2. **日志脱敏**：确认能关闭 verbose 模型调用日志，或对 CloudWatch Logs 启用 data protection。
3. **知识注入方式**：数据量小则全文直接进 context（省掉 KB/向量库整层）；数据量大才上 KB。
4. **Region + 模型固定**：较新的模型需要跨区 inference-profile ARN，且不在每个 region 都有。
5. **成本模型**：网站路线是多计费项（Runtime 按秒 + Bedrock token + Guardrails 按单元 + CloudWatch）。按预期查询量先估一遍。

---

## 5. 结论 → 下一步

可行，推荐先做**网站形态**（脱敏可保证 + 触达最广），共享核心可同时暴露 MCP。据此排进 worklist：见 `todos/TODO-2026-06-14T17-30.md` P0（closes #1）。

## 指向（不重复，只链接）

- 需求来源 → `issues/0001-internal-knowledge-qa-service.md`（GitHub #1）
- 落地 worklist → `todos/TODO-2026-06-14T17-30.md`

---

## Change Log

| Time (CST) | Author | Change |
|------------|--------|--------|
| 2026-06-14T16-00 | Claude Code | 初稿：回应 issue #1，并行 research（AgentCore/Bedrock/Strands/MCP-vs-网站 4 路 + 综合）的留档，给出「先做网站形态」的选型结论。 |
