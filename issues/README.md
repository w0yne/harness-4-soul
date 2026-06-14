# `issues/` — GitHub Issue 本地镜像 + Workflow

> Author: Claude Code
> 注：本文件说明本仓库怎么用 `issues/` 文件夹，以及它与 GitHub Issues 的协同方式（对应 SOUL Section 11）。这套约定从一个真实项目的 GitHub issue 实践蒸馏而来，是「协同中枢 + 跨队契约」那层治理的成文。

## 这个文件夹是什么

`issues/` 是 GitHub Issues 的**本地镜像**，外加 GitHub 上不保存的内容（主要是 **change history**）。

- **GitHub issue = 协同的 source of truth**：讨论、状态、跨人对齐都在 GitHub 上发生。
- **`issues/<NN>-<slug>.md` = 仓库内的持久镜像**：把每条 issue 同步进仓库，使其 ① 能被 AI 工具在本地直接读到（无需联网查 GitHub），② 随仓库一起 diff / 回溯 / 交接，③ 与 `todos/` `tech/` 互相链接。

**为什么要本地镜像：**
- GitHub issue 本身不记录「这条 issue 何时、因何被改过」——只有一个 `updatedAt` 时间戳。本地文件补上一份**人读的变更流水**。
- 把 issue 纳入版本管理，可随项目一起 diff / 回溯。
- 是 GitHub 不可用 / 离线时的参照。

> 一句话：**GitHub 上跑协同，仓库里留镜像。** 两者通过 issue 编号绑定。

## 文件约定

- 一个 issue 一个文件：`<NN>-<slug>.md`（如 `0001-internal-knowledge-qa-service.md`），`NN` 对齐 GitHub issue number。
- 每个文件两段：
  1. **GitHub Mirror** — front matter（number / title / state / labels / assignees / parent / children / 时间）+ body 原文。这段**应与 GitHub 保持一致**（GitHub 是 source of truth，本地是镜像）。
  2. **Change History** — GitHub 上没有的本地内容。倒序（最新在上），每条 `- YYYY-MM-DDTHH:MM — 改了什么 / 为什么`。
- 时间一律 CST，**精确到分钟**（`date +%Y-%m-%dT%H:%M`，不要用 `date -u`）。

## 人工确认（硬规则）

**任何创建 / 编辑 body / close / reopen / comment / label / assign 等改变 issue 的操作，执行前必须把拟写内容作为草稿给用户确认，通过后才跑 `gh issue ...` 写命令。** 只读操作（`gh issue list` / `view` / `search`）免确认。issue 是被当作 source-of-truth 跟踪的，历史不能未经签字就改——这与 SOUL Section 5（对外可见操作需人类确认）一脉相承。

## 同步规则（本地草稿先行）

更新一条 issue 的标准顺序：

1. **先 `gh issue view` 同步 remote** — 确认本地 Mirror 与 GitHub 当前状态一致（没被别人改过）。
2. **在本地 Mirror 起草**所有拟改动（state / labels / TODO 勾选 / Related PRs / Change History），作为给用户 review 的草稿。
3. **用户 review 通过。**
4. **才跑 `gh issue ...` 写命令**落 GitHub，并在 Change History 追加一条。

本地是草稿 / 讨论场，GitHub 是 source of truth；**先想清楚、本地定稿，再落 GitHub**。关系（parent/children = sub-issue）以 GitHub 原生 sub-issue 为准，front matter 里冗余记录便于本地查看。

## 类型与 label 体系

| label | 用途 |
|-------|------|
| `tracker` | 进度总表 issue（长期 open） |
| `task` | 一项可交付工作的 task issue；**对应的 PR 也打 `task`** |
| `in-progress` | 进行中状态标（可选） |
| `done` | 已完成的 task issue（close 时打） |

标题前缀：tracker 用 `[TRACKER]`、task 用 `[TASK]`（**前缀全大写**）。

## 三层结构：Tracker → Task(sub-issue) → PR

```
[TRACKER] issue           ← 长期 open；body 是进度表（每行一个 task + 开始日期 + 状态 + 指向 task issue 的超链接）
  └─ sub-issue: [TASK]     ← GitHub 原生 sub-issue；body = Goal + 粗颗粒 TODO checklist + "## Related PRs"
        ↔ PR               ← 实现该 task 的 PR；PR body 写 "Related to #<task>"
```

- **Tracker issue**：进度总表。表格列 = `Task | Start | Status | Issue`；Issue 列用带完整 title 的超链接；Status 用图例 `✅ done · 🟡 in progress · ⬜ not started · ⏸ blocked`。**只列已开始/已做的 task，不写规划中的**。body 顶部一句话说明 + 图例即可，**技术细节不进 tracker**。
- **Task issue**：`## Goal`（需求目标，2-4 句）+ `## TODO`（粗颗粒 checklist，6-9 条；**技术 detail 永远只进 PR，不进 issue**）+ `## Related PRs`（可累加多个 PR）。
- **PR**：body 末尾 `Related to #<task>`；PR 同样 assign 给作者 + 打 `task` label。

**Tracker tree 覆盖原则（硬规则）**：tracker 的 sub-issue tree **必须覆盖所有工作型 issue，不能遗漏**。归属规则：
- issue 落在**某个现有 issue 的 scope 内** → 挂为**那个 issue 的 sub-issue**。
- issue **不属于任何现有 scope**（无父 task）→ **直接挂 tracker** 作为其 sub-issue。
- **例外（meta 工件不纳入）**：issue 模板等非工作项不挂进 tree——否则计数会多一个永不「完成」的项。

## Sub-issue（GitHub 原生）与进度计数

- 挂 sub-issue 用 REST API：`POST repos/<owner>/<repo>/issues/<parent>/sub_issues`，字段 **`sub_issue_id` 必须是子 issue 的 database id（整数）**，不是 issue number。取 id：`gh api repos/<R>/issues/<N> --jq .id`。用 `gh api -F`（数字字段），不要用 `-f`（当字符串传 → 422）。
- **PR 不能作为 sub-issue**（API 报 422）。PR 与 task 的关联只能靠引用（见下），不能挂成 sub-issue。
- **Tracker 进度计数（`completed/total`）= 已 close 的 sub-issue 数 / 总 sub-issue 数**。所以 task 完成必须 close，否则进度条永远不动。计数有几秒缓存延迟。

## Close 策略

- **Task issue**：完成即 close——先加一句简短 close comment，再 `gh issue close <N> --comment "..."`（reason 自动 `completed`）。这是 tracker 进度条前进的前提。
- **Tracker issue**：**保持 open**，与项目同寿。
- **PR**：正常 merge / close。

## PR ↔ Issue 引用的方向性（易踩坑）

GitHub 的 cross-reference 提示**出现在「被提到」的一方页面**：

- task issue 的 `## Related PRs` 里写 `#<PR>` → 提示落在 **PR 页面**。
- PR body 里写 `Related to #<task>` → 提示落在 **task issue 页面**。
- **要两侧都显示，就两侧都写。**
- **不要用 `Closes/Fixes/Resolves`**：task issue 手动 close，不让 PR merge 自动关；用中性的 `Related to`。

## 当前 issue 一览

| 文件 | # | 类型 | 状态 |
|------|---|------|------|
| [`0001-internal-knowledge-qa-service.md`](0001-internal-knowledge-qa-service.md) | 1 | proposal | open |
