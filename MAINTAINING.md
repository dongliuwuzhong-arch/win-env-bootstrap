# 维护交接 · win-env-bootstrap

> 给下一个接手维护的会话看。**改任何东西之前先读这一份。**
> 这里写「这个仓库怎么被维护」：不变量、验证方法、已踩过的坑、当前限制。功能与使用说明见 [README.md](README.md) 与 [SKILL.md](SKILL.md)。

**维护约定：缺陷清单与状态随每轮修改同步更新；改了代码不改文档，文档就成了错误来源。**

## 当前状态（2026-12-17 复核）

| 项 | 值 |
|---|---|
| 仓库 | `dongliuwuzhong-arch/win-env-bootstrap`（公开）；分支 `main`；提交以 `git log -1` 为准 |
| 规模 | 跟踪文件 68 个（含文档、测试、配置）；`git ls-files '*.js' '*.mjs' '*.ps1' '*.json' '*.yml'` 约 5900 行 |
| 测试 | `node --test "tests/**/*.test.mjs"`：134 条，134 通过 / 0 失败（2026-12-17 本机实测）；Pester 测试 30 例（`tests-ps/` 3 个文件），CI 使用 Pester ≥5 运行；本机 Pester 为 3.4.0，未在本机重跑 |
| 冒烟 | `powershell -File scripts/smoke.ps1`：PASS（2026-12-17，本机 Windows 10 x64 19045；`node --check`、PowerShell Parser、node --test 134 通过、快段 verify、bootstrap -Check 退出码） |
| 基线 | `node scripts/verify.mjs --profile=core`：硬缺口 0、提醒 2（缺 puppeteer；无 DSH 计划任务）。在带 DSH 的机器上按 dsh 档运行会另有 `00`/`G`/`H` 等硬缺口，属环境未配置，不是代码缺陷 |
| 定位 | 换机第二阶段：阶段一（装 DSH 本体、拷 `~/.dsh`、拷工作区、填凭据）人工完成 |
| 说明文档 | README.md（中文）与 README.en.md（英文）逐节镜像；agent 手册 SKILL.md；历史记录在 `docs/维护日志.md`，`docs/` 下审计报告是历史文件 |

> ⚠️ 不要把它描述为「新电脑一键配齐」：阶段一、无 winget 环境、缺修复源时的 G2 项都需要人工。真实裸机端到端验证仍未归档。

**2026-12-17 本轮修复与文档重构**

- 7 处代码修复（缺口重复计数、Python 安装后回填、`-DryRun` 与 G2 判定顺序、`-Workspace` 计入已配置、G2 core 档警告、工具版本阈值读 manifest、exiftool winget id 兜底），新增 `-WingetTimeoutSec`（默认 600，超时强杀并继续）。
- 本机实跑 `-Apply` 时，exiftool 的 winget 下载挂起，已超时终止；随之调整 `Install-Pkg` 失败路径并复测通过。
- 文档重构：修正分层表（N 属 core；dsh 档共 18 段）、测试数（134）、verify 写入说明（多处探针并可能创建 `~/.dsh/win-bash`）、支持状态（区分本机实测与 CI 只读验证）、tweaks 回退语义、G2「已有也动」的例外（非 junction 的 `dsh-compaction-basic` 重链保留 `.bak`）；删除重复章节与过期机器快照；移除「-DryRun 未做」「133 测试」等过时陈述。

## 改之前必读的三条

### 1. `bootstrap.ps1` 必须保持纯 ASCII，且不能加 BOM

Windows PowerShell 5.1 读无 BOM 的 UTF-8 时按 ANSI 解，中文注释会乱码；乱码里出现全角括号或引号就破坏解析（报错可能是 `Unexpected token '}'`，行号看起来正常）。

```bash
# 改完必查（必须是 0）
node -e "const s=require('fs').readFileSync('scripts/bootstrap.ps1','utf8');console.log('非ASCII:',[...s].filter(c=>c.charCodeAt(0)>127).length)"
```

需要中文路径时用码点拼：`[char]0x7A7A + [char]0x95F4`。`scripts/smoke.ps1` 与 `tests-ps/*.ps1` 含中文，测试文件必须带 UTF-8 BOM（见「测试」）。

### 2. 判据必须能跑红：不能只写着不改，也不能「看着对」就算过

这个仓库历史上最昂贵的返工，多是**判据本身写错**而不是功能没写：

- `[string]::IsNullOrEmpty` 执行策略那里失效 → 空值被当有效值，`bad` 分支走不到（漏报）。
- `$null -ne 'Undefined'` 恒为真。
- `/wscript.exes+/` 要求 exe 后至少一个 s，永不匹配。
- `gapsLeft` 无条件递减 → 任意修复吃掉无关硬缺口，退出码虚低。
- `nslookup` 对不存在的域名也输出 `Address:`（那是 DNS 服务器地址）。
- 修复 P3-6 时引用了不存在的 `curUser`，坏分支必崩但 122 条测试全绿——坏分支没有用例。

**规则**：`.test()` / `-eq` / `-ne` 这类断言写完后，构造一个**会失败的输入**跑一遍；改坏分支也要构造会走坏分支的输入。

### 3. 改动流程：改 → 验证 → 提交（推送需凭据）

```bash
# 在仓库根目录
node --test "tests/**/*.test.mjs"     # 134 条（本机 Node 24 可用）
node scripts/verify.mjs --profile=core
# 如果本机有 Pester ≥5：
# powershell -NoProfile -ExecutionPolicy Bypass -Command "Import-Module Pester -MinimumVersion 5.0; Invoke-Pester -Path tests-ps"
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/smoke.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/bootstrap.ps1 -Check
```

- `smoke.ps1` 会跑 `node --check`（全部脚本）、PowerShell Parser（`bootstrap.ps1`、`smoke.ps1`）、`node --test`、快段 verify、bootstrap -Check 退出码断言；**不跑 Pester**，也不跑 `-Apply`。
- CI 使用 windows-2022 / windows-latest 矩阵，运行 node 测试、Pester ≥5、语法校验、`bootstrap -Check` 退出码断言、`smoke.ps1`；CI **不执行 `-Apply`**。GH Actions 的 pwsh 包装器在步骤末尾会以 `$LASTEXITCODE` 退出，曾把 `bootstrap -Check` 的合法退出码 1 漏给步骤，CI 已按「断言后显式 `exit 0`」处理，修改 CI 时保留。
- 推送依赖本机 GitHub 凭据；本文不记录任何代理或 token 配置。在当前环境直接 `git push` 会因无可用凭据失败时，先在拥有凭据的环境完成认证。

## 模块：core / dsh

单一清单：`manifest.modules` + `categories[].module`。启用判定在 `scripts/lib/paths.js` 的 `resolveModules`：显式 profile > `DSH_MODULES` 环境变量 > 自动探测（DSH_ROOT 或 `~/.dsh` 存在时全量）。

- **core 段（12）**：A–F（F 内 DSH 包仅在 `hasDsh` 时追加检查）、I、J、K、N、O、P。
- **dsh 档追加（6）**：00、G、G2、H、L、M，共 18 段。
- verify：`--only` 点名优先；混合段（F 的 dshBundled、P 的 DSH_WE_DATA_DIR/AGENTS.md/Run vbs、N 的 soul/ChatTrace/TTS、A 的 DSH 自带 pnpm 探测）在项内用 `ctx.hasDsh` 分支。
- bootstrap：`-Profile Core|Dsh`；`DSH_MODULES=core` 也强制 core（verify 则接受包含 `dsh` 的值）；DSH 段级闸门为 00/G/G2/H/L/M 与 F 的 DSH 部分，`$script:hasDsh` 控制。`-DryRun` 先把 `$Apply` 置真，再计算 `$script:doG2`，所以预览也覆盖 G2 修复。
- 有意不拆 00 段「通用前置」半截：通用前置 A/J/O 已覆盖，复制一份会形成第二个真相源。

## 文件地图

```
config/manifest.json     单一配置源：18 段类别与顺序 / 17 个工具 / tweaks / G2 清单 / python 包 / 人工前置
scripts/bootstrap.ps1    PowerShell 5.1 引导层（纯 ASCII，无 BOM）：-Check / -DryRun / -Apply / -RepairG2 / -DedupPath / -Profile / -Workspace / -WingetTimeoutSec / -WithProxy / -WithScheduledTasks / -ExportInventory
scripts/verify.mjs       Node 体检装载器：按 manifest 顺序运行 checks，输出报告与退出码
                         --only=A,G2 / --profile / --no-selfcheck / --json / --jsonl
scripts/lib/
  report.js              结果对象（ok/info/warn/bad）、计数、退出码（hard>0→1，soft>0→2，否则 0）
  run.js                 execFileSync 封装（ENOENT / 非零退出 / 超时语义）
  paths.js               manifest 读取 / 工作区 / DSH_HOME / resolveDshRoot / createContext / resolveModules
  winsys.js              合并的 PowerShell 快照（-EncodedCommand + JSON，启动一次）
scripts/checks/*.js      18 个检查段，各 export { id, title, check(ctx) -> Result[] }
                         00 前置 / A 运行时 / B 归档 / C 媒体 / D 浏览器 / E 逆向 / F Python
                         G DSH 本体 / G2 插件前置 / H 工作区 / I 系统配置 / J 网络 / K 自启
                         L 脚本可跑性 / M 总检 / N 可选依赖 / O 系统环境 / P 完整性与迁移
scripts/mcp/server.mjs   只读 MCP：env_status / tool_discover / tool_resolve（progress/cancelled 支持）
scripts/tweaks.ps1       系统调优：-List / -Apply <id|all> / -Revert <id|all>
scripts/smoke.ps1        一键冒烟（语法 + node --test + 快段 verify + bootstrap -Check 退出码）
tests/*.mjs              134 条 node 测试；契约与回归锚点
tests-ps/*.tests.ps1     30 条 Pester（bootstrap/tweaks 函数直测 + 幂等收敛），必须 UTF-8 BOM
.github/workflows/ci.yml windows-2022 + windows-latest 双矩阵；不执行 -Apply
docs/                    维护日志（倒序，新条目加最上）+ 历史审计报告 + 裸机验证清单
README.md / README.en.md 中英文说明，逐节镜像；改一份必须同步另一份
SKILL.md                 agent 手册（frontmatter name=win-env-bootstrap 不变）
```

## 常用命令

```bash
# 仓库根目录
node scripts/verify.mjs
node scripts/verify.mjs --json
node scripts/verify.mjs --only=A,G2,00
node scripts/verify.mjs --no-selfcheck
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/bootstrap.ps1 -Check
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/bootstrap.ps1 -DryRun
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/bootstrap.ps1 -Apply
node --test "tests/**/*.test.mjs"
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/smoke.ps1
```

⚠️ `node --test tests/` 不成立（Node 22+ 把位置参数当 glob，报 `Could not find 'tests'`），必须写 `node --test "tests/**/*.test.mjs"`。

## 环境变量

| 变量 | 作用 | 没设时 |
|---|---|---|
| `DSH_WORKSPACE` | 工作区路径（bootstrap 与 verify 都认；verify 不支持 `-Workspace`） | 回落到 `manifest.workspace.default`（公开库为空），再回落到内置 `C:\DSH空间` |
| `DSH_HOME` | `~/.dsh` 的替代路径 | 回落到 `os.homedir()/.dsh` |
| `DSH_MODULES` | verify：含 `dsh` 为全量，否则 core；bootstrap：仅 `core` 关闭 DSH 段 | 自动探测 |

工作区解析双实现必须同序同兜底：`bootstrap.ps1` 顶部解析块与 `scripts/lib/paths.js` 的 `resolveWorkspace()`（参数 > 环境变量 > manifest.default > 内置 `C:\DSH空间`；`-Workspace` 仅 bootstrap 支持）。回归锚点 `tests/workspace-resolution.test.mjs`。`DSH_WORKSPACE` + `DSH_HOME` 也是裸机模拟入口。

## 加一个新检查项

1. `config/manifest.json` 的 `categories` 加一行（**顺序就是报告顺序**），写明 `module`（core 或 dsh）。
2. `scripts/checks/` 新建文件，`export const id` 与 manifest 一致。
3. `scripts/verify.mjs` 顶部 import 并加入 `CHECKS` 数组。
4. 同步 `tests/manifest-schema.test.mjs` 的 `EXPECTED_IDS` 与 `CHECKS`（不一致会让测试挂，这是故意的）。
5. 如改动段数或分层，同步 README.md、README.en.md、SKILL.md、MAINTAINING.md 的表格与段数。
6. 跑测试 + `verify --only=<新段>` + `smoke.ps1`。

**完成判据**：`node --test` 全过，且 `verify --only=<新段>` 能单独运行并给出结果。

## 加一个新工具

1. `manifest.tools` 加一条，至少 `name` / `optional` / `probeCmd` / `probeArgs`；版本阈值用 `minMajor` / `minMinor`。
2. 补 `consumer` / `capability` / `degradedBehavior`（agent 判断轻重依赖这几个字段）。
3. 有 winget 写 `winget`，有 pip 写 `pip`，npm 包写 `npm` + `npmDir`。
4. 在 `bootstrap.ps1` 对应段加 `Install-Pkg (Get-WingetId '<name>' '<fallback>') '<Label>' $optional '<probeCmd>' '<probeArgs>'`（超时由 `-WingetTimeoutSec` 控制）。
5. 在对应 `checks/*.js` 加检测（只装不查等于没装）。

**完成判据**：缺工具时 `verify` 能报出且带安装命令；`-DryRun` 能打印 `plan:`。

## 测试与 CI

- **node 测试（134 条）**：契约测试 + 回归锚点（`-split` 标量陷阱、VBS 编码、执行策略空值、Store python 桩、版本浮点解析、manifest 与 checks 同序、退出码契约、幂等收敛、CI 包装器退出码、文档矩阵禁用短语等）。
- **Pester（30 条）**：`tests-ps/` 3 个文件，直测 `bootstrap.ps1` / `tweaks.ps1` 函数与幂等收敛；**测试文件必须带 UTF-8 BOM**（编辑动作会洗掉 BOM，改完要重补；锚点 `tests/ps-tests-contract.test.mjs`）。PS 5.1 对中文注释敏感。本机 Pester 3.4.0 不满足 ≥5；CI 安装 Pester ≥5 后运行。
- **CI（`.github/workflows/ci.yml`）**：windows-2022 + windows-latest 双矩阵；`node --test`、Pester、`node --check`、PowerShell Parser、`bootstrap -Check` 退出码断言、`smoke.ps1`；**没有任何 `-Apply` 或真实安装**。
- **docs 矩阵测试**：`tests/docs-matrix.test.mjs` 断言 README.md、README.en.md、SKILL.md 不含旧短语（如「只检查不装」「脚本不装」「puppeteer 只提示」「只提示，不装」）。改写文档时保留现状表述；更新表格要同时改三份，并保持 README.en.md 与 README.md 逐节镜像。

## 踩过的坑（按代价排序）

### `-split` 单条时返回 String 不是数组

```powershell
$parts = $p -split ';' | Where-Object { $_ }   # 只有一个条目时是 String
($parts + $dir) -join ';'                       # 变成字符串拼接 → C:\AAAC:\BBB
```

必须 `@($parts)` 包一层。

### `-Encoding UTF8` 写的 vbs 被 wscript 拒绝

PS 5.1 的 `-Encoding UTF8` 写 BOM，wscript 报「无效字符」。用 `-Encoding Unicode`（UTF-16LE，`FF FE` 开头），必要时用 cscript 验证退出码。

### `winget install` 会挂死；退出码不能全信

无人值守加 `--silent --disable-interactivity`；仍可能卡在下载阶段。`-WingetTimeoutSec` 用 `Start-Process` + `WaitForExit(ms)` 超时强杀并记警告。装完必须复测命令能否解析；退出码 `-1978335189`（已装无更新）→ warn + 复测；`-1978335212`（源里没这个包 id）→ bad。exiftool 用 `OliverBetz.ExifTool`。

### `fs.accessSync(W_OK)` 在 Windows 不查 ACL

只看只读属性位。判可写必须**实写临时文件再删**，用 `finally` 清理。

### `powershell -Command` 输出编码

读含中文的路径会按 OEM 码页（CP936）输出乱码，Node 侧误判「文件不存在」。`lib/winsys.js` 用 `-EncodedCommand` + JSON 规避。

### import 名 ≠ pip 分发名

`importlib.util.find_spec` 查 import 名（Cryptodome、pysilk），`pip list` 打印分发名（pycryptodomex、silk-python）。匹配用 `importlib.metadata.packages_distributions()`；manifest 的 `pythonPackages` 存分发名，`importName` 只作注释。

### PS 5.1 无 BOM 的 UTF-8（含中文）会炸解析

`bootstrap.ps1` 必须纯 ASCII（特例）；`tests-ps/*.ps1` 含中文必须带 UTF-8 BOM。编辑后重补 BOM，锚点测试会抓。

### 修复也要喂失败输入

修坏分支时构造会走坏分支的输入；否则坏分支必崩也可能全绿。

### 工作区解析是双实现

改一处必须改另一处：`bootstrap.ps1` 顶部解析块与 `scripts/lib/paths.js` 的 `resolveWorkspace()`。2026-11-19 审查前两边各写各的，同一台机器结论相反；回归锚点 `tests/workspace-resolution.test.mjs`。

### 文档里的断言要经得起核对

- `verify.mjs` 的写入不是「一个探针」：G2 在宿主应用目录与 `~/.dsh/win-bash`（必要时 mkdir），P 在工作区，各一个探针，用后删除。
- 「只补缺，已有的一律跳过」的例外：已存在但非 junction 的 `dsh-compaction-basic` 会被重链并保留 `.bak`。
- G2 修复的 5 个手工包与 `manifest.g2.localPlugins` 是两个概念：前者是 `@deepseek-ai` 5 个包（公开库固定）；本地插件清单由用户自填，公开库默认为空。

## 已知缺陷 / 没做（2026-12-17）

| 项 | 状态 |
|---|---|
| MCP 写操作（`tool_run` / `env_repair`） | 未实现；MCP 只读三件套 |
| 真·裸机端到端验证 | 未归档；清单与规范在 `docs/裸机验证清单.md` |
| 非标准安装路径（D 盘等） | 代码走 `ctx.DSH_ROOT` 与宿主解析，但未在真实机器验证 |
| 非管理员会话 | winget 机器级安装的提权提示未实测 |
| Windows 11 实机 `-Apply` | 本轮未执行；CI 只读验证，不执行 `-Apply`；Windows 10 1809、ARM64、离线环境未验证 |
| `Get-CmdVersion` 首行 banner | 可能把版权行当版本串（展示层问题，未修） |
| G2 修复产物回滚校验 | 半自动：打印变更与配对回滚命令；不自动校验；`dsh-compaction-basic` 重链保留 `.bak` |
| ExportInventory 调用前预探测 | 未实现；异常处理已兜底 |
| G2 修复源 | 宿主 `resources\app\dsh\node_modules` 与 `~/.dsh/plugins` 必须先拷来；源为空时需另行从 npm 获取 |
| CI 实况 | 以 Actions 页为准；改 CI 时保留「断言后显式 `exit 0`」的封尾 |
| `-DryRun` 计划预览 | 已实现（2026-12-17 文档更正；`$Apply` 提升后计算 `$doG2`） |
| 00 段与 H 段工作区口径重叠 | 不合并：00 查前置到位，H 查内容完整 |
| winget 退出码语义 | 已按实测纠偏（见「踩过的坑」） |

## 怎么确认你没改坏

```bash
# 在仓库根目录
node --test "tests/**/*.test.mjs"
node scripts/verify.mjs --profile=core
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/smoke.ps1

# 裸机模拟（用临时环境变量模拟新机；若路径存在性导致结果不同，以实际输出为准）
mkdir -p /c/Windows/Temp/bare/ws /c/Windows/Temp/bare/home
DSH_HOME='C:\Windows\Temp\bare\home' DSH_WORKSPACE='C:\Windows\Temp\bare\ws' \
  node scripts/verify.mjs --only=00

# 确认没有回退成硬编码，且 bootstrap.ps1 仍为纯 ASCII
grep -rn 'C:\\\\Software\\\\DSH' scripts/checks/
node -e "const s=require('fs').readFileSync('scripts/bootstrap.ps1','utf8');console.log('非ASCII:',[...s].filter(c=>c.charCodeAt(0)>127).length)"
```
