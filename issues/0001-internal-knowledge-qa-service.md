# #1 [TASK] 给团队建一个「能问」的内部知识问答服务

> 注：本文是 `issues/` 的**样例**（展示一条 GitHub issue 的本地镜像长什么样，对应 SOUL Section 11 + 本目录 README 的 workflow）。它是本仓库样例时间线里的「需求」环节。

<!-- ===== GitHub Mirror（与 GitHub 保持一致；GitHub 为 source of truth） ===== -->

- **number**: #1
- **state**: OPEN (in-progress)
- **labels**: task, in-progress
- **assignees**: （作者本人）
- **parent**: —（暂无 tracker；样例仓库目前只有这一条 issue）
- **related PR**: —
- **url**: （样例，未指向真实 repo）
- **created**: 2026-06-14T10:30 (CST) · **updated**: 2026-06-14T16:00 (CST) · **closed**: —

---

## Body

## Goal

给内部团队建一个**内部知识问答服务**：把这套 SOUL 方法论做成一个「能问」的入口，而不是把整个仓库丢给人自己读。回答「我该怎么搭自己的 SOUL?」「这条规则为什么这么定?」「跨工具注入怎么配?」之类的问题，答案 grounded 在治理文档上。需求来自奠基 session 末尾的团队反馈：方法论散落多份文档，新人上手要翻很多文件。

## TODO

- [ ] 选型 / 可行性研究（AgentCore + Bedrock + Strands，MCP vs 网站）
- [ ] 确定知识注入方式（数据量小 → 全文进 context，不上向量库）
- [ ] 设计三层 guardrail（入口脱敏 + 检索层反 dump + 出口 PII/regex）
- [ ] 搭共享核心 agent + 出口脱敏
- [ ] 托管 + 鉴权（仅内部团队可访问）
- [ ] 验收（出口脱敏 + 反 dump 各跑一组对抗测试）

## Related PRs

- （尚无）

---

## Change History
<!-- GitHub 上没有的本地内容。倒序，最新在上。时间 CST。 -->

- 2026-06-14T16:00 — **可行性研究完成，结论「先做网站形态」。** 选型详见 `tech/2026-06-14T16-00-aws-agentcore-bedrock-strands-feasibility.md`；据此排进 worklist `todos/TODO-2026-06-14T17-30.md`（P0）。state 维持 open(in-progress)。
- 2026-06-14T10:30 — **issue 创建。** 需求来源 = `handoff/2026-06-13T18-00-handoff.md` 末尾「团队反馈知识碎片化」。label `task`+`in-progress`。

## 指向（不重复，只链接）

- 需求来源 → `handoff/2026-06-13T18-00-handoff.md`
- 技术选型 → `tech/2026-06-14T16-00-aws-agentcore-bedrock-strands-feasibility.md`
- 落地 worklist → `todos/TODO-2026-06-14T17-30.md`
