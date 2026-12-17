---
name: win-env-bootstrap
description: 通用 Windows 换机内核 + 可选 DSH 专属层：把新机常用公开工具装齐并自检，十八类检查。说「装环境」「换电脑」「新机器」「环境没配」「bootstrap」「一键配环境」时触发。core 档不依赖任何 agent 框架，任意用户可用；DSH 用户自动追加专属层（装本体/拷工作区/填凭据仍是人工前置）。能自动装的只有一部分，其余只报告；PATH 缺项自动补、重复项自动去重（先备份）。
---

# win-env-bootstrap · Windows 换机环境引导

> 2026-11-18 起草，2026-11-19 建仓（原名 dsh-env-bootstrap，2026-11-20 随 core/dsh 分层更名）；2026-12-17 修复 winget 超时等 7 处问题并重构文档。
> 定位：**通用 Windows 换机内核**——core 档补公开工具并自检，任何用户/框架可用；dsh 档追加 DSH 专属层。
> 用户文档 [README.md](README.md)；维护者必读 [MAINTAINING.md](MAINTAINING.md)；维护记录 [docs/维护日志.md](docs/维护日志.md)。

## 档位与自动探测

| 档 | 适用对象 | 段 |
|---|---|---|
| **core** | 任意换机用户、任意 agent/开发框架 | A–F、I、J、K、N、O、P（12 段） |
| **dsh** | DSH 用户（core 之上追加） | 全部 18 段：core 的 12 段 + 00、G、G2、H、L、M |

- 自动探测：存在 DSH 安装根或 `~/.dsh`（`DSH_HOME`）时跑 dsh 全量，否则 core。
- 显式覆盖：`bootstrap.ps1 -Profile Core|Dsh`；`verify.mjs --profile=core|dsh`。环境变量 `DSH_MODULES`：verify 中要求包含 `dsh` 才是全量，否则按 core；bootstrap 仅识别 `DSH_MODULES=core` 关闭 DSH 段。
- `verify.mjs --only=<段名>` 点名即跑，不受档位过滤。

## 执行流程（给 agent）

1. 先认环境：是否有 DSH（宿主/`~/.dsh`）、工作区在哪、是否管理员、当前 PowerShell 是否为 5.1。
2. 只读探测：
   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File <技能目录>\scripts\bootstrap.ps1 -Check
   # 预览 -Apply 的判断逻辑（写动作只打印 plan:，不动手）
   powershell -NoProfile -ExecutionPolicy Bypass -File <技能目录>\scripts\bootstrap.ps1 -DryRun
   ```
3. 需要修复时执行 `-Apply`（隐含 `-RepairG2`），按需加 `-WithProxy` / `-WithScheduledTasks`；不要把 `-Apply` 的重试交给 `-DryRun`。
4. 重开终端后跑详细自检：
   ```bash
   node <技能目录>/scripts/verify.mjs
   node <技能目录>/scripts/verify.mjs --json
   ```
5. 退出码 `0` 全过 / `1` 硬缺口 / `2` 可运行但有提醒；按报告处理无法自动修复的项（人工前置、缺修复源等）。

**不要做的事**

- 不代替官方安装器装 DSH 本体；不拷 `~/.dsh`、工作区、`profiles\desktop\node_modules`；不填凭据。
- 不修改 `~/.dsh\storages`、`~/.dsh\sessions` 等宿主数据；不改系统代理。
- 不自动升级已安装但版本偏低的 Node / Python；不安装拿不到修复源的 G2 项。
- 不把 `verify.mjs` 当写操作工具：它只做只读检查与可写性探针（探针用后删除，必要时创建 `~/.dsh/win-bash` 目录）。

## 参数速查

### bootstrap.ps1

| 参数 | 作用 |
|---|---|
| `-Check` | 只探测，不写入（默认；`-ExportInventory` 会额外写清单） |
| `-DryRun` | 按 `-Apply` 逻辑走，每个写动作只打印 `plan:`；仍会探测已安装工具 |
| `-Apply` | 装缺失工具、补/去重 PATH、修复 G2（隐含 `-RepairG2`） |
| `-RepairG2` | 只修插件加载前置：5 个手工包、junction、按 `manifest.g2.localPlugins` 拷本地插件、凭据注释模板 |
| `-WithProxy` | 需配合 `-Apply`：生成代理启动器 vbs 并写 HKCU Run 项 |
| `-WithScheduledTasks` | 需配合 `-Apply`：注册对话存档计划任务 |
| `-DedupPath` | 用户 PATH 去重（先备份） |
| `-ExportInventory` / `-InventoryPath <目录>` | 导出换机清单到 `~/.dsh`（或指定目录） |
| `-Profile Core\|Dsh` | 覆盖档位自动探测 |
| `-Workspace <路径>` | 指定工作区：参数 > `DSH_WORKSPACE` > `manifest.workspace.default`（公开库为空） > 内置 `C:\DSH空间` |
| `-WingetTimeoutSec <秒>` | 单个 winget 安装的超时（默认 600；≤0 按 600）；超时强杀并记警告后继续 |

退出码：`0` 全过 / `1` 硬缺口 / `2` 仅有提醒。

### verify.mjs

| 参数 | 作用 |
|---|---|
| （无） | 按档位跑全部启用段，输出中文报告 |
| `--only=A,G2` | 只跑指定段（点名即跑，不受档位过滤；未知段名退出 64） |
| `--profile=core\|dsh` | 覆盖档位 |
| `--no-selfcheck` | 跳过 M 段 selfcheck |
| `--json` / `--jsonl` | 机器可读输出；`counts` 为 `hard` / `soft` |

## 18 段检查

`config/manifest.json` 的 `categories` 是分段与顺序的唯一来源。下表描述脚本实际行为（core / dsh 归属见「档」列；`-Apply` 动作以「自动修复」为准）。

| 段 | 档 | 查什么 | 缺失时行为 |
|---|---|---|---|
| 00 人工前置 | dsh | DSH 本体、`~/.dsh`、工作区（`.agents\skills`、`knowledge\persona`）、凭据至少一个 required key 有赋值、工作区显式配置 | 只检查、只引导，blocking 项计硬缺口；不做阶段一 |
| A 核心运行时 | core | Node 24+、Python 3.12+、Git、`curl.exe`、winget、pnpm（PATH 或 DSH 自带）、rg、jq | winget 装 Node/Python/Git、rg/jq（C 段执行）；pnpm 无可用自带解析且有 npm 时 `npm i -g`；已装旧版只报告；curl.exe、winget 本体只报告 |
| B 归档工具 | core | 7-Zip 及 PATH（用户级/系统级） | winget 安装；装了不在 PATH 则追加（先备份，失败不写） |
| C 媒体工具 | core | ffmpeg、ffprobe、yt-dlp、`magick` | winget 装 ffmpeg、yt-dlp、ImageMagick；ffprobe 缺了给 Gyan.FFmpeg 重装提示；用 `magick` 调用 |
| D 浏览器自动化 | core | Chrome、puppeteer（`_tools/browser/node_modules`） | winget 装 Chrome；仅当 `_tools\browser` 存在且有可用 npm 时在该目录 `npm i` 装 puppeteer，目录不存在给警告 |
| E 逆向工具 | core | `frida` | 用系统 Python 的 pip 装 `frida` + `frida-tools` 后复测 |
| F Python 包 | core | `manifest.pythonPackages.system`（系统 Python）与 `.dshBundled`（仅 DSH 档的 DSH 自带 Python） | 用 pip 分别补两套解释器的缺失包 |
| G DSH 本体 | dsh | 宿主 exe、解包树与版本、`~/.dsh`、profile bundles、凭据文件是否存在、CLI shim 是否在用户 PATH | 只报告 |
| G2 插件加载前置 | dsh | 5 个 `@deepseek-ai` 手工包（`dsh-compaction-basic` 需可解析且版本与宿主一致；junction 优先，同版本拷贝也可运行）、本地插件清单、profile bundles、`node:sqlite`、宿主可写性、win-bash payload 与缓存可写性、uv、Steam、profile 名、PowerShell 5.1 | 见「自动修复与环境限制」；缺源或 profile `node_modules` 缺失时只报告 |
| H 工作区 | dsh | 7 个目录（`tools`、`_tools`、`knowledge`、`reports`、`对话存档`、`_diag`、`archives`）、persona 四件套、`.agents/skills`、`_tools/pyb.cmd` 与 `pys.cmd`、写死的用户目录是否匹配当前用户 | 工作区存在时 `-Apply` 补建缺失目录；其余只报告 |
| I 系统配置 | core | Windows build ≥ 17763、持久化有效执行策略、用户 PATH 重复项、DSH 计划任务及其动作文件（bootstrap 另查代码页） | `-Apply`：Restricted/AllSigned → CurrentUser RemoteSigned；用户 PATH 去重（先备份，可用 `-DedupPath`）；计划任务仅 `-WithScheduledTasks` 时注册；代码页只提示 |
| J 网络 | core | 本地 `127.0.0.1:7897` 是否监听 | 只提示 |
| K 代理与自启 | core | `~/.dsh/start-dsh-proxy.vbs` 与 HKCU Run 项 `DSH` | `-WithProxy` + `-Apply` 时生成（vbs 为 UTF-16LE）并写 Run 项 |
| L 脚本可跑性 | dsh | 工作区 `tools/` 下 4 个脚本逐个 node 运行；MCP `initialize` 握手 | 报告失败项与输出摘要 |
| M 总检 | dsh | 运行 `dsh-selfcheck`，以退出码判断（`0` 才算过） | 只报告；`--no-selfcheck` 跳过 |
| N 技能级可选依赖 | core | exiftool、dotnet、`video-transcript-downloader` 的 node_modules、OSINT 依赖、Playwright 浏览器、agent-reach；DSH 档另查 `DSH_SOUL_DATABASE`、ChatTrace、TTS 端点 | 全为 `info`，不阻断、不修复；bootstrap 在 C 段用 winget 装 exiftool、dotnet |
| O 系统环境 | core | Defender 实时防护与排除项、w32time、`msyh.ttc`、LongPathsEnabled、C: 剩余空间（≥20 GB 通过，10–20 GB 提醒，<10 GB 硬缺口） | 只报告 |
| P 环境完整性与迁移 | core | 本地 LISTENING 端口、DSH 进程数（单实例）、非主流根证书、工作区 ACL（拒绝写入项与完整性标签）、工作区实写测试；DSH 档另查 `DSH_WE_DATA_DIR`、AGENTS.md 与 persona 源时间、Run 项启动器 | 只报告；实写探针会创建后删除 |

## 自动修复与写入范围

`bootstrap.ps1 -Apply` 会安装的工具（以 `manifest.json` 为准）：Node、Python、Git、7-Zip、ffmpeg、yt-dlp、ImageMagick、Chrome、pnpm（无自带解析时 `npm i -g`）、rg、jq、exiftool、dotnet；puppeteer 仅在 `_tools\browser` 存在时安装。系统 Python 包：`pillow`、`pyyaml`、`frida`、`frida-tools`、`pycryptodome`、`pycryptodomex`、`zstandard`、`silk-python`；DSH 自带 Python 包：`numpy`、`pandas`、`openpyxl`、`pillow`、`lxml`（仅 DSH 档）。

G2 修复（`-RepairG2`，`-Apply` 隐含）：从宿主 `node_modules` 拷缺失的 5 个手工包；`dsh-compaction-basic` 缺失且源存在时建 junction；已存在但不是 junction 的 `dsh-compaction-basic` 会重新链接并保留 `.bak`（这是「只补缺」的例外）；按 `manifest.g2.localPlugins` 从 `~/.dsh/plugins` 拷本地插件（公开库清单默认空）；`.credentials.yaml` 缺失且 `~/.dsh` 存在时写仅注释模板；win-bash、soul schema、宿主缺失只提示。

其他写入与回退：

| 写入 | 触发 | 备份/回退 |
|---|---|---|
| 用户 PATH 追加 | `-Apply` 补 PATH | 写前备份到 `~/.dsh/path-backup-<时间戳>.txt`（保留最新 10 份）；备份失败则不写 |
| 用户 PATH 去重 | `-Apply` / `-DedupPath` | 写前备份到 `~/.dsh/path-dedup-<时间戳>.txt`（保留最新 10 份）；备份失败则不写 |
| 执行策略 CurrentUser | `-Apply` 且有效值 Restricted/AllSigned | 改为 RemoteSigned |
| 缺失工作区目录 | `-Apply` 且工作区存在 | 手动删除新建目录 |
| G2 修复产物 | `-Apply` / `-RepairG2` | 结束时打印变更清单与回滚命令；通常删新建 junction/拷贝包或还原 `.bak` |
| 代理 vbs + Run 项 `DSH` | `-Apply -WithProxy` | 删除 Run 项和 vbs |
| 计划任务 | `-Apply -WithScheduledTasks` | `Unregister-ScheduledTask -TaskName <任务名> -Confirm:$false` |
| 清单导出 | `-ExportInventory` | 写到 `~/.dsh/inventory-<时间戳>.json` 与 `-winget.json` |

`verify.mjs` 只写可写性探针（`g2-plugin-prereq.js` 在宿主应用目录和 `~/.dsh/win-bash`，必要时先创建该目录；`p-integrity-migration.js` 在工作区），均删除。

`-Check` 只探测；`-DryRun` 走 `-Apply` 判断逻辑但所有写入改为打印 `plan:`；`-ExportInventory` 额外写清单。

## 系统调优（tweaks，可选）

清单在 `manifest.tweaks[]`：`longpaths`（管理员）、`power-highperf`、`gamebar-off`、`defender-exclusions`（管理员）、`hiberfil-off`（管理员）。回退是固定反向操作（如长路径设回 0、电源计划切回平衡 GUID `381b4222-f694-41f0-9685-ff5bb260df2e`、休眠 `powercfg /hibernate on`），不是快照还原。`tweaks.ps1 -List` 仅探测；`-Apply <id|all>` / `-Revert <id|all>`；未知 id 退出 64，失败退出 1；未知状态报 `unknown`。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File <技能目录>\scripts\tweaks.ps1 -List
powershell -NoProfile -ExecutionPolicy Bypass -File <技能目录>\scripts\tweaks.ps1 -Apply gamebar-off
powershell -NoProfile -ExecutionPolicy Bypass -File <技能目录>\scripts\tweaks.ps1 -Revert gamebar-off
```

## DSH 用户两阶段与换机流程

| 阶段 | 谁做 | 内容 |
|---|---|---|
| 一（人工前置） | 人 + 官方安装器 | 装 DSH 本体；拷 `~/.dsh\`（含 `profiles\desktop\node_modules`）；拷工作区（含 `.agents\skills`、`knowledge\persona`）；填 `.credentials.yaml`；显式设工作区 |
| 二（本工具） | `bootstrap.ps1` + `verify.mjs` | 装公开工具、补 PATH、修 G2、跑 18 段自检 |

换机步骤：1）官方安装器装 DSH；2）拷工作区与 `~/.dsh\`（**别漏 `profiles\desktop\node_modules`**，5 个手工包与本地插件 `pnpm install` 补不回来）；3）`bootstrap.ps1 -Check` / `-DryRun` / `-Apply`；4）重开终端，`node scripts/verify.mjs`；5）按报告补齐 `00`/`G`/`H` 中无法自动处理的缺口。

## G2 加载期风险（修不了就没有源）

这些不是「功能缺失」，是加载期直接 `throw`，DSH 起来多个预设一起挂：

1. `@deepseek-ai/dsh-compaction-basic` 版本必须与宿主一致；不一致可能导致 `compactNow` 缺失（判红）。junction 最稳，同版本目录拷贝也能运行（不是 junction 记 info）。
2. profile 的 `@deepseek-ai/` 下 5 个包是手工放的（cosmokit、dsh-compaction、dsh-compaction-basic、dsh-compaction-tool-result-pruner、schemastery），不在 dependencies 里。
3. 本地插件是拷贝不是符号链接（清单 `manifest.g2.localPlugins`，作者机 4 个，公开库默认留空）；只拷 `~/.dsh` 不带 `node_modules` 会缺。
4. 会改宿主文件的插件需要能写宿主安装目录；Program Files 下非管理员无法落补丁。
5. 用 SQLite 的插件有 schema 版本硬门；`user_version` 高于插件支持值会 throw。
6. 修复源要求：宿主 `resources\app\dsh\node_modules` 与 `~/.dsh/plugins` 必须先从旧机拷来。

## 也是静默失败的依赖（不报错、功能没了）

WorkBuddy App 未登录、ffmpeg 缺失（WE 抽帧）、WE 本体未装（空列表）、`OPENCODE_GO_API_KEY` 未设、PowerShell 5.1 被卸（toast 失败）、TTS 外网 WSS 不通、bridge-next 的 uv 或 15 个 pip 包缺失。

静默失败相关判断在 verify 中的归属：WorkBuddy 登录、ffmpeg、WE 本体、`OPENCODE_GO_API_KEY` 等属于 DSH 侧 L/M/N/P 的用户环境项，报告里按对应段查看，不在安装段自动修复。

## 踩过的坑（脚本已处理，修改代码前先看）

1. `$args` 是 PowerShell 自动变量——当函数参数名会破坏 `& $exe $args`。
2. `curl` 在 PS 5.1 是 `Invoke-WebRequest` 别名——必须写 `curl.exe`。
3. 中文字面量在 `-File` 模式下乱码——`bootstrap.ps1` 保持纯 ASCII，用码点拼中文。
4. `Get-Command python` 可能返回数组——取第一项。
5. `.cmd` / `.bat` 不能用 `execFileSync` 直接调用——Node 需要 `shell: true`。
6. `$env:TEMP` 在 `-File` 模式下可能为空——备份用固定位置。
7. MSYS bash 会吃反斜杠——传路径给 node 用正斜杠。
8. 加速器会抢系统代理——只给目标程序单独挂代理。
9. 自启路径必须 ASCII——注册表里的中文路径可能失效。
10. `-split` 只返回一条时是 String 不是数组——`($parts + $dir)` 会糊成一整条 PATH，必须 `@()` 包裹。
11. `Set-Content -Encoding ASCII` 写中文变 `?`——VBS 路径含中文会静默失效。
12. `-or $out` 会把报错当已装——Store 的 python 桩退出码 9009 被误判为已装。
13. `Get-ExecutionPolicy -Scope CurrentUser` 常是 `Undefined`——要读持久化的生效值。
14. 只查用户 PATH 会误报——7-Zip 选「所有用户」时只写机器级 PATH。
15. `convert` 在 Windows 命中系统磁盘工具——ImageMagick 必须查 `magick`。
16. DSH 自带 pnpm / python，系统里没有不算缺口——运行时在 `resources/runtime/primary-runtime/dependencies/`。
17. `run()` 不能把非零退出当没装——很多 CLI 的 `--version` 返回非 0。
18. `-Encoding UTF8` 写的 `.vbs` 带 BOM，wscript 报无效字符——必须 `-Encoding Unicode`（UTF-16LE）。
19. `fs.accessSync(W_OK)` 在 Windows 不查 ACL——可写性必须实写临时文件再删。
20. 带 `-ExecutionPolicy Bypass` 的进程里 `Get-ExecutionPolicy` 永远返回 Bypass——要读注册表中的持久化值。
21. junction 不是硬要求——判据是版本与宿主一致且可解析、`compactNow` 是函数。
22. profile 目录名必须匹配 `^[a-zA-Z0-9_-]{1,80}$`——「工作」之类的名字可能让插件加载 throw。
23. win-bash payload 自带约 16 MB MSYS 文件——挂载前校验 `checksums.sha256`；缓存目录 `~/.dsh/win-bash` 必须可写。
24. bridge-next 使用包内自带的 uv（`@dataiku/uv-win32-x64`），系统 PATH 有无不是关键。
25. 2026-12-17：winget 可能长时间挂起——`-WingetTimeoutSec` 用 `Start-Process` + `WaitForExit(ms)` 超时强杀并继续；安装后不能只看退出码，要复测命令能否解析。
26. 2026-12-17：试运行/检查顺序必须早于副作用定义——`-DryRun` 生效前须先确定 `$doApply` 与 `$doG2`。

## 工作区、环境变量与清单导出

- 工作区解析顺序（两套实现保持一致）：`-Workspace`（仅 bootstrap） > `DSH_WORKSPACE` > `manifest.workspace.default`（公开库为空） > 内置 `C:\DSH空间`。`verify.mjs` 不支持 `-Workspace` 参数。
- `DSH_HOME` 覆盖 `~/.dsh`；枚举/裸机模拟可用这两个环境变量。
- `-ExportInventory` 导出 winget export、两套 pip list、npm 全局包到 `~/.dsh/inventory-<时间戳>.json` 和 `inventory-<时间戳>-winget.json`；`-InventoryPath` 改目录；调用前预探测未实现，异常由 try/catch 兜底。
- `-Check` / `-Apply` 开头探测挂起重启（PendingFileRenameOperations / CBS / Windows Update），有则提示重启后重跑。

## MCP（只读）

`scripts/mcp/server.mjs` 是 stdio MCP server，只读，不安装、不改 PATH、写操作未实现。

| 工具 | 作用 |
|---|---|
| `env_status` | 全量体检结果（等价 `verify.mjs --json`），18 段逐条状态 |
| `tool_discover` | 按 capability 查工具（如 `media:probe` → ffprobe），含消费方与缺失后果 |
| `tool_resolve` | 工具名 → 绝对路径、版本、是否在 PATH、安装提示 |

注册示例（profile 的 `cordis.patch.yml`）：

```yaml
- id: mcp
  config:
    servers:
      win-env-bootstrap:
        transport: stdio
        command: node
        args: ['<workspace>/.agents/skills/win-env-bootstrap/scripts/mcp/server.mjs']
```

或命令行验证：

```bash
printf '{"jsonrpc":"2.0","id":1,"method":"tools/list"}\n' | node scripts/mcp/server.mjs
```

## 首次使用：指定工作区

```powershell
# 环境变量（推荐，一次设好）
[Environment]::SetEnvironmentVariable('DSH_WORKSPACE', 'D:\你的工作区', 'User')
# 或每次传参
.\scripts\bootstrap.ps1 -Check -Workspace 'D:\你的工作区'
```

未配置时回落到 `C:\DSH空间`；路径不存在时 H 段报告「工作区不存在: …」。`00` 段把未显式配置视为缺口（内置兜底不算）。

## 作为技能安装与测试

放入 `<workspace>\.agents\skills\win-env-bootstrap\`；DSH 以及兼容 `SKILL.md` frontmatter 的 agent 框架会识别。直接运行 `scripts\` 下的脚本也具有完整功能。

```bash
node --test "tests/**/*.test.mjs"     # 134 个 node 契约测试
# Pester ≥ 5（CI 安装并运行；本机 Pester 3.4.0 不满足）
powershell -File scripts/smoke.ps1    # 一键冒烟：node --check + PowerShell Parser + node --test + verify 快段
```

CI 在 windows-2022 与 windows-latest 上运行上述测试与语法校验、`bootstrap.ps1 -Check` 退出码断言、`smoke.ps1`；**不运行 `-Apply`**。

## 维护指引

改代码前读 [MAINTAINING.md](MAINTAINING.md)：`bootstrap.ps1` 纯 ASCII 无 BOM；判据必须能跑红；改动走「改 → 测试/验证 → 提交」；测试文件需 UTF-8 BOM；`verify` 与 `bootstrap` 的工作区解析必须同序。`tests-ps` 30 例由 CI 跑 Pester ≥5。
