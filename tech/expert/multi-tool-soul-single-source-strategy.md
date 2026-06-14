# 多工具下 SOUL 单一真源的生效策略

> Author: Claude Code（融合 Kiro 的 steering 实测文档）
> 注：本文是 `tech/expert/` 的**样例**之一（展示一篇实测沉淀的 expert doc 长什么样，对应 SOUL Section 8.1）。结论本身是通用技术事实，可直接参考。

本文记录如何让仓库根目录的一份 `SOUL.md`（宪法、单一真源）在 **Claude Code / Codex / Kiro** 三个 AI 工具里都稳定生效，以及背后的取舍。关键洞察：**一个 `AGENTS.md` 软链同时喂饱 Codex 和 Kiro**，只有 Claude Code 因 `CLAUDE.md` 不被 Kiro 默认加载而单独走 `@import`。

> 适用范围：基于各工具当前版本的实测/机制行为。工具升级可能改变结论——若日后观察到与本文矛盾的行为，按 SOUL「Update prompting」规则提示更新本文。Kiro 部分基于某一具体 IDE 版本实测（CLI 与 IDE 行为不一致，见附录）。

## 背景目标

- 历史原因：使用多个 AI 工具，每个工具的规则入口文件名不同，于是把规则抽到一份独立的 `SOUL.md`，各工具入口再去指向它。
- 核心约束（来自 SOUL「Single Source of Truth」）：`SOUL.md` 是**唯一真源**，开头必须是 `# SOUL`、无 front-matter，**别处不放副本**。
- 目标：三个工具在 session 启动时都能稳定拿到 SOUL 全文并遵守，同时不破坏单一真源设计。

## 各工具入口与机制

| 工具 | 规则入口文件 | 生效机制 | 采用方案 |
|------|------------|---------|---------|
| Claude Code | `CLAUDE.md` | ✅ 原生 `@file` import（递归内联） | `CLAUDE.md` 内写 `@SOUL.md` |
| Codex | `AGENTS.md` | 原样文本注入，跟随 symlink | `AGENTS.md` **symlink → `SOUL.md`** |
| Kiro (IDE) | `AGENTS.md`（根目录约定名） | ✅ 默认加载 + **跟随 symlink**，硬注入 | 复用同一个 `AGENTS.md` **symlink → `SOUL.md`** |

**收敛点**：Codex 和 Kiro 实际共用同一个 `AGENTS.md` 软链——一处配置，两个工具都拿到 SOUL 全文。三工具并非「各走各路」，而是 `CLAUDE.md`（仅 Claude Code 吃）+ `AGENTS.md`（Codex + Kiro 共吃）两条路径覆盖。

## 关键决策与理由

### 1. Claude Code —— 保持 `@SOUL.md` import，不要改成 symlink

- `CLAUDE.md` 里写 `@SOUL.md`，Claude Code 加载时**递归内联** SOUL 全文，效果等价于把 SOUL 全文粘进 CLAUDE.md。
- **不改 symlink 的原因**：import 严格强于 symlink。symlink 会让 `CLAUDE.md` **等于** SOUL，无法再追加 Claude-Code-专属指令；而 `@import` 允许在 `@SOUL.md` 之外继续写 CC 专属内容。保留 import = 保留未来扩展能力。
- **为何 Claude Code 不能像 Kiro 那样靠 `AGENTS.md`**：实测 Kiro 默认只加载根目录 `AGENTS.md`、**不加载 `CLAUDE.md`**；反过来 Claude Code 的入口是 `CLAUDE.md`。两者入口文件名不同，故 Claude Code 必须独立用 `CLAUDE.md` + `@import`。
- **优先级澄清**：`CLAUDE.md` 与被 import 的 `SOUL.md` 是**平级拼接**，加载顺序 ≠ 优先级。「SOUL 优先级最高」靠的是 SOUL 正文里那句 constitution 声明（语义层），不依赖任何工具的加载机制。这也是跨工具唯一可靠的优先级保证手段。

### 2. Codex + Kiro —— 共用 `AGENTS.md` symlink 到 `SOUL.md`

- **Codex**：不支持 import，读 `AGENTS.md` 时把内容原样当指令吃进去。若 `AGENTS.md` 内容只有一行纯文本 `SOUL.md`（既不是 import 也不展开），等于 Codex **完全没有规则**——SOUL 对它不可见，这是典型的配置 bug。
- **Kiro (IDE)**：除扫描 `.kiro/steering/` 外，还会把根目录约定文件名 `AGENTS.md` 当 steering 源**默认加载**，且**这条路径会跟随 symlink**，session 启动即注入 SOUL 全文（硬注入，不依赖 agent 主动读取）。详细实测见附录。
- **统一修复**：`rm AGENTS.md && ln -s SOUL.md AGENTS.md`。一个软链同时满足两个工具：单一真源、零维护、SOUL 一改自动同步。
- **预留扩展**：未来若要给 Codex 加专属指令，把 symlink 拆掉改为「分流方案」——在 `SOUL.md` 末尾加一句 `If you are Codex, also read ./AGENTS.codex.md`，专属内容写进 `AGENTS.codex.md`。当前无此需求，不提前搭建（避免过度设计）。注意此改动会同时影响 Kiro（共用 `AGENTS.md`），需一并验证。

## 落地结果（当前仓库根）

```
SOUL.md                       # 单一真源（# SOUL 开头，无 front-matter）
CLAUDE.md                     # 内容：@SOUL.md（Claude Code import）
AGENTS.md -> SOUL.md          # symlink（Codex + Kiro 共用，硬注入）
.kiro/steering/kiro-instructions.md   # 仅一句说明：AGENTS.md 是 SOUL.md 的软链
```

## 速查表

| 想让 SOUL 在 X 生效 | 正确做法 | 避免 |
|--------------------|---------|------|
| Claude Code | `CLAUDE.md` 写 `@SOUL.md` | 改 symlink（丢失追加专属指令的能力） |
| Codex | `AGENTS.md` symlink → `SOUL.md` | 写纯文件名 `SOUL.md`（不展开，等于无规则） |
| Kiro IDE | 复用根目录 `AGENTS.md` symlink（默认加载 + 跟随软链，硬注入） | `.kiro/steering/` 下放 symlink / `#[[file:]]` / front-matter（均不生效） |
| 跨工具优先级 | SOUL 正文写 constitution 声明 | 依赖文件位置/加载顺序 |

---

# 附录：Kiro Steering 注入机制与文件引用规则（实测）

> 本附录的内容由 Kiro 实测撰写（原为独立文档，已并入本文并删除原文件），记录 Kiro IDE 端 steering 加载、文件引用（`#[[file:]]`）、符号链接等行为的实测结论。**当前采用 §5（根目录 `AGENTS.md` 软链 → `SOUL.md`，硬性注入）**；§1~§4 是被取代的探索过程，保留作记录。

## A. 关键概念

- **Steering 文件**：位于 `.kiro/steering/*.md`。默认全量注入；可用 front-matter 控制 inclusion 模式（`always` / `fileMatch` / `manual`）。
- **文件引用语法**：`#[[file:<相对工作区根的路径>]]`，文档中称可在 steering / spec 文件里引用其他文件。

## B. 实测结论（IDE 端，按尝试顺序）

### 1. `.kiro/steering/` 下的 symlink —— 不生效

- 现象：`.kiro/steering/SOUL.md -> ../../SOUL.md`（指向根目录真身）。
- IDE 端 session 启动时**不跟随该 symlink**，SOUL 正文未注入上下文，steering 面板也不列出该条目。
- 对比：Kiro **CLI** 端会把 `.kiro/steering/` 目录整体读入（跟随 symlink），所以 CLI 能看到 SOUL 全文。**这是 CLI 与 IDE 行为不一致的根因**，不要用 CLI 的现象推断 IDE。

### 2. 给 `SOUL.md` 加 `inclusion: always` front-matter —— 不生效

- 因为生效的 steering 是 `.kiro/steering/` 下的文件；根目录的 `SOUL.md` 即便加了 front-matter 也不是 steering 扫描目标。
- 且会破坏 SOUL「开头必须是 `# SOUL`、单一真源」的设计意图。已回滚。

### 3. steering 文件里用 `#[[file:SOUL.md]]` 引用 —— 注入时不展开

- 在 `.kiro/steering/kiro-instructions.md`（`inclusion: always`）里写 `#[[file:SOUL.md]]`。
- 路径写法本身**正确**：`read_file` 工具读取该 steering 文件时，`#[[file:SOUL.md]]` 会被展开为完整正文 → 证明引用语法与相对路径基准（相对**工作区根**，不是相对 steering 文件位置）都没问题。
- 但**关键限制**：该 IDE 版本在 **session 启动注入 steering 时并不执行 `#[[file:]]` 展开**。只有显式读文件工具才展开。
- 误区记录：曾误以为路径要写 `../../SOUL.md`（相对 steering 文件）。实测相对基准是**工作区根**，应写 `SOUL.md`。但无论路径对错，注入阶段都不展开。

### 4. ⚠️ 被取代的尝试：steering 纯文本指令命令 agent 主动读取

> 此方案一度作为「最终方案」采用，现已被 §5 取代（保留作记录）。

- steering 的**纯文本是确定会注入**的（每条用户消息开头都能看到 kiro-instructions 文本）。
- 于是不靠机制展开，改用**自然语言指令**让 agent 在 session 开始时主动用文件工具读取 `SOUL.md`。实测有效：新 session 会先调用 read_file 读取 SOUL.md，再正常对话。

### 5. ✅ 最终方案：根目录约定文件名 `AGENTS.md` —— 默认加载，且跟随 symlink

这是与 §1 并行的**另一条独立加载路径**，实测结论与 §1 不冲突：

- Kiro 除了扫描 `.kiro/steering/`，还会把**工作区根目录的约定文件名**当作 steering 源自动加载，`AGENTS.md` 即其一。**不需要**放进 `.kiro/steering/`，**不需要** front-matter。
- 识别依据是**文件名约定 + 根目录位置**，不是目录扫描。注入时走 **Included Rules** 通道，标记为 `[Workspace]`，路径显示为仓库根的 `AGENTS.md`（与 `.kiro/steering/*.md` 同通道）。
- **关键差异：这条路径会跟随 symlink。** 本仓库 `AGENTS.md -> SOUL.md`（软链），根目录 `AGENTS.md` 加载时 IDE **跟随了软链**，SOUL 正文被成功注入上下文。
  - 对比 §1：`.kiro/steering/` 目录扫描**不**跟随 symlink；根目录约定文件名加载**跟随** symlink。两者是不同加载路径，故不矛盾。
- **文件名是特定的**：实测同在根目录的 `CLAUDE.md` **未**被默认注入（上下文中无对应 Included Rules 条目），只有 `AGENTS.md` 被加载。即默认约定名是 `AGENTS.md`，并非任意 agent 指令文件都吃。
- **对单一真源的意义**：§1~§4 当初为「保持 SOUL 单一真源」排除了 symlink 方案、退而采用「指令驱动读取」（§4）。但经由「根目录 `AGENTS.md` 软链 → SOUL.md」这条路径，symlink 方案在 IDE 端其实**奏效**：既保持了 SOUL 根目录唯一真源，又靠硬性注入（而非指令驱动）拿到全文。当前本仓库 SOUL 实际正是通过 `AGENTS.md` 软链注入的。

## C. Kiro 端最终落地配置

采用 §5：根目录放 `AGENTS.md` 软链指向唯一真源 `SOUL.md`，由 Kiro 默认加载 + 跟随 symlink 硬性注入。

```bash
# 仓库根目录
ln -s SOUL.md AGENTS.md          # AGENTS.md -> SOUL.md
# SOUL.md 保持唯一真源（# SOUL 开头，无 front-matter）
```

`.kiro/steering/kiro-instructions.md` 仅保留一句说明（不承担注入 SOUL 的职责，纯文本本身会被注入，起到提示作用）：

```markdown
---
inclusion: always
---

`AGENTS.md` is a symlink to `SOUL.md`.
```

要点：

- **硬性注入**：靠 Kiro 对根目录 `AGENTS.md` 的默认加载 + symlink 跟随，session 启动即注入 SOUL 全文，不依赖 agent 主动读取。
- **单一真源**：`SOUL.md` 仍是唯一真身，`AGENTS.md` 只是软链，`.kiro/steering/` 下既无 SOUL 副本也无 SOUL symlink。
- **steering 职责单一**：`kiro-instructions.md` 只记一句软链事实，不重复 SOUL 内容。

## D. 取舍说明（Kiro 端）

§5 同时满足两个原本看似冲突的目标：**硬性注入**（不依赖 agent 听话）+ **单一真源**（无副本）。因此它优于 §4 的「指令驱动读取」——后者依赖 agent 每次主动读 `SOUL.md`，是指令驱动而非机制强制，理论上不如硬注入可靠，故已被取代。

历史背景：§1~§4 当初之所以退而采用指令驱动，是因为误以为「保持单一真源」必须排除 symlink 方案（§1 证明 `.kiro/steering/` 下的 symlink IDE 不跟随）。§5 发现根目录 `AGENTS.md` 这条路径**会**跟随 symlink，从而解锁了「软链 + 硬注入 + 单一真源」三者兼得。

## E. Kiro 端速查表

| 做法 | IDE 注入生效？ | 备注 |
|------|---------------|------|
| `.kiro/steering/` 下放 symlink | ❌ | IDE 不跟随；CLI 跟随（行为不一致） |
| 根目录 `SOUL.md` 加 `inclusion: always` | ❌ | 非 steering 扫描目标，且破坏单一真源 |
| steering 里 `#[[file:SOUL.md]]` | ❌ | 路径正确，但注入阶段不展开（仅读文件工具展开） |
| steering 纯文本指令命令 agent 主动读取 | ✅ | §4；指令驱动非机制强制，**已被 §5 取代** |
| `.kiro/steering/` 放真实文件 | ✅（理论） | 未采用：会产生副本，违背单一真源 |
| 根目录约定文件名 `AGENTS.md`（软链指向 SOUL） | ✅ | **§5 最终采用**；默认加载且**跟随 symlink**，硬性注入 + 单一真源兼得。`CLAUDE.md` 实测不吃 |

## Change Log

| Time (CST) | Author | Change |
|------------|------|----------|
| 2026-06-13T17-18 | Claude Code | 融合 Kiro 的 steering 实测文档为附录，据其结论修订正文（Kiro = AGENTS.md 软链硬注入），合并双方 Change Log |
| 2026-06-13T16-39 | Claude Code | 初稿（本策略文档）：SOUL 跨 Claude Code / Codex / Kiro 三工具的生效策略 |
| 2026-06-13T16-17 | Kiro | 初稿（steering 实测，现为本文附录）：steering 注入 / `#[[file:]]` / symlink 实测结论与最终方案 |
