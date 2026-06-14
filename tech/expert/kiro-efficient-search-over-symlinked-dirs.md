# 让 Kiro 高效搜索软链接目录下的文件

> Author: Kiro
> 注：本文是 `tech/expert/` 的**样例**之一（展示一篇实测沉淀的 expert doc 长什么样，对应 SOUL Section 8.1）。结论本身是通用技术事实，可直接参考。

- **性质**：调查结论 + 实践指南（实测验证 / expert 沉淀）
- **对象系统**：Kiro 原生工具 / 命令行 grep / ripgrep(rg) 在软链接 + .gitignore 场景下的行为
- **测试环境**：workspace 根挂载三个外部项目软链接（`project-a`、`project-b`、`project-c`），其中 `project-c` 内部又软链了 `project-a`（菱形重复路径）

---

## 0. 速查结论

| 需求 | 推荐做法 |
|------|----------|
| 读取软链接外部文件 | Kiro `read_file` / `read_files` / `list_directory` / `readCode` 直接可用，**无视 .gitignore** |
| 按文件名定位（含被 ignore 的） | Kiro `file_search`，可带 `includeIgnoredFiles` |
| 全文搜索软链接内**未被 ignore** 的内容 | 命令行 `rg --follow "<pat>" .` |
| 全文搜索软链接内**被 .gitignore 排除**的内容 | 命令行 `rg --no-ignore --follow "<pat>" <具体子目录>` |
| ❌ 不要用 | Kiro `grep_search` 搜软链接内容；`grep -R`（无环检测、`--exclude-dir` 经软链接失效）|

---

## 1. 核心机制

**Kiro 的权限模型按"访问路径"判定**，不解析符号链接的真实目标。只要访问路径前缀落在 workspace 内（即经由 workspace 根的软链接），Kiro 原生文件工具就放行——这让外部项目可以"挂进" workspace 被原生工具读取。

**逐文件类工具完全可用**（实测）：`read_file`、`read_files`、`list_directory`、`readCode` 都能透过软链接读取外部文件，且**不受 .gitignore 影响**（按显式路径读）。`file_search` 也能找到被 ignore 的文件，且两种 `includeIgnoredFiles` 取值都返回结果。

**唯一短板是 `grep_search`**：它走内置 ripgrep，**默认不跟随软链接** + **遵守 .gitignore**，且 Kiro 没有暴露关闭这两项的参数。后果：
- 从 workspace 根做全文搜索时，搜不到任何软链接内的文件内容。
- 即使指定软链接子目录，也搜不到被 `.gitignore` 排除的文件（如被父仓库 gitignore 掉的子仓库源码）。

### `grep_search` 无法透传 rg 的 `--follow` / `--no-ignore`（设计硬限制）

`grep_search` 工具仅暴露这些参数：`query`、`caseSensitive`、`includePattern`、`excludePattern`、`explanation`、`skipPruning`。**没有任何透传给底层 ripgrep 的入口**——既无 `--follow` 也无 `--no-ignore`；也不能在 `query` 里夹带 rg 的命令行 flag（`query` 被当作正则模式，不是 shell 命令）。

对比：`file_search`（文件名查找）专门提供了 `includeIgnoredFiles` 参数。说明 Kiro 是**有意**只在"文件名查找"上开放"包含 ignored"，而在"内容搜索"（`grep_search`）上不开放任何 ripgrep 行为开关。

| 能力 | Kiro `grep_search` | 命令行 `rg` |
|------|:--:|:--:|
| 跟随软链接 (`--follow`) | ❌ 无参数 | ✅ |
| 包含 gitignore 文件 (`--no-ignore`) | ❌ 无参数 | ✅ |

**结论：要在软链接目录里做全文搜索，只能走命令行 `rg`，`grep_search` 在工具层面就做不到。**

---

## 2. 命令行 grep 的两个陷阱（踩坑实录）

1. **`grep -r`（小写）不跟随软链接** → 从根全局搜等于白跑，无结果。
2. **`grep -R`（大写）跟随软链接，但 `--exclude-dir=node_modules` 经软链接进入的目录树会失效** → grep 一头扎进 `web/node_modules` 上万个文件，**看起来像卡死**（实测 30s+ 超时仍未走出第一个目录）。根因不是死循环（三个目标无回边），而是大目录排除失效导致的遍历爆炸。
3. `grep -R` **无内置环检测**，若软链接拓扑存在回边会真正无限循环。

---

## 3. ripgrep (rg) 实测数据

测试模式：搜索 `already_handled`（仅存在于被父仓库 gitignore 的 `nested-project/bridge.py`）。

| 命令 | 结果 | 耗时 | 说明 |
|------|------|------|------|
| `rg -l "pat" <symlink子目录>` | 只命中 docs/patch，**漏 bridge.py** | 秒回 | 默认尊重 .gitignore，行为同 Kiro grep_search |
| `rg -l --no-ignore "pat" <symlink子目录>` | ✅ 命中 bridge.py | 秒回 | 关掉 gitignore；rg 仍智能跳过隐藏目录 |
| `rg -l --no-ignore "pat" .`（根，无 follow） | ❌ 无结果 | 秒回 | **默认不跟随软链接** |
| `rg -l --follow "pat" .` | 命中 docs（未含 bridge.py） | **0.098s** | 跟随软链接 + 尊重 gitignore，飞快 |
| `rg -l --no-ignore --follow "pat" .` | ✅ 全部命中（菱形路径各出现两次） | **21.3s** | 跟随 + 关 gitignore，扫进 node_modules 才变慢 |

**关键对比**：同样 `--follow` 全遍历，尊重 gitignore 0.098s vs 关掉 gitignore 21.3s——**200 倍差距，元凶是 node_modules**。这也解释了为何 grep 卡死而 rg 默认飞快：rg 自动读 `.gitignore` 跳过 node_modules，grep 的 `--exclude-dir` 经软链接失效。

**rg 有内置环检测**（实测造环验证）：遇到 `points to an ancestor` 的软链接会报 `File system loop found` 并正常终止（exit 2），**不会死循环**。这是 `grep -R` 不具备的安全保障。

**`--follow` 遇到悬空软链接（broken symlink）** 会打印 `No such file or directory` 到 stderr 并令 exit code = 2，但属非致命，不影响其余结果（实测某外部目录内有断链）。

---

## 4. 推荐实践

1. **软链接适合"读"，不适合"无脑递归搜"**。挂载外部项目后，优先用 Kiro `read_file` / `list_directory` / `readCode` / `file_search`。
2. **需要全文搜索软链接内容时，用 rg 而非 Kiro grep_search 或 grep**：
   - 搜未被 ignore 的内容：`rg --follow "<pat>" .`（快，尊重 gitignore）
   - 搜被 gitignore 排除的内容：`rg --no-ignore --follow "<pat>" <尽量指定具体子目录>`，避免从根全局跑 `--no-ignore` 扫进 node_modules。
3. **拓扑要单层、扁平、无嵌套**：避免某个项目内部又软链其它项目，叠加到 workspace 根会产生菱形重复路径（结果翻倍、遍历变慢）。
4. **递归命令务必带 timeout** 兜底，防止卡死终端。
5. **优先用 rg**：它默认跳过 node_modules/.gitignore、有环检测、对软链接处理可控（`--follow` 显式开启），全面优于 `grep -R`。

---

## Change Log

| Time (CST) | Author | Change |
|-----------|------|----------|
| 2026-06-13T15-37 | Kiro | 初稿：Kiro 原生工具 / grep / rg 在软链接 + .gitignore 场景的行为实测与结论 |
