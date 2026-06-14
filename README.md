# harness-4-soul

> 一份宪法,让你的多个 AI 工具行为一致 —— 跨工具、跨人、可交接。
> A constitution that keeps your many AI tools consistent — across tools, across people, handoff-able.

---

## 中文

**harness-4-soul** 是一套**多工具 AI 协作 harness**:把一份名为 `SOUL.md` 的"宪法"
机械注入到 Claude Code / Codex / Kiro 等多个 AI 工具里,让它们遵循同一套规则,从而
**跨工具不漂移、跨会话可续、跨人可交接**。

它既是一套可直接采用的脚手架,也是一种方法论 —— 你可以拿去用,也可以拿去研究。

> **想先看例子?** 切到 **`sample` 分支** —— 那里有一套串成时间线的参考示例
> (handoff → goal → issue → tech 研究 → todo),演示这些治理文件夹在一个真实项目里
> 如何协同运转。

### 它解决什么问题

当你同时用多个 AI 编码工具(Claude Code、Codex、Kiro……),每个工具都有自己的
规则文件、自己的记忆、自己的"状态"。于是:

- **规则漂移** —— 同一条约定在 A 工具里是这样、B 工具里是那样,越走越偏。
- **状态不可信** —— 单个工具自己记的东西,换个工具、换个人、清一次上下文就没了。
- **无法交接** —— 项目在工具之间、人之间传递时,"该怎么做事"这件事丢失了。

harness 的回答是:**规则只写一份,各工具的入口都指向它**。

### 核心思路

三个支柱:

1. **单一真源(Single Source of Truth)** —— 所有规则只写在 `SOUL.md` 一处。
2. **多入口注入(Multi-Entry Injection)** —— 每个工具的"上下文入口文件"各自
   指向同一份 SOUL:
   - Claude Code → `CLAUDE.md`(内容仅一行 `@SOUL.md`,import 内联整部 SOUL)
   - Codex / Kiro → `AGENTS.md`(软链指向 `SOUL.md`)
   - Kiro → `.kiro/steering/kiro-instructions.md`
   这三个入口是 harness 的**承重件**:改名 / 移动 / 删除 / 断链都会静默断掉规则注入。
3. **治理三权(Governance)** —— SOUL 怎么演进有明确分权:
   > **AI 提案 → 人裁决 → AI 执笔。**
   人立法(决定每一处增/改/删),AI 是唯一的执笔者(执行所有编辑,人不手改此文件),
   但 AI 绝不擅自改动 SOUL;当 AI 观察到反复出现、值得固化的跨任务模式,可以**提案**,
   由人裁决。

围绕这三根支柱,仓库里还有一组**治理文件夹**(`goals/` `handoff/` `issues/`
`tech/` `todos/`),分别承载目标跟踪、会话交接、问题记录、技术沉淀、滚动工作清单。
**完整的目录结构、每个文件 / 文件夹的命名与用途约定,全部以 `SOUL.md`(Section 6)
为准** —— 本 README 只指路,不复述。

### 若你是协助采用本 harness 的 AI

本区块只管"装"。装好之后的一切行为,以 `SOUL.md` 为准 —— 本区块不重述规则。

1. 确认目标环境用哪些 AI 工具。
2. 为每个工具,把它的上下文入口文件指向 `SOUL.md`:
   - Claude Code:`CLAUDE.md` 写入 `@SOUL.md`
   - Codex:`AGENTS.md` 软链到 `SOUL.md`
   - Kiro:`.kiro/steering/kiro-instructions.md` 指向 SOUL
   - **其他工具同理**:找到该工具的上下文 / 规则注入点,让它指向 `SOUL.md`。
3. 装好后:你受 SOUL 治理。任何规则疑问 → 读 SOUL,不要在别处复述或改写规则
   (那会制造漂移源)。
4. 想改 SOUL → 走治理三权:提案给人,由人裁决,确认后你才执笔。

### Skills

harness 配套的 project-level skills 分两类:**自带**(随 harness 一起分发,在 `skills/`)
和**推荐安装**(第三方 / 官方来源,harness 只指向来源、不打包其代码)。

**自带(`skills/`):**

| skill | 用途 |
|-------|------|
| **`aidlc`** | AWS AI-Driven Development Lifecycle(AI-DLC)工作流:结构化的 inception → construction → operations。改编自 AWS 官方开源的 [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows)(原为通用 steering rules),在此整理成 `SKILL.md` 格式供 Claude Code / Codex 等直接加载。通用、无项目硬编码。 |
| **`gst`** | 跨多 repo workspace 的 git 状态速览:自动发现 parent repo + 被 `.gitignore` 排除的嵌套独立 sub-repo,各自查状态并汇报。通用工具,与 SOUL 解耦。 |

**推荐安装(不打包,自行获取最新版):**

| skill | 来源 | 许可 | 用途 |
|-------|------|------|------|
| **`handoff`** | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT | 会话交接:把当前进展写成自包含 handoff。呼应 SOUL Section 7。 |
| **`superpowers`** | [obra/superpowers](https://github.com/obra/superpowers) | MIT | 一整套软件开发方法论(brainstorming / writing-plans / TDD / 等可组合 skill)。 |
| **`code-review`** | Anthropic 官方插件市场 | — | 提交前对抗式代码审查。呼应 SOUL Section 5.1。 |

### License

MIT

---

## English

**harness-4-soul** is a **multi-tool AI collaboration harness**: it mechanically
injects a single constitution named `SOUL.md` into multiple AI tools (Claude Code,
Codex, Kiro, …) so they all follow one set of rules — **no drift across tools,
resumable across sessions, handoff-able across people**.

It is both a scaffold you can adopt and a methodology you can study.

> **Want an example first?** Check out the **`sample` branch** — it holds a set of
> reference examples woven into a timeline (handoff → goal → issue → tech research →
> todo), showing how these governance folders work together on a real project.

### The problem it solves

When you use several AI coding tools at once (Claude Code, Codex, Kiro, …), each has
its own rule file, its own memory, its own "state." The result:

- **Rule drift** — the same convention reads one way in tool A, another in tool B.
- **Untrustworthy state** — what a single tool remembers is lost when you switch
  tools, switch people, or clear a context.
- **No handoff** — as a project moves between tools and people, "how we do things
  here" gets lost.

The harness's answer: **write the rules once, point every tool's entry at them.**

### Core idea

Three pillars:

1. **Single Source of Truth** — all rules live in exactly one place, `SOUL.md`.
2. **Multi-Entry Injection** — each tool's context-entry file points at the same SOUL:
   - Claude Code → `CLAUDE.md` (a single line, `@SOUL.md`, which inlines all of SOUL)
   - Codex / Kiro → `AGENTS.md` (a symlink to `SOUL.md`)
   - Kiro → `.kiro/steering/kiro-instructions.md`
   These three entries are the harness's **load-bearing** files: renaming, moving,
   deleting, or breaking the link silently severs rule injection.
3. **Governance** — how SOUL evolves is an explicit separation of powers:
   > **AI proposes → human decides → AI writes.**
   The human legislates (decides every add / change / removal); the AI is the sole
   scribe (executes all edits — the human does not hand-edit the file) but never
   changes SOUL on its own initiative. When the AI sees a recurring, codify-worthy
   pattern, it may **propose**; the human rules on it.

Around these three pillars the repo also carries a set of **governance folders**
(`goals/`, `handoff/`, `issues/`, `tech/`, `todos/`) for goal tracking, session
handoffs, issue records, technical knowledge, and rolling worklists. **The full
directory layout and the naming / purpose conventions for every file and folder are
defined in `SOUL.md` (Section 6)** — this README only points the way, it does not
restate them.

### If you are an AI agent adopting this harness

This block is only about *installing*. Everything after install is governed by
`SOUL.md` — this block does not restate the rules.

1. Identify which AI tools the target environment uses.
2. For each tool, point its context-entry file at `SOUL.md`:
   - Claude Code: put `@SOUL.md` in `CLAUDE.md`
   - Codex: symlink `AGENTS.md` to `SOUL.md`
   - Kiro: point `.kiro/steering/kiro-instructions.md` at SOUL
   - **Any other tool, same idea**: find its context / rule injection point and
     aim it at `SOUL.md`.
3. Once installed: you are governed by SOUL. For any rule question → read SOUL;
   do not restate or rewrite rules elsewhere (that creates a drift source).
4. To change SOUL → follow the separation of powers: propose to the human, the
   human decides, and only then do you write.

### Skills

The harness ships with project-level skills in two groups: **bundled** (distributed
with the harness, in `skills/`) and **recommended installs** (third-party / official
sources — the harness points at the source rather than vendoring its code).

**Bundled (`skills/`):**

| skill | Purpose |
|-------|---------|
| **`aidlc`** | AWS AI-Driven Development Lifecycle (AI-DLC) workflow: structured inception → construction → operations. Adapted from AWS's open-source [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) (originally generic steering rules), repackaged here as a `SKILL.md` for Claude Code / Codex to load directly. Generic, no project hardcoding. |
| **`gst`** | Git-status overview across a multi-repo workspace: auto-discovers the parent repo plus nested independent sub-repos that the parent's `.gitignore` excludes, and reports each. Generic tool, decoupled from SOUL. |

**Recommended installs (not vendored — get the latest yourself):**

| skill | Source | License | Purpose |
|-------|--------|---------|---------|
| **`handoff`** | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT | Session handoff: capture current progress as a self-contained handoff. Echoes SOUL Section 7. |
| **`superpowers`** | [obra/superpowers](https://github.com/obra/superpowers) | MIT | A full software-development methodology (brainstorming / writing-plans / TDD / composable skills). |
| **`code-review`** | Anthropic official plugin marketplace | — | Pre-commit adversarial code review. Echoes SOUL Section 5.1. |

### License

MIT
