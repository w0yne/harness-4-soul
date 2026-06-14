---
name: gst
description: "Quickly show git status across a multi-repo workspace at once — the parent repo plus any nested sub-repos that the parent's .gitignore excludes. Use when the user runs /gst or asks to check git status including sub-projects, e.g. a parent workspace holding independent nested code repos."
argument-hint: "(optional) a repo path or name to limit to, e.g. . | <sub-repo-dir>"
---

# /gst — 跨多 repo 的 git 状态速览

很多 workspace 含**多个独立 git repo**：一个 parent repo，加上若干 nested sub-repo，而 parent 的 `.gitignore` 通常把 sub-repo 排除了——所以从 parent 单独跑 `git status` **看不到 sub-repo 的真实状态**。本 skill 自动发现这些 repo、对每个各跑一遍状态检查、按 repo 分组汇报。

> 这是「parent 工作区 + 独立嵌套 code repo」这类多 repo 布局下的常见痛点：parent 与各 sub-repo 是各自独立 lifecycle 的仓库，git 状态必须分别查。

## 自动发现 repos（不写死）

**不要硬编码 repo 列表**——每个 workspace 不同。按下面的发现逻辑动态确定要检查哪些 repo：

1. **parent repo** = 当前 workspace 根（`git rev-parse --show-toplevel`，或就用 CWD 的仓库根）。
2. **sub-repos** = workspace 内**嵌套的、独立的** git 仓库——即子目录里存在 `.git` 但不属于 parent 的工作树（通常正被 parent 的 `.gitignore` 排除）。用下面的发现命令找出它们。
3. 若用户给了参数 `$ARGUMENTS`，只检查匹配的那个 repo（按路径或目录名匹配，大小写不敏感）；为空则检查发现到的全部 repo。
4. 某候选目录不存在 / 未 clone → 跳过并注明，不要报错。

## 执行步骤

1. **发现 repo 列表**（只读，安全）：

```bash
ROOT="$(git rev-parse --show-toplevel 2>/dev/null || pwd)"
cd "$ROOT"
# parent 先列；再找嵌套的独立 git 仓库（子目录下的 .git），排除 parent 自身的 .git
{
  echo "."
  find . -mindepth 2 -name .git -maxdepth 4 \
       \( -type d -o -type f \) 2>/dev/null \
    | sed -E 's#/\.git$##' | sort -u
} | while read -r dir; do printf '%s\n' "$dir"; done
```

> `-maxdepth 4` 防止扫进深层 `node_modules` 等；按需调整。`.git` 可能是目录（普通仓库）或文件（worktree / submodule），故 `-type d -o -type f` 都收。

2. **逐 repo 取状态**（只读）。对发现到的每个 `dir`：

```bash
for dir in <发现到的 repo 列表>; do
  echo "==================== [$dir] ===================="
  if [ ! -e "$dir/.git" ]; then echo "  (无此 repo / 未 clone，跳过)"; echo; continue; fi
  # 分支 + 上游 ahead/behind + 改动概览（-sb 第一行即 ## branch...origin/branch [ahead/behind]）
  git -C "$dir" -c core.pager=cat status -sb 2>/dev/null
  # 最近一条 commit，便于确认本地 tip
  echo "  ── last: $(git -C "$dir" log -1 --format='%h %s (%cr)' 2>/dev/null || echo '无提交')"
  echo
done
```

> 不要用 `git -C . status`（parent）就以为看全了——parent 的 `.gitignore` 排除了 sub-repo，sub-repo 必须各自单独 `git -C <dir> status`。**这正是本 skill 存在的意义。**

3. **汇报**（简洁，按 repo 分组）。对每个 repo 给出：
   - **分支** + 与上游的 **ahead/behind**（`status -sb` 第一行的 `[ahead N, behind M]`；无则"已同步"）。
   - **工作区改动**：是否干净；若有，按 `M`(改) / `??`(未跟踪) / `A`/`D` 等分类计数，列出关键文件（多则只列前几个 + 总数）。
   - 一句话结论：`干净且已同步` / `有 N 处未提交` / `领先上游 N 个未 push` / `落后上游需 pull` 等。
   - 末尾给一行总览：哪些 repo 需要动作（提交 / push / pull），哪些干净。

4. **只读，不改动**：本 skill 仅查看状态，**绝不** `git add` / `commit` / `push` / `pull` / `checkout`。如用户接着要提交，先确认目标 repo、按该项目自己的提交规则来（注意 parent 与各 sub-repo 的 remote / 可见性 / co-author trailer 规则可能各不相同）。

## 输出风格

- 汇报语言随用户（技术/分支术语保留英文）。
- 重点是"一眼看清各 repo 各自该不该动"，不要把 `status -sb` 原文大段贴出来——提炼成结论。
- 若全部干净且同步，一句话说清即可（"所有 repo 均 clean 且与各自 origin 同步"）。

## 注意

- sub-repo 在 parent 的 `.gitignore` 中被排除，通常是**有意为之**（独立 lifecycle）；**不要**在 parent 根目录用 `git add -A` 把它们误纳入。
- 各 repo 的 remote / 可见性 / 提交规则可能各不相同（如 parent 私有、某 sub-repo 公开），详见项目自己的仓库说明 / 规则。本 skill 只负责"看"，提交动作仍走那些规则。
