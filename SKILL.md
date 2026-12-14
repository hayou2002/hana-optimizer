---
name: hana-optimizer
description: "优化大师（hana-optimizer）：把「工作区治理规范集」落成三个动作——初始化 / 优化 / 整理，覆盖四个板块（工作区 / 专项工作文件夹 / 拓展·本体 / 经验·记忆），四个板块都做清理与整理，各按各的规则与通道。当用户说「优化大师」「优化工作区」「初始化工作区」「整理工作区」「扫描清理工作区」「整理散件」「体检工作区」「四板块盘点」「清理本体」「整理记忆」「清理外部文件夹」，或要清理超龄临时件、处理反悔区、归位文件、修剪经验与记忆、卸载扩展时使用。Optimizer: workspace + external folders + Hana home + memory, all four zones get cleanup and tidy."
---

# 优化大师（hana-optimizer）

把「工作区治理规范集」落成**三个可执行动作**：**认识对象 → 制定怎么动 → 让它按节奏发生**。

**共享根协作**：Hanako 与 Codex 共用 `OH-WorkSpace`，但保留各自的 cwd、会话、认证、规则文件和回收账本。编辑共享项目或共享文件前，读 `.optimize/COLLABORATION.md`，查 `_temp/collaboration/leases/` 租约，完成后写检查点并记录 `events.jsonl` 交接。完整规则见 `references/多Agent协作协议.md`。租约不是文件所有权；有效租约属于另一 Agent 时停止写入。

**这是 skill，不是程序——没有独立引擎。** 手就是我自己：用 `read`/`ls`/`find`/`grep`/`exec_command` 现场扫描与搬运，加上平台工具（`extension_manager`、记忆工具、`automation`）。规则内置在 skill 里，判断留给我，拍板留给人。

- **我（脑 ＋ 手）**：扫描、分类、出方案、执行、验证。
- **人（拍板）**：所有"需确认"的清理，以及本体红门、外部跨根的最终执行。
- **规则三来源（优先级从高到低）**：① `<工作区>/.optimize/rules.json`（机器可读阈值/白名单/保护区）＞ ② 本 skill **内置** `references/rules/`（自包含、装即用的规范快照）＞ ③ 权威源副本（`projects/hana-optimizer/docs/`）。

**统一护栏（谁都绕不过）**：`传感器测读数 → 算误差 → 出三档方案 → 人确认 → 执行 → 反馈重测同一读数 → 写台账`。删除一律先软删（进反悔区）或备份。每条规则都带反馈验证，复测误差不变就停、变大就回滚熔断；同类漂移连续复发时升级为改阈值或改规则本身。回路细节（读数表、目标集、增益熔断、双环、无损减体积四法）见 `references/控制论闭环.md`，本文件只引用不重定义。

---

## 〇、四个板块（治理对象）

| # | 板块 | 根 | 怎么扫 | 执行通道 | 红线 |
|---|---|---|---|---|---|
| 1 | **工作区** | 主工作台 `OH-WorkSpace`（= `desk.home_folder`） | 我现场盘点根 + 六格 + `_temp` 时钟 | 我用 `exec_command` 搬进 `_temp/反悔区/{批次}/`（只搬不删） | 保护区（projects/storage/个性化/.server/平台常驻户）只由 FULL 域动 |
| 2 | **专项工作文件夹** | 工作台外挂载根（`<外部根>` 等）；**开工动态读挂载表** | 我按各根入口件/产物格/运行态/临时件盘点；**每日随治理任务只读巡检**＋季度深度盘点 | **默认人执行**；经许可由我用 `exec_command`（FULL 域）按方案清 | 运行态（`world`/`data`/`*.db`）、唯一存底不删；默认只清"可再生" |
| 3 | **拓展 · 本体** | `~/.hanako`（apps / skills / recipes / extensions ＋自管目录） | 我读四分区 + 自管体量 + 孤儿 `app-data` | `extension_manager`（卸载/更新）＋ 黄门项清（人/许可脚本） | **红门绝不碰**；绿门平台自清 |
| 4 | **经验 · 记忆** | `~/.hanako/agents/{id}/`（记忆 / 置顶 / 经验库） | 我读 pinned / experience / memory 计数与体量 | 平台记忆工具 ＋ 文件面（`pinned.md` / `experience/*.md`） | 派生不手改；`facts.db` 的 `-wal/-shm` 不动；取代 ≠ 删除 |

> 板块编号 vs 规范集"三法域＋第 4 法域"的映射：**1=工作区、3=本体、2=外部、4=知识法域**。
> **"只报告"只剩一个精确含义**：**不产生可执行动作的那部分**（平台自清项、不可再生项）。它们照样列进方案，只是不必动手。

---

## 一、入口：说「优化大师」

**一进来就展示这个菜单，等用户选，不自行推进。**（直接输出文字，不用卡片。）

```
优化大师（hana-optimizer）—— 选一个动作

  01  初始化   建骨架 / 落规则 / 注入落盘纪律 / 创建定时任务
  02  优化     扫描 → 三档方案 → 你确认 → 清理 → 整理 → 检查点
  03  整理     文件与文件夹归位 + 经验记忆修剪
  ─────────────────────────────────────────────
  00  功能     看看优化大师能做什么（总览）
```

- 用户回一个数字就执行对应动作；也可直接说"优化"/"整理"/"初始化"。
- 动作执行完，回到菜单问下一步，**不要连着把三个动作全跑完**。
- 02 / 03 默认**四板块全做**；用户点名某一板块就只做那一块。

**回 00 时输出这份「功能总览」**（不是体检查询，只介绍能做啥）：

```
优化大师能做什么

【四板块 · 清理与整理】
  工作区     六格散件归位、超龄临时件清理、反悔区回滚        （每日）
  外部文件夹  多版 dist / 环境格 / 临时件 / 路径腐烂，出方案清  （每日只读＋每季深盘）
  本体拓展   扩展差集、孤儿数据、缓存/日志/回收站长尾，走通道  （每月）
  经验记忆   pin 下沉、经验去重合并、断档/双源校验            （每月 + 每季）

【三个动作】
  01 初始化   建骨架 · 落规则 · 注入纪律 · 建定时任务
  02 优化     四板块体检 → 三档方案 → 清理 → 整理 → 检查点
  03 整理     文件归位（按命中同步引用）＋ 记忆修剪（九项操作）

【安全底线】
  删除先软删进反悔区；本体红门绝不碰；每个动作都出方案、等你确认
```

---

## 二、通用纪律（三个动作都守）

1. **绝对路径 + 开工核对**：命令里一律绝对路径；开工先 `(Get-Location).Path` 核对，不符只读汇报。
2. **两段式**：清理/归位必走 `扫描 → 出方案 →（给用户看）→ 确认 → 执行`。执行前再核一次目标仍在、没被别人动过（用前一步记下的 mtime/size 快速比对）。
3. **只搬不删（工作区）**：删除一律先搬进 `_temp/反悔区/{批次}/` 并写 `.manifest.jsonl`，保留可回滚；**硬删只在用户明确同意后**做。执行前批量确认整批路径与体积，批量先小后大。
4. **结构格自身不判空**：六格（projects/storage/inbox/_temp/个性化/.server）**永不被当"空目录"清理**——`inbox` 是前门、`_temp` 是作业区，空着是正常的。
5. **四板块红线（各自不同，逐板块守）**：
   - **工作区**：`protectedPaths`（projects / storage / 个性化 / .server / 平台常驻户）只由 FULL 域执行，不做无谓搬移。
   - **外部**：运行态格（`world`/`data`/`*.db`）与唯一存底**不进删除计划**；`.git` 与凭据不碰。
   - **本体**：**红门绝不碰**（凭据 `auth.json`/`provider-catalog.json`/`security/`、核心索引 `session-manifest.db`/`data-epoch.json`、`artifacts/` 整体除 staging、`agents/` 正文、`attachments/`、`checkpoints/`、`migration-backups/`、`user/*.json`）；扩展**卸载/更新只走 `extension_manager`**，不手删目录。
   - **记忆**：不手改派生件（`memory.md`/`week.md`/`experience.md`）；不动 `facts.db` 的 `-wal`/`-shm`；**取代 ≠ 删除**（矛盾事实标失效、留历史）。
6. **本体/外部/记忆不做自动删除**：这三板块出方案后，执行走通道（`extension_manager` / 平台记忆工具 / 人 / 经许可的 FULL 域命令）。
7. **检查点**：每次实际动了东西，写一条 `_temp/检查点/{YYYYMMDD}-归类检查点.md`，记录操作、命中的关联更新和一条验收结果；保留 10 份。没动东西 → 一句"工作区很干净 ⭐"。
8. **规则来源**：见开头三来源。规则改动同批更新 `<工作区>/.optimize/rules.json` 与内置规则文档，防抄本漂移。
9. **共享根协作**：有并发写风险时先查租约；另一 Agent 持有效租约时不写。共享项目用同一套 `work/`、`outputs/`、`source.md`，不把另一 Agent 的会话、凭据或私有状态带进项目。
10. **检查预算**：默认只取"候选清单一处、执行动作一处、验收一处"三类证据；同一事实只验一次。哈希只用于并发冲突、跨盘后删源和发布包，不跨工作区、安装副本和发布副本反复比对。普通命令失败先看完整报错并修正一次，发布命令同类失败也只修正一次。成功标准满足后直接交付，不追加巡检。**例外的只有反馈传感器**：本轮要动的指标，执行前先测一次、执行后按同一口径复测一次（浅测只数根与时钟目录），没有读数不许动、复测不闭合不许报完成。详见 `references/控制论闭环.md`。

---

## 三、动作 01 · 初始化

**目标**：把工作区变成"按规则运转"的形态：骨架就位、规则落盘、纪律入场、定时任务接管。

1. **确认目标根**：默认主工作台。读 `~/.hanako/studio-mounts.json`（UTF-8）列出挂载，选带 write 的那个；含中文/空格的路径全程加引号。
2. **建骨架**（`exec_command`，幂等，只补缺失）：
   - 六格：`projects` `storage` `inbox` `_temp` `个性化` `.server`
   - `storage`：`docs` `存底` `tools`
   - `_temp`：`截图` `数据` `一次性` `导出` `jobs` `检查点` `反悔区`
   ```powershell
   $root='<工作区>'
   $dirs=@('projects','storage','inbox','_temp','个性化','.server',
           'storage\docs','storage\存底','storage\tools',
           '_temp\截图','_temp\数据','_temp\一次性','_temp\导出','_temp\jobs','_temp\检查点','_temp\反悔区')
   foreach($d in $dirs){ New-Item -ItemType Directory -Force -Path (Join-Path $root $d) | Out-Null }
   ```
3. **落规则**：把 skill 内置的 `engine/rules.default.json` 复制为 `<工作区>/.optimize/rules.json`（已存在则不覆盖）。
4. **注入纪律**：在根 `AGENTS.md` 注入 `<!-- optimize-master:begin --> … <!-- optimize-master:end -->` 标记块（内容见 §八「落盘纪律」）；已存在则原位替换，不存在则新建。
5. **收规范**（可选）：把权威源（`projects/hana-optimizer/docs/`）的**规范文档**复制进 `storage/docs/`（不覆盖已有，不搬评审记录等草稿）。
6. **报告**：一句话说清建了哪些目录、规则落在哪、纪律注入了没、收了哪些规范。**本地可逆动作，直接做，不等确认。**
7. **创建定时任务**（可选，**必须让用户确认**）：用 `automation` 建“每日治理巡检”（多根版）；**无同名→`create`，已有→`update`（附 id）；同一任务同一轮只提一次**（防建议互相顶替）。prompt 自包含（第〇步核对 cwd + 动态读挂载表、绝对路径、主工作台 safe 档、外部根只读、本体只报告、一条检查点）。模板见 `references/自动任务模板.md`。`create`/`update` 只产待确认建议，用户点确认或回 `/apply [短码]` 才落库；**“确认”二字无效**。
8. **校验**：现场 `ls` 根，确认六格到位；把 `rules.json` 读回核对。

> 初始化**不碰本体、不碰外部**，只动主工作台的顶层骨架。

---

## 四、动作 02 · 优化（四板块）

**流程（严格按序，四板块同构）**：

```
① 扫描   我按板块现场盘点（见下表）→ 只读体检
② 分类   我按四类对象（可再生/到期/孤儿/不可再生）与板块归属组织
③ 出方案 我凑成三档方案（每板块一份）：可现清 / 需确认 / 绝不碰
④ 人拍板 把方案摊给用户
⑤ 执行   板块1：我搬进反悔区；板块2：人/许可后我 FULL 域清；板块3：extension_manager/人；板块4：平台工具/文件面
⑥ 整理   对"待归位"散件走动作 03 的归位逻辑（不省空间，单独说清）
⑦ 反馈沉淀 按 `references/控制论闭环.md` 重测本轮动过的读数，算误差变化；写一条检查点 ＋ `.optimize/loop-ledger.jsonl` 一行 ＋ 定向关联同步（见 03）。误差没收敛就标明未达标项，不假报完成
```

**四板块各扫什么、怎么处置、执行通道**：

| 板块 | 怎么扫 | 方案要点 | 执行通道 |
|---|---|---|---|
| **工作区** | 见 §四.1 十二类扫描 | safe（超龄 / 空目录 / junk / 自动归家）→ 反悔区；confirm（散件 / inbox 滞留）→ 人判去向；oversized 永不进删除计划 | 我 `exec_command` 搬反悔区 |
| **专项工作文件夹** | 各挂载根（**动态读挂载表**）：入口件、`dist*` 多版、环境格、运行态、`_temp`、大文件、路径腐烂；**日常只读巡检 + 季度深度盘点** | 多版 `dist*`（留当前+上一版）、`node_modules/.venv`（可再生）、运行态（不删）、临时件、大文件 → 三档 | **默认人**；许可后我 FULL 域清（日常巡检**零写入**） |
| **拓展 · 本体** | 四分区 + `installs.json`；自管体量（`logs`/`uploads`/`.ephemeral`/`artifacts`/`plugin-backups`/`trash`/`.cache`）；孤儿 `app-data` | 扩展差集 / 孤儿 / 黄门项 → 三档；红门只列名 | `extension_manager`（卸载/更新）；黄门项人/许可脚本清（**先退出 Hana**） |
| **经验 · 记忆** | `pinned.md` 字数、`experience/` 篇数与类数、`memory/summaries`、`daily`、`facts.db` 体积 | pin 超限 / 类粒度过细 / 断档 / 双源漂移 → 07 的九项操作 | 原生通道 ＞ 文件面 ＞ 人工 |

### 4.1 工作区扫描清单（十二类，照 04 附录 C）

| # | 类 | 判据 | 档 |
|---|---|---|---|
| 1 | `rootStrayAuto` | 顶层文件后缀命中 `rules.json.classify`（图片类→inbox） | 可现清（自动归家） |
| 2 | `rootStray` | 其余顶层散件（白名单外、非豁免） | 需确认 |
| 3 | `expired` | `_temp/*` 超 `tempLifecycle` 天数 | 可现清 |
| 4 | `inboxStale` | `inbox/` 项滞留 > `inboxStaleDays`(14) | 需确认 |
| 5 | `pruneCheckpoints` | `_temp/检查点` 超 `checkpointKeep`(10) 份（按日期留最新） | 可现清 |
| 6 | `pruneLogs` | `_temp` 内 `*.log`/`*.tmp` 超 `logKeepDays`(3) | 可现清 |
| 7 | `pruneBackups` | `storage/存底` 超 `backupKeep`(7) 份（只认我方命名前缀） | 需确认 |
| 8 | `junk` | `Thumbs.db`/`desktop.ini`/`.DS_Store`/`$null` | 可现清 |
| 9 | `oversized` | 单件 > `oversizedMB`(50)，**永不进删除计划** | 仅报告 |
| 10 | `idleTools` | `storage/tools` 脚本闲置 > 90 天 | 需确认（归档提示） |
| 11 | `emptyDirs` | 非豁免空目录（**六格自身豁免**） | 可现清 |
| 12 | `reclaim` | 体量统计（清理前后对比用） | 仅报告 |

**护栏**：执行前再核目标存在且未被改动；保护区、本体红门、oversized 不进删除计划；单批 ≤30 项、≤200MB、顶层 ≤2。

**反悔区（仅板块 1）**：
- 看：`ls _temp/反悔区/`；每批次一个目录 + `.manifest.jsonl`。
- 放回：按 manifest 的 `from/to` 原路 `Move-Item` 回去（**原位被占用即拒**）。
- 出清（硬删）：用户明确同意后 `Remove-Item -Recurse`；先确认批次是到期件。
- 板块 2/3/4 **默认不留反悔区**；要留退路用该域自建 `_temp/`，或先备份。

---

## 五、动作 03 · 整理（四板块）

**两截：文件与文件夹归位（板块 1/2/3）+ 经验记忆修剪（板块 4）。**

### A. 文件与文件夹归位（板块 1/2/3）
1. 来源：工作区散件 / `inbox` 滞留；外部根散件；本体四分区。
2. 判去向走 **Q0 + 四问**（见 `references/rules/01-OH-WorkSpace结构规范.md` §4）：
   - **Q0** 撞平台保留名（OH-Works / OH-媒体库 / 魔术卡）→ 就地不动。
   - **Q1** 本地活 → `projects/{名}/`；**Q2** 运维/产品线 → `<外部根>`；**Q3** 临时件 → `_temp/{时钟子目录}/`；**Q4** 说不清 → `inbox/`。
3. **外部根归位**：显式绝对路径、一次一根、各自入口件（`README.md` + `项目说明.md`）；散件落该域的归档位，不塞回工作区。
4. **唯一存底先判**：在 `projects`＋`storage/tools` 检索（grep 文件名+首行特征），零命中 → 判"不可再生/唯一存底" → 落 `projects/{项目}/docs/{原名}-待并入.md`，**绝不进一次性/反悔区/删除**。
5. **执行**：`storage/`、`projects/` 是保护区，我用 `exec_command`（FULL 域）搬运；外部根同样走 FULL 域；进 `inbox`/反悔区同用 `exec_command`。**搬前必出方案、必留痕。**
6. **撤销窗口**：归家后别急在原位放新文件（放回时"原位被占用即拒"）。
7. **关联同步（只改实际命中的引用）**：先 grep 一次旧路径；命中后按影响面处理。`rules.json`、`AGENTS.md`、cron prompt、项目入口、技能、挂载表或本体台账中确实含旧路径时才改对应位置；pinned 记忆和经验只在用户明确要求或相关事实确实过期时更新；git tag、历史、偏好和无关配置不因普通移动而改。
8. **共享根并发**：修改共享项目前用 `codex-optimizer` 的 `collaborate claim` 申明租约，完成后追加 `handoff` 并 `release`。两个 Agent 的 Git checkout、会话、私密记忆和凭据保持隔离。

### B. 经验记忆修剪（板块 4 · 知识法域）
1. 先现场盘点：`pinned.md` 字数、`experience/` 篇数与类数、`memory/summaries`、`daily`、`facts.db` 体积。
2. 按 `references/rules/07-经验与记忆整理规范.md` 的**九项操作**出方案：去重 / 合并 / 拆分 / 降权下沉 / 退役（取代标记）/ 删除 / 消冲突 / 类目治理 / 格式修复。
3. **通道优先级**：原生通道（`PUT /memories/compiled/*`、`pin_memory`/`unpin_memory`、`DELETE /memories`）＞ 文件面（**仅 `pinned.md` 与 `experience/*.md`**）＞ 人工。
4. **红线**：不手改 `memory.md`/`week.md`/`experience.md`（派生，会被覆盖）；不动 `facts.db` 的 `-wal/-shm`；**取代 ≠ 删除**——矛盾事实优先标失效、保留历史；证据不足一律保留。
5. 分层归位：关系事实→pinned；大主题→today/daily；"以后遇同类任务怎么做"→经验库或技能。

### C. 拓展 · 本体整理（板块 3）
- **卸载/停用**：只走 `extension_manager`（`kind=app|skill|recipe|connector`，`action=remove/disable`），不手删目录。
- **孤儿 `app-data/{id}`**：确认 id 不在台账、`apps/`、内置版三处 → 判孤儿，属黄门（确认后删、先退出 Hana）。
- **黄门可再生项**（`.cache/*`、`model-catalog`、`.ephemeral/*`、`artifacts/staging`）：出方案，人/许可脚本清（关应用后）。
- **红门**：只列名，说明为何不动。

---

## 六、工作区操作手册（怎么"用我自己"干活）

> 一切从"现场实测"出发，**只信盘出来的，不信记忆里的**。所有命令绝对路径。

**看根 / 找散件**
```powershell
$root='<工作区>'
Get-ChildItem -LiteralPath $root -Force | Select-Object Name,LastWriteTime,Length
```
白名单＝`projects/storage/inbox/_temp/个性化/.server/_tools/.optimize`（＋平台常驻户、`AGENTS.md` 等豁免）；白名单外的顶层项＝散件。

**算 `_temp` 超龄**（天数取自 `rules.json.tempLifecycle`）
```powershell
Get-ChildItem -LiteralPath "$root\_temp\截图" | ForEach-Object {
  [pscustomobject]@{ Name=$_.Name; AgeDays=[math]::Round(((Get-Date)-$_.LastWriteTime).TotalDays,1) } }
```

**找 junk / oversized**
```powershell
Get-ChildItem -LiteralPath $root -Recurse -Force -File |
  Where-Object { $_.Name -in @('Thumbs.db','desktop.ini','.DS_Store') -or $_.Length -gt 50MB } |
  Select-Object FullName,@{n='MB';e={[math]::Round($_.Length/1MB,1)}}
```

**搬进反悔区（软删，带 manifest）**
```powershell
$batch=(Get-Date -Format 'yyyyMMddHHmmss'); $bin=Join-Path $root "_temp\反悔区\$batch"
New-Item -ItemType Directory -Force -Path $bin | Out-Null
Move-Item -LiteralPath "<源绝对路径>" -Destination (Join-Path $bin "<扁平名>")
Add-Content -LiteralPath (Join-Path $bin '.manifest.jsonl') -Encoding UTF8 `
  -Value ('{"from":"<相对根路径>","to":"<扁平名>","ts":' + [DateTimeOffset]::UtcNow.ToUnixTimeMilliseconds() + '}')
```

**放回 / 出清**：按 `.manifest.jsonl` 原路 `Move-Item` 回去；出清＝用户同意后 `Remove-Item -Recurse -Force`。

**硬护栏（自己给自己上）**：单批 ≤30 项、体积 ≤200MB、涉及顶层 ≤2；超了就分批或请示。执行前批量 `Test-Path` 预检整批，失败项跳过，不再在搬运循环里逐件重验。

---

## 七、节奏与验收

### 7.1 节奏（照 04 §7 + 07 §8）

| 板块 | 频率 | 触发线 |
|---|---|---|
| **工作区** | **每日**巡检（定时任务） | 散件出现 / `_temp` 超龄 / `inbox` 滞留 >14 天 |
| **外部文件夹** | **每日**随治理任务只读巡检 ＋ **每季**深度盘点 | 多版 `dist*`、路径腐烂、大文件堆积、挂载根活跃度变化 |
| **拓展 · 本体** | **每月**一次，或长尾报红时触发 | 审计日志 / `trash` / 缓存体量异常；扩展差集 |
| **经验 · 记忆** | **每月**体量审计（pin/经验）＋ **每季**类目治理 | `pinned.md` 超字数上限；单条类过半；编译断档；Dream 连续失败 |

### 7.2 反馈验收（照 04 §6 ＋ 控制论闭环，动了就做一次）

1. **批量结果核验**：直接采用执行返回的成功、跳过和失败清单；只对失败或冲突项定向复查，不预先逐件检查整批。
2. **反馈重测**：执行后按同一口径重测本轮动过的传感器读数（浅层：根散件、超龄件、inbox 滞留；深层加分区体积、重复组、断链）。误差缩小保留动作，误差不变停用该规则，误差变大按 manifest 回滚并熔断。
3. **引用完整性**：只检查本轮实际搬移或改写的旧路径，命中归零即结束；不做全库扫描。
4. **应用健康**（仅本体）：清理后重启自检，确认台账、市场、模型目录能自愈。
5. **双环登记**：把本轮读数、目标、误差前后值与复发轮次写一行进 `.optimize/loop-ledger.jsonl`；同类漂移第 2 次复发提调阈值方案，第 3 次提审改规则。
6. **回滚演练**：每季度从反悔区恢复一件，验证回滚路径没坏，不计入日常任务。

> 报告格式固定三行：活跃体积、归档区体积、误差变化。有量化目标时逐轮报离目标还差多少，不达标就明说，不为报表重扫无关面。

---

## 八、落盘纪律（注入 `AGENTS.md` 的内容）

```markdown
## 一、工作区落盘
- Q0 撞平台保留名（OH-Works / OH-媒体库 / 魔术卡）→ 就地不动。
- Q1 本地工作台的项目 → projects/{名}/；Q2 运维/产品线 → <外部根>；Q3 有寿命临时件 → _temp/{时钟子目录}/；Q4 说不清 → inbox/。
- 顶层白名单：projects / storage / inbox / _temp / 个性化 / .server / _tools / .optimize（＋平台常驻户）。白名单外落笔视为违规。
## 二、交付铁律
- 只报路径不算交付：成果进会话走 stage_files；中间物落 _temp/jobs/{当日}-{会话 slug}/。
- 生成新文件时同轮声明走的是第几问。
## 三、三条禁止
- 不绕过"扫描→方案→确认"手动 mv / rm。
- 不动平台保留名目录（搬动即断链）。
- 不把 .hanako 本体件跨法域搬（本体路径即身份，只读）。
```

---

## 九、references 索引

**本 skill 自包含且无引擎**：装好即能用——`references/rules/` 内置完整规范（README + 01~08），`engine/rules.default.json` 内置默认规则。**规范来自 doctor 引擎时代，其中的 `doctor_*` 全是历史写法，本 skill 无引擎、一律换算为现场命令**（对照表见 `references/rules/README.md` 顶部「去引擎说明」）。权威源副本（`projects/hana-optimizer/docs/`）只作更新来源，不装也能跑。

按需读取，不要一次性全 load：

- `references/rules/README.md` + `01`~`08`——**内置的规范快照**（自包含）。**判任何去向/去留/节奏前先读对应那份。**
- `references/规则地图.md`——每份文档讲什么、何时读。
- `references/控制论闭环.md`——**反馈回路单一源**：传感器读数表、目标集、误差与增益熔断、双环升级、无损减体积四法、台账格式。先读，04/08/自动任务模板均引用它。
- `references/自动任务模板.md`——01 初始化里创建定时任务用的 prompt 模板。
- `references/通道与工具.md`——四板块的执行通道、记忆工具、`automation`、`extension_manager` 用法要点。
- `engine/rules.default.json`——**内置默认规则表**（init 时复制为 `<工作区>/.optimize/rules.json`）。
- 待落地草稿（已归档 `_drafts/`）：`_drafts/待办总表.md`、`_drafts/AGENTS.md（待落地）.md`、`_drafts/cron prompt修订草案（待落地）.md`、`_drafts/rules.json收编方案（待落地）.md`。

**快照与权威源同步（机制）**：内置 `references/rules/` 是"装即用"的底线；权威源（`projects/hana-optimizer/docs/`）更新后，用 `diff`/`grep` 比对两处同名文件，不一致就同步内置副本——**权威源是源，内置是镜像**，改动同批；镜像永不反向覆盖源。

> 规则与现场实测冲突时**以实测为准**；改规则要同批改 `<工作区>/.optimize/rules.json` 与内置规则文档。

---

## 十、版本沿革

| 日期 | 变更 |
|---|---|
| 2026-09-08 | 初版：优化大师（带引擎 App + skill 双形态） |
| 2026-09-27 | 工作区整库重置：新骨架（六格 + `storage/docs` + `inbox`） |
| 2026-10-09 19:31 | **去引擎**：删 `engine/cli.mjs`，SKILL.md 重写为纯 Agent 工作流 |
| 2026-10-09 21:15 | **多根化**：自动任务模板改为“动态读挂载表 + 按使用情况分级 + 外部根只读巡检”；白名单补 `_tools`/`.optimize` |
| 2026-10-09 22:00 | **删 App + 全量去引擎**：卸载 `app:hana-optimizer`、删 `app-data`；`references/rules` 01~08 全文清洗 `doctor_*` → 现场命令；4 份待落地稿归档 `_drafts/` |
| 2026-10-26 | **检查减负**：十步同步改为按命中同步；日常清理取消前后全量盘点和逐件复查；批量预检与一次定向验收；检查预算统一按任务分量执行 |
| 2026-12-14 | **闭环升级 v1.1.0**：新增 `references/控制论闭环.md`。执行后须反馈重测量化误差，复测不变停用、变大回滚熔断；同类漂移双环升级改阈值/审规则；新增活跃体积目标与无损减体积四法（去重/多版本归并没有删顶替）。检查预算保留，仅本轮指标加前后两次传感器读数 |
| 2026-12-14 | **全量重构 v1.2.0**：01~08 判定规则全部五元组化（触发读数→动作→增益上限→反馈验证→失败处置）：01 落点与时钟、02 三道门哨兵、03 格位纪律、04 十二类总表、05 去向与无损减体积、06 传感器契约、07 九项操作反馈、08 调度三档。事实清单（户型/通道/台账/机制）保留为被控对象描述；总纲新增底线 5「规则带反馈」 |
