# win-env-bootstrap

**Windows 换机环境引导：安装常用公开工具、检查环境缺口、按需修复。`core` 是通用换机内核，`dsh` 是可选专属层。**

> [English](README.en.md) · 中文 · 维护或修改前请读 [MAINTAINING.md](MAINTAINING.md)

## 这是什么

一台新装或刚重装的 Windows 上，把周围一圈公开工具补齐并自检：能用 winget / pip / npm 装的自动装，PATH 缺项补上，其余只出报告。检查分 18 段（含 `00` 人工前置），覆盖运行时、归档/媒体/浏览器/逆向工具、Python 包、系统配置、代理与自启、迁移完整性；DSH（DeepSeek Harness）用户再追加 DSH 本体、插件加载前置、工作区/人格/技能等专属段。

- **引导层**是 PowerShell 5.1 脚本（新机器没有 Node，Node 脚本跑不起来）。
- **详细体检**是 Node 脚本 `verify.mjs`，装完 Node 之后运行。
- **`core` 档**（A–F、I、J、K、N、O、P）不依赖任何 agent 框架，适用于任意用户和开发栈。
- **`dsh` 档**在 `core` 之上追加 `00`、`G`、`G2`、`H`、`L`、`M`，共 18 段。

## 边界：它做什么、不做什么

**会做**

- 用 winget 安装缺失的公开工具；按 `manifest.pythonPackages` 用 pip 补两套 Python 解释器的包；在已存在的工作区 `_tools\browser` 目录里 `npm i` 安装 puppeteer（前提见检查表）。
- 补 PATH 缺项、去重用户 PATH（改动前先备份，备份失败则不写）。
- 按需修复 DSH 插件加载前置（`-RepairG2`，`-Apply` 隐含）。
- 按 opt-in 开关生成代理启动器、注册计划任务、执行系统调优。
- 导出换机清单；输出中文报告和 `--json` 机器可读结果。

**不会做**

- **不装 DSH 本体**，也不拷 `~/.dsh`、工作区或 `profiles\desktop\node_modules`；这些是阶段一的人工前置（见下）。
- **不填凭据**。缺 `.credentials.yaml` 时只写一份仅含注释的模板；不读写宿主数据目录（`~/.dsh/storages`、`~/.dsh/sessions`）。
- **不改系统代理**；只提供给目标程序单独挂代理的启动器。
- **拿不到修复源时不修**：G2 的手工包来自宿主 `node_modules`，本地插件来自 `~/.dsh/plugins`；源不存在只报告。
- **只补缺，不升级**：已安装的 Node / Python 版本不满足要求时只报告，不自动升级（升级属于破坏性操作）。
- **`verify.mjs` 不做安装或修复**；它只读检查，并可写可写性探针文件（见「写入范围与回退」）。
- 不装 MSYS 里没有的 `which` / `df` / `du`；不改变系统代理；不负责阶段一。

## 档位：core 与 dsh

| 档位 | 适用对象 | 运行的段 |
|---|---|---|
| **core** | 任意换机用户、任意 agent/开发框架 | A、B、C、D、E、F、I、J、K、N、O、P（12 段） |
| **dsh** | DSH 用户（在 core 之上追加） | 全部 18 段：core 的 12 段 + 00、G、G2、H、L、M |

**自动探测**：找到 DSH 安装根（`DSH_ROOT` / 默认宿主位置）或 `~/.dsh`（`DSH_HOME`）时按 dsh 档跑全部 18 段，否则只跑 core 的 12 段；被跳过的段会在报告里提示。

**显式指定**

- `verify.mjs`：`--profile=core|dsh`，或环境变量 `DSH_MODULES`（含 `dsh` 时为全量，否则按 `core` 处理；仅在未传 `--profile` 时生效）。
- `bootstrap.ps1`：`-Profile Core|Dsh`；`DSH_MODULES=core` 可强制 core，其他取值走自动探测。
- `verify.mjs --only=<段名>`：点名即跑，不受档位过滤。

## DSH 用户：两阶段分工

| 阶段 | 谁做 | 内容 |
|---|---|---|
| **一（人工前置）** | 人 + 官方安装器 | 安装 DSH 本体；拷 `~/.dsh\`（含 `profiles\desktop\node_modules`）；拷工作区（含 `.agents\skills`、`knowledge\persona`）；填好 `.credentials.yaml`；显式设置工作区（`DSH_WORKSPACE` 或 `manifest.workspace.default`） |
| **二（本工具）** | `bootstrap.ps1`、`verify.mjs` | 补齐公开工具、补 PATH、修复 G2 加载前置、跑 18 段自检并出报告 |

阶段一未完成时，`00` 段和 `G` 段会报出硬缺口，后续的 G2 修复也可能因没有源而无法执行。`core` 档没有这一前置条件。

## 快速开始

在仓库目录（或解压/技能目录）下执行：

```powershell
# 1. 只探测，不写入
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\bootstrap.ps1 -Check

# 1.5 预览：按 -Apply 逻辑运行，每个写动作只打印 plan:
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\bootstrap.ps1 -DryRun

# 2. 安装缺失工具、补 PATH、修 G2（隐含 -RepairG2）
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\bootstrap.ps1 -Apply

# 3. 需要时追加：代理启动器 + 开机自启
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\bootstrap.ps1 -Apply -WithProxy

# 4. 需要时追加：对话存档计划任务
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\bootstrap.ps1 -Apply -WithScheduledTasks

# 5. 系统调优（逐项 opt-in）
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\tweaks.ps1 -List

# 6. 导出换机清单（winget export + 两套 pip list + npm 全局包）
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\bootstrap.ps1 -ExportInventory
```

安装完 Node 后运行详细自检：

```bash
node scripts/verify.mjs
node scripts/verify.mjs --json
```

**退出码**（`bootstrap.ps1` 与 `verify.mjs` 一致；`--json` 结果里的 `counts` 为 `hard` / `soft`）：`0` 无硬缺口且无提醒；`1` 有硬缺口（`bad`）；`2` 无硬缺口但有提醒（`warn`）；`verify.mjs --only=未知段` 返回 `64`。`tweaks.ps1` 未知 id 返回 `64`，执行失败返回 `1`。

**参数速查**

| 脚本 | 参数 | 作用 |
|---|---|---|
| `bootstrap.ps1` | `-Check`（默认） | 只探测，不写入；`-ExportInventory` 时额外写清单文件 |
| | `-DryRun` | 按 `-Apply` 判断逻辑走，所有写入改为打印 `plan:`；仍会探测已安装工具 |
| | `-Apply` | 安装缺失项、补/去重 PATH、修复 G2 |
| | `-RepairG2` | 只修插件加载前置（`-Apply` 已隐含） |
| | `-WithProxy` | 需配合 `-Apply`：写代理启动器 vbs 与 HKCU Run 项 |
| | `-WithScheduledTasks` | 需配合 `-Apply`：注册对话存档计划任务 |
| | `-DedupPath` | 对用户 PATH 去重（先备份） |
| | `-ExportInventory` / `-InventoryPath <目录>` | 导出清单；默认落点 `%USERPROFILE%\.dsh`（目录不存在时按脚本逻辑处理） |
| | `-Profile Core\|Dsh` | 覆盖档位自动探测 |
| | `-Workspace <路径>` | 覆盖工作区；优先级见「工作区与路径」 |
| | `-WingetTimeoutSec <秒>` | 单个 winget 安装的超时（默认 600；≤0 按 600 处理）；超时强杀 winget 并记警告继续 |
| `verify.mjs` | （无） | 按档位跑全部启用段 |
| | `--only=A,G2` | 只跑点名段（接受逗号分隔；未知段名退出 64） |
| | `--profile=core\|dsh` | 覆盖档位 |
| | `--no-selfcheck` | 跳过 M 段 selfcheck |
| | `--json` / `--jsonl` | 机器可读输出 |

## 18 段检查

`config/manifest.json` 的 `categories` 是分段与顺序的唯一清单；下表与 `scripts/checks/` 实际行为一致。`档` 列表示该段属于 `core` 还是 DSH 专属层；`verify.mjs` 的 `缺了怎么办` 指报告行为，`bootstrap.ps1 -Apply` 的实际动作写在「自动修复范围」。

| 段 | 档 | 查什么 | 缺失时的报告 / `-Apply` 行为 |
|---|---|---|---|
| 00 人工前置 | dsh | DSH 本体安装；`~/.dsh` 存在；工作区（含 `.agents\skills`、`knowledge\persona`）；凭据文件中至少一个 required key 有赋值；工作区已显式配置（`DSH_WORKSPACE` 或 `manifest.workspace.default`） | 只检查、只引导；blocking 项缺失计硬缺口。脚本不做阶段一 |
| A 核心运行时 | core | Node 24+、Python 3.12+、Git、`curl.exe`、winget、pnpm（PATH 或 DSH 自带解析）、rg、jq | Node/Python 缺失用 winget 安装；pnpm 无可用解析且有 npm 时 `npm i -g`；rg、jq 用 winget 安装（位于 C 段执行）；已装但版本不足只报告；`curl.exe`、winget 本体只报告 |
| B 归档工具 | core | 7-Zip 及其在 PATH（用户级/系统级都查） | 缺失用 winget 安装；已装但不在 PATH 则追加（先备份，备份失败不写） |
| C 媒体工具 | core | ffmpeg、ffprobe、yt-dlp、`magick`（ImageMagick） | 缺失用 winget 安装 ffmpeg、yt-dlp、ImageMagick；ffprobe 随 ffmpeg 提供，缺了给重装提示；ImageMagick 以 `magick` 调用（`convert` 会命中系统磁盘工具） |
| D 浏览器自动化 | core | Chrome 与 puppeteer（工作区 `_tools/browser/node_modules`） | Chrome 缺失用 winget 安装；仅当 `_tools\browser` 目录已存在且在可运行 npm 时在该目录 `npm i` 安装 puppeteer，目录不存在给警告 |
| E 逆向工具 | core | `frida` 命令 | 用系统 Python 的 pip 安装 `frida` 与 `frida-tools` 后复测；失败记警告 |
| F Python 包 | core | `manifest.pythonPackages.system` 的包（系统 Python）与 `manifest.pythonPackages.dshBundled`（仅 DSH 环境下的 DSH 自带 Python） | 按清单逐个 pip 安装两套解释器各自缺失的包 |
| G DSH 本体 | dsh | 宿主 exe、解包树与版本、`~/.dsh`、profile bundles、`.credentials.yaml` 是否存在、CLI shim 是否在用户 PATH | 只报告，不安装不改动 |
| G2 插件加载前置 | dsh | `@deepseek-ai` 5 个手工包（`dsh-compaction-basic` 需可解析且版本与宿主一致；junction 更便于跟随升级，同版本拷贝也可运行）；manifest 列出的本地插件；profile bundles 是否可解析（profile 或宿主）；`node:sqlite`；宿主目录可写性；win-bash payload 与 `~/.dsh/win-bash` 可写性；uv；Steam；profile 名；PowerShell 5.1 等 | 见「自动修复范围」。缺 `-RepairG2` 修复源、或 profile `node_modules` 缺失时只报告 |
| H 工作区 | dsh | 7 个目录（`tools`、`_tools`、`knowledge`、`reports`、`对话存档`、`_diag`、`archives`）；persona 四件套（`SOUL.md`、`IDENTITY.md`、`USER.md`、`MEMORY.md`）；`.agents/skills`；`_tools/pyb.cmd` 与 `_tools/pys.cmd`；脚本中写死的用户目录是否与当前用户匹配 | 工作区已存在时 `-Apply` 创建缺失目录；persona、技能库、pyb/pys 只报告 |
| I 系统配置 | core | Windows build ≥ 17763；持久化的有效执行策略（GPO/机器/用户级）；用户 PATH 重复项；DSH 计划任务及其动作文件是否存在；（bootstrap 另查）控制台代码页 | `-Apply`：执行策略为 Restricted/AllSigned 时把 CurrentUser 设为 RemoteSigned；用户 PATH 重复项去重（先备份，另可用 `-DedupPath`）；计划任务仅在 `-WithScheduledTasks` 时注册；代码页只提示 |
| J 网络 | core | 本地 `127.0.0.1:7897` 是否在监听 | 只提示（不负责改代理设置） |
| K 代理与自启 | core | `~/.dsh/start-dsh-proxy.vbs` 与 HKCU Run 项 `DSH` | `-WithProxy` + `-Apply` 时生成代理启动器（UTF-16LE 的 vbs）和 Run 项；否则只报告 |
| L 脚本可跑性 | dsh | 工作区 `tools/` 下 4 个脚本（`check-paths.mjs`、`check-skills.mjs`、`persona-lint.mjs`、`check-persona-context.mjs`）逐个 `node` 运行；对 `scripts/mcp/server.mjs` 做 MCP `initialize` 握手 | 只报告失败项与输出摘要 |
| M 总检 | dsh | 运行工作区的 `dsh-selfcheck`，以退出码判断 | 只报告；`--no-selfcheck` 可跳过 |
| N 技能级可选依赖 | core | exiftool、dotnet、`video-transcript-downloader` 的 node_modules、OSINT Python 依赖、Playwright 浏览器、agent-reach；DSH 环境下另查 `DSH_SOUL_DATABASE`、ChatTrace、TTS 端点 | 全部为 `info`，不阻断、不修复（bootstrap 在 C 段会用 winget 安装 exiftool、dotnet） |
| O 系统环境 | core | Defender 实时防护与排除项、w32time、中文字体 `msyh.ttc`、LongPathsEnabled、C: 剩余空间（≥20 GB 为通过，10–20 GB 为提醒，<10 GB 为硬缺口） | 只报告 |
| P 环境完整性与迁移 | core | 本地 LISTENING 端口、DSH 进程数（单实例）、非主流根证书、工作区 ACL 的拒绝写入项与完整性标签、工作区实写测试；DSH 环境下另查 `DSH_WE_DATA_DIR`、`AGENTS.md` 与 persona 源时间、Run 项启动器是否存在 | 只报告；实写测试会临时写入并删除一个探针文件 |

## 自动修复范围与写入清单

**`bootstrap.ps1 -Apply` 实际安装的工具**（以 `manifest.json` 为准；winget 安装带 `--silent --disable-interactivity`，并由 `-WingetTimeoutSec` 控制超时）：Node、Python、Git、7-Zip、ffmpeg、yt-dlp、ImageMagick、Chrome、pnpm（无可用自带解析时用 `npm i -g`）、rg、jq、exiftool、dotnet；puppeteer 仅在 `_tools\browser` 存在时安装。Python 包来自 `manifest.pythonPackages`：系统 Python 的 `pillow`、`pyyaml`、`frida`、`frida-tools`、`pycryptodome`、`pycryptodomex`、`zstandard`、`silk-python`，以及 DSH 自带 Python 的 `numpy`、`pandas`、`openpyxl`、`pillow`、`lxml`（仅在 DSH 档启用时）。

**G2 修复（`-RepairG2`，`-Apply` 隐含）**

- 从宿主 `node_modules` 拷贝缺失的 `@deepseek-ai` 手工包；`dsh-compaction-basic` 在目标缺失且源存在时建 junction。
- 已存在但**不是 junction** 的 `dsh-compaction-basic`（同版本或旧链接）会重新链接，并把原目录保留为 `.bak`；这属于「已有也动」的例外。
- 按 `manifest.g2.localPlugins` 从 `~/.dsh/plugins` 拷贝本地插件；公开仓库此列表默认为空，需自行填写。
- `.credentials.yaml` 缺失且 `~/.dsh` 已存在时，写入只有注释、没有任何值的模板。
- 缺少宿主源或 profile `node_modules` 时跳过对应修复并报告；win-bash payload、soul schema 等只提示，不改宿主数据。

**其他写入**

| 写入 | 触发 | 备份/回退 |
|---|---|---|
| 用户 PATH 追加缺项 | `-Apply` 补 PATH 时 | 写前备份到 `%USERPROFILE%\.dsh\path-backup-<时间戳>.txt`，保留最新 10 份；备份失败则不写 |
| 用户 PATH 去重 | `-Apply` 或 `-DedupPath` | 写前备份到 `%USERPROFILE%\.dsh\path-dedup-<时间戳>.txt`，保留最新 10 份；备份失败则不写 |
| 执行策略（CurrentUser） | `-Apply` 且有效策略为 Restricted/AllSigned | 改为 RemoteSigned；可用 `Set-ExecutionPolicy -Scope CurrentUser` 改回 |
| 工作区缺失目录 | `-Apply` 且工作区存在 | 手动删除新建的空目录 |
| G2 修复产物 | `-Apply` / `-RepairG2` | 脚本在结束时打印本次 G2 变更清单与配对回滚命令；通常为删除新建的 junction/拷贝包，或还原 `.bak` |
| 代理启动器 vbs + HKCU Run 项 `DSH` | `-Apply -WithProxy` | 删除 `HKCU:\Software\Microsoft\Windows\CurrentVersion\Run` 下的 `DSH` 值及 vbs |
| 计划任务 | `-Apply -WithScheduledTasks` | `Unregister-ScheduledTask -TaskName <任务名> -Confirm:$false`（任务名见脚本输出） |
| 清单导出文件 | `-ExportInventory` | 默认写到 `%USERPROFILE%\.dsh\inventory-<时间戳>.json` 与 `inventory-<时间戳>-winget.json`（`-InventoryPath` 可改目录） |

**`verify.mjs` 的写入**：仅在测试可写性时写临时探针并删除——`g2-plugin-prereq.js` 在宿主应用目录和 `~/.dsh/win-bash`（必要时先创建该目录）各写一个探针，`p-integrity-migration.js` 在工作区写一个探针；均用 `finally` 删除。除这些探针与可能的 `~/.dsh/win-bash` 目录创建外，`verify.mjs` 不修改系统。

**`-DryRun`**：走 `-Apply` 的判断流程，但所有写动作改为打印 `plan:`，不执行安装与写入；它仍会探测当前已安装工具。**`-Check`**：只探测，不写入；与 `-ExportInventory` 同用时才写清单文件。

## 系统调优（tweaks，可选）

清单在 `config/manifest.json` 的 `tweaks[]`。**逐项启用；回退是固定的反向操作，不是快照还原**——若原值不是脚本假设的默认值，回退后不会回到你原来的自定义值。

| id | 作用 | 反向操作 | 权限 | 缺失/未知时 |
|---|---|---|---|---|
| `longpaths` | `LongPathsEnabled=1` | 设回 0 | 管理员 | 探测注册表值 |
| `power-highperf` | 激活高性能电源计划 | 切回平衡（GUID `381b4222-f694-41f0-9685-ff5bb260df2e`） | 普通 | 按 GUID 探测 |
| `gamebar-off` | 关闭 Game Bar 后台录制（HKCU） | 设回 1 | 普通 | 探测注册表值 |
| `defender-exclusions` | 为工作区/DSH 相关目录添加 Defender 排除项 | 移除这些排除项 | 管理员 | 探测失败报 `unknown` |
| `hiberfil-off` | `powercfg /hibernate off` | `powercfg /hibernate on` | 管理员 | — |

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\tweaks.ps1 -List
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\tweaks.ps1 -Apply gamebar-off
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\tweaks.ps1 -Revert gamebar-off
```

`-List` 仅探测。管理员项在非管理员会话中报失败并跳过；未知 id 退出 `64`，执行失败退出 `1`。探测不到真实状态时报 `unknown`，不猜测。

## 换机流程（DSH 用户）

1. 用官方安装器安装 DSH 本体。
2. 手工拷贝工作区目录与 `~/.dsh\`（必须包含 `profiles\desktop\node_modules`）。漏掉手工包和本地插件，`pnpm install` 补不回来；G2 段会因此报硬缺口。
3. `bootstrap.ps1 -Check` 看缺口；`bootstrap.ps1 -DryRun` 预览；`bootstrap.ps1 -Apply` 安装与修复。
4. 重新打开终端（或重启 DSH），使新 PATH 生效；运行 `node scripts/verify.mjs`（DSH 数据齐全后按 dsh 档看 18 段）。
5. 对残留的 `00`/`G`/`H` 缺口按报告指引人工补齐；`-WithProxy` / `-WithScheduledTasks` 按需追加。

**已知的前提**：`verify.mjs` 需要 Node（由 `bootstrap.ps1 -Apply` 安装 Node 后可用）；`bootstrap.ps1` 需要 PowerShell 5.1 与 winget 才能自动安装；没有 winget 时退化为手工安装提示。

## 工作区与路径

`bootstrap.ps1` 与 `verify.mjs` 的工作区解析顺序一致：`-Workspace` 参数（仅 bootstrap 支持） > `DSH_WORKSPACE` 环境变量 > `manifest.workspace.default`（公开仓库为空） > 内置兜底 `C:\DSH空间`。`DSH_HOME` 可覆盖 `~/.dsh`。未设置时 `00` 段会把「未显式配置工作区」作为缺口提示；路径不存在时 H 段报告 `工作区不存在: …`。环境变量 `DSH_WORKSPACE` 与 `DSH_HOME` 也是模拟裸机环境（验证新机行为）的入口。

## 换机清单导出与挂起重启

`bootstrap.ps1 -ExportInventory` 导出 winget export、两套 Python 的 pip list 与 npm 全局包到 `%USERPROFILE%\.dsh\inventory-<时间戳>.json`，winget 部分另存为 `inventory-<时间戳>-winget.json`；`-InventoryPath` 可改输出目录。

`-Check` / `-Apply` 开头会探测挂起重启来源（PendingFileRenameOperations、CBS、Windows Update）；检测到会提示先重启再重跑。`-ExportInventory` 的调用前预探测未实现，导出失败由脚本内异常处理兜底。

## 验证状态与支持范围（2026-12-17 复核）

| 环境 | 状态 |
|---|---|
| Windows 10 x64 19045（本机，已装 DSH） | 2026-12-17 实跑 `bootstrap.ps1 -Apply` 与两次 `verify.mjs`；`verify --profile=core` 最终结果：硬缺口 0、提醒 2（puppeteer 缺失；无 DSH 相关计划任务）。`node --test "tests/**/*.test.mjs"`：134/134 通过。`smoke.ps1` 本机未在本次复核重跑 |
| Windows 11 x64 | 本轮未在 Windows 11 实机上运行 `-Apply`；CI 在 windows-2022 与 windows-latest 上执行只读检查、测试与语法校验（不运行 `-Apply`、不实际安装） |
| Windows 10 1809+ x64 | 受 I 段 build ≥ 17763 检查约束；未在 1809 实机验证 |
| ARM64 / 离线 / 无 winget | 未验证；无 winget 时自动安装退化为手工安装提示 |
| macOS / Linux | 不支持 |
| 真机裸机端到端 | 验证清单见 [docs/裸机验证清单.md](docs/裸机验证清单.md)；尚未归档一次完整的裸机运行记录 |

**CI 实际做的事**：在 windows-2022 与 windows-latest 上运行 `node --test "tests/**/*.test.mjs"`、安装 Pester ≥5 并运行 `tests-ps`、对脚本执行 `node --check`、用 PowerShell Parser 解析 `bootstrap.ps1` 与 `smoke.ps1`、断言 `bootstrap.ps1 -Check` 退出码在 {0,1,2}、运行 `smoke.ps1`。CI 不执行 `bootstrap.ps1 -Apply`，也不在真实环境安装工具。本机 Pester 为 3.4.0（低于 5.0），`tests-ps` 的 30 例由 CI 运行。

## 已知限制

- 真机裸机全流程验证仍缺（见上）。
- 非标准安装路径（非 C 盘等）、非管理员会话下的机器级安装、ARM64、无 winget 环境未实测。
- `Get-CmdVersion` 可能把带 banner 的工具输出首行当版本串（展示层问题，不影响判断）。
- G2 修复的半自动回滚：脚本打印变更清单和回滚命令，但不自动校验回滚；`dsh-compaction-basic` 重链前保留 `.bak`。
- G2 修复源（宿主 `node_modules` 与 `~/.dsh/plugins`）必须先从旧机拷来；两处皆空时需另行从 npm 获取包。
- `MCP tool_run` / `env_repair` 等写操作未实现；MCP 服务器只读（`env_status`、`tool_discover`、`tool_resolve`）。
- `00` 段与 `H` 段的工作区检查范围有重叠，有意不合并（前者查人工前置是否到位，后者查内容完整性）。

## 作为技能使用

将整个目录放入工作区技能目录，即可被识别（DSH 以及兼容 `SKILL.md` frontmatter 的 agent 框架）：

```
<工作区>\.agents\skills\win-env-bootstrap\
```

之后用「装环境」「换电脑」「bootstrap」等触发。也可以不装成技能，直接运行 `scripts\` 下的脚本。

## 仓库文档

- [SKILL.md](SKILL.md)：agent 触发与执行手册（检查表、参数、坑、迁移流程、MCP）。
- [MAINTAINING.md](MAINTAINING.md)：维护交接（文件地图、不变量、测试与 CI、变更检查清单、已知缺陷）。
- [docs/维护日志.md](docs/维护日志.md)：按时间倒序的维护记录；[docs/](docs/) 下另有历次审计报告归档（历史文档，不作为当前行为依据）。

## License

MIT
