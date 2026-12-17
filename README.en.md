# win-env-bootstrap

**Windows machine-migration environment bootstrap: install common public tools, check environment gaps, and repair what is safe to repair. `core` is the generic kernel; `dsh` is an optional DSH-specific layer.**

> English · [中文](README.md) · Read [MAINTAINING.md](MAINTAINING.md) before maintaining or modifying this repository.

## What this is

On a freshly installed or reinstalled Windows machine, this fetches the surrounding ring of public tools and runs a self-check: whatever can be installed with winget / pip / npm is installed, missing PATH entries are added, and everything else is reported. Checks cover 18 sections (including `00` manual prerequisites): runtimes, archive/media/browser/reverse-engineering tools, Python packages, system configuration, proxy/autostart, and migration integrity. DSH (DeepSeek Harness) users also get a DSH-specific layer (DSH host, plugin load prerequisites, workspace/persona/skills).

- The **bootstrap layer** is a PowerShell 5.1 script (a fresh machine has no Node, so the Node entry script cannot run yet).
- The **detailed self-check** is `verify.mjs`; run it once Node is installed.
- The **`core` profile** (A–F, I, J, K, N, O, P) has no agent-framework dependency and works for any user/stack.
- The **`dsh` profile** adds `00`, `G`, `G2`, `H`, `L`, `M` on top of core: all 18 sections.

## Scope: what it does and does not do

**It does**

- Install missing public tools via winget; install Python packages for both interpreters via pip from `manifest.pythonPackages`; run `npm i` for puppeteer inside an existing workspace `_tools\browser` directory (preconditions in the check table).
- Add missing PATH entries and deduplicate the user PATH (backup first; if the backup fails, nothing is written).
- Repair DSH plugin load prerequisites on request (`-RepairG2`, implied by `-Apply`).
- Optionally generate a proxy launcher, register a scheduled task, and apply opt-in system tweaks.
- Export a migration inventory and print a Chinese report or machine-readable `--json`.

**It does not**

- **Install the DSH app itself**, copy `~/.dsh`, copy the workspace, or copy `profiles\desktop\node_modules`; those are stage-one manual prerequisites (below).
- **Fill credentials.** A missing `.credentials.yaml` gets a comment-only template. Host data directories (`~/.dsh/storages`, `~/.dsh/sessions`) are not touched.
- **Change the system proxy**; it only offers per-app proxy launchers.
- **Repair G2 without a source**: hand-placed packages come from the host `node_modules`, local plugins from `~/.dsh/plugins`; no source means report-only.
- **Upgrade installed tools**: Node / Python present but below the required version is reported, not upgraded.
- **Let `verify.mjs` install or repair anything.** It is read-only except for writability probe files (see "Write surface and rollback").
- Install MSYS-missing `which` / `df` / `du`; change the system proxy; handle stage one.

## Profiles: core and dsh

| Profile | For | Sections run |
|---|---|---|
| **core** | Any migrating user, any agent/dev stack | A, B, C, D, E, F, I, J, K, N, O, P (12 sections) |
| **dsh** | DSH users (core plus the DSH layer) | All 18: core's 12 + 00, G, G2, H, L, M |

**Auto-detection**: if a DSH install root (`DSH_ROOT` or the default host location) or `~/.dsh` (`DSH_HOME`) is found, all 18 sections run; otherwise only the 12 core sections run. Skipped sections are noted in the report.

**Explicit selection**

- `verify.mjs`: `--profile=core|dsh`, or `DSH_MODULES` (contains `dsh` → full; otherwise core; only when `--profile` is absent).
- `bootstrap.ps1`: `-Profile Core|Dsh`; `DSH_MODULES=core` forces core, any other value falls back to auto-detection.
- `verify.mjs --only=<id>`: named sections run regardless of profile filtering.

## DSH users: who does what in the two stages

| Stage | Who | What |
|---|---|---|
| **One (manual prerequisite)** | Human + official installer | Install the DSH host; copy `~/.dsh\` (including `profiles\desktop\node_modules`); copy the workspace (with `.agents\skills`, `knowledge\persona`); fill `.credentials.yaml`; explicitly configure the workspace (`DSH_WORKSPACE` or `manifest.workspace.default`) |
| **Two (this tool)** | `bootstrap.ps1`, `verify.mjs` | Install the public tools, fix PATH, repair G2 prerequisites, run the 18-section self-check |

When stage one is incomplete, sections `00` and `G` report hard gaps, and G2 repairs may have no source. The `core` profile has no such prerequisite.

## Quick start

From the repository (or extracted/skill) directory:

```powershell
# 1. probe only, writes nothing
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\bootstrap.ps1 -Check

# 1.5 preview: runs the -Apply decision logic, every write action prints "plan:"
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\bootstrap.ps1 -DryRun

# 2. install what is missing, fix PATH, repair G2 (implies -RepairG2)
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\bootstrap.ps1 -Apply

# 3. optional: proxy launcher + autostart
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\bootstrap.ps1 -Apply -WithProxy

# 4. optional: dialog-archive scheduled task
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\bootstrap.ps1 -Apply -WithScheduledTasks

# 5. system tweaks (opt-in per item)
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\tweaks.ps1 -List

# 6. export a migration inventory (winget export + both pip lists + global npm packages)
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\bootstrap.ps1 -ExportInventory
```

Once Node is installed, run the detailed self-check:

```bash
node scripts/verify.mjs
node scripts/verify.mjs --json
```

**Exit codes** (shared by `bootstrap.ps1` and `verify.mjs`; `counts` in `--json`: `hard` / `soft`): `0` no hard gaps and no warnings; `1` at least one hard gap (`bad`); `2` no hard gap but warnings (`warn`); `verify.mjs --only=<unknown>` returns `64`. `tweaks.ps1` returns `64` for an unknown id and `1` on failed execution.

**Parameters**

| Script | Parameter | Meaning |
|---|---|---|
| `bootstrap.ps1` | `-Check` (default) | Probe only; writes nothing (except `-ExportInventory`) |
| | `-DryRun` | Run the `-Apply` decision logic; every write action prints `plan:` instead. Still probes installed tools |
| | `-Apply` | Install missing tools, fix/dedupe PATH, repair G2 |
| | `-RepairG2` | Repair plugin load prerequisites only (implied by `-Apply`) |
| | `-WithProxy` | With `-Apply`: write the proxy launcher vbs and the HKCU Run value |
| | `-WithScheduledTasks` | With `-Apply`: register the dialog-archive scheduled task |
| | `-DedupPath` | Deduplicate the user PATH (backup first) |
| | `-ExportInventory` / `-InventoryPath <dir>` | Export inventory; default `%USERPROFILE%\.dsh` (directory handling follows the script logic) |
| | `-Profile Core\|Dsh` | Override profile auto-detection |
| | `-Workspace <path>` | Override workspace; precedence below |
| | `-WingetTimeoutSec <seconds>` | Per-winget-install timeout (default 600; values ≤0 fall back to 600); on timeout winget is killed and a warning is recorded |
| `verify.mjs` | (none) | Run every enabled section for the profile |
| | `--only=A,G2` | Run only the named sections (comma-separated; unknown id exits 64) |
| | `--profile=core\|dsh` | Override the profile |
| | `--no-selfcheck` | Skip section M's selfcheck |
| | `--json` / `--jsonl` | Machine-readable output |

## The 18 check sections

`config/manifest.json` `categories` is the single list of sections and their order; the table reflects what `scripts/checks/` actually does. `Profile` shows whether a section is core or DSH-only; the last column covers both `verify.mjs` reporting and `bootstrap.ps1 -Apply` behaviour.

| Section | Profile | What it checks | When something is missing |
|---|---|---|---|
| 00 Manual prerequisites | dsh | DSH host installed; `~/.dsh` present; workspace (`.agents\skills`, `knowledge\persona`); at least one required key assigned in the credentials file; workspace explicitly configured (`DSH_WORKSPACE` or `manifest.workspace.default`) | Check and guidance only; missing blocking items are hard gaps. The scripts do not perform stage one |
| A Core runtimes | core | Node 24+, Python 3.12+, Git, `curl.exe`, winget, pnpm (PATH or DSH-bundled resolution), rg, jq | winget installs Node/Python when missing; pnpm via `npm i -g` when unresolvable and npm works; rg and jq via winget (executed in section C); installed-but-old versions are reported only; curl.exe and winget itself are report-only |
| B Archive tools | core | 7-Zip and its PATH entry (user and machine) | winget install when missing; append to PATH when installed but absent (backup first; no write if backup fails) |
| C Media tools | core | ffmpeg, ffprobe, yt-dlp, `magick` (ImageMagick) | winget install for ffmpeg, yt-dlp, ImageMagick; ffprobe ships with ffmpeg (reinstall hint if missing); ImageMagick is invoked as `magick` (`convert` resolves to the Windows disk tool) |
| D Browser automation | core | Chrome and puppeteer (`_tools/browser/node_modules`) | winget install for Chrome; `npm i` for puppeteer only inside an existing `_tools\browser` directory with a working npm; missing directory produces a warning |
| E Reverse engineering | core | `frida` command | pip-install `frida` and `frida-tools` for system Python, then re-probe; failures are warnings |
| F Python packages | core | packages from `manifest.pythonPackages.system` (system Python) and `.dshBundled` (DSH-bundled Python, only in a DSH environment) | pip-install each missing package for the respective interpreter |
| G DSH host | dsh | host exe; unpacked tree and version; `~/.dsh`; profile bundles; `.credentials.yaml` presence; CLI shim on the user PATH | Report only; does not install or modify |
| G2 Plugin load prerequisites | dsh | the 5 hand-placed `@deepseek-ai` packages (`dsh-compaction-basic` must resolve and match the host version; a junction tracks upgrades best, a same-version copy also runs); local plugins listed in the manifest; profile bundles resolvable (profile or host); `node:sqlite`; host directory writability; win-bash payload and `~/.dsh/win-bash` writability; uv; Steam; profile name; PowerShell 5.1 | See "Automatic repairs and write surface". Report-only when `-RepairG2` has no source or the profile `node_modules` is missing |
| H Workspace | dsh | 7 directories (`tools`, `_tools`, `knowledge`, `reports`, `对话存档`, `_diag`, `archives`); persona files (`SOUL.md`, `IDENTITY.md`, `USER.md`, `MEMORY.md`); `.agents/skills`; `_tools/pyb.cmd` and `_tools/pys.cmd`; hard-coded user paths in scripts matching the current user | With an existing workspace, `-Apply` creates missing directories; persona, skill library, pyb/pys are report-only |
| I System config | core | Windows build ≥ 17763; persisted effective execution policy (GPO/machine/user); duplicate user PATH entries; DSH scheduled tasks and whether their action files exist; (bootstrap also) console code page | `-Apply`: execution policy Restricted/AllSigned → CurrentUser RemoteSigned; dedupe user PATH entries (backup first; also `-DedupPath`); tasks registered only with `-WithScheduledTasks`; code page reported only |
| J Network | core | whether local `127.0.0.1:7897` is listening | Report only (proxy settings are not changed) |
| K Proxy and autostart | core | `~/.dsh/start-dsh-proxy.vbs` and the HKCU Run value `DSH` | With `-WithProxy` and `-Apply`, write the launcher (UTF-16LE vbs) and Run value; otherwise report only |
| L Script runnability | dsh | runs the 4 workspace scripts (`check-paths.mjs`, `check-skills.mjs`, `persona-lint.mjs`, `check-persona-context.mjs`) with `node`; MCP `initialize` handshake against `scripts/mcp/server.mjs` | Reports the failing items and an output excerpt |
| M Final check | dsh | runs the workspace `dsh-selfcheck`, judging by exit code | Report only; `--no-selfcheck` skips it |
| N Skill-level optional deps | core | exiftool, dotnet, `video-transcript-downloader` node_modules, OSINT Python deps, Playwright browsers, agent-reach; in a DSH environment also `DSH_SOUL_DATABASE`, ChatTrace, the TTS endpoint | All `info`-level, non-blocking, no repairs (bootstrap installs exiftool and dotnet via winget in section C) |
| O System environment | core | Defender real-time protection and exclusions; w32time; CJK font `msyh.ttc`; LongPathsEnabled; free space on C: (≥20 GB pass, 10–20 GB warning, <10 GB hard gap) | Report only |
| P Integrity and migration | core | local LISTENING ports; DSH process count (single instance); non-mainstream root CAs; workspace ACL deny-write entries and integrity labels; a real workspace write test; in a DSH environment also `DSH_WE_DATA_DIR`, AGENTS.md vs persona source mtimes, the Run-key launcher | Report only; the write test creates and removes a temporary probe file |

## Automatic repairs and write surface

**Tools `bootstrap.ps1 -Apply` actually installs** (per `manifest.json`; winget runs with `--silent --disable-interactivity` and uses `-WingetTimeoutSec`): Node, Python, Git, 7-Zip, ffmpeg, yt-dlp, ImageMagick, Chrome, pnpm (via `npm i -g` when no bundled pnpm resolves), rg, jq, exiftool, dotnet; puppeteer only when `_tools\browser` exists. Python packages come from `manifest.pythonPackages`: system Python `pillow`, `pyyaml`, `frida`, `frida-tools`, `pycryptodome`, `pycryptodomex`, `zstandard`, `silk-python`; DSH-bundled Python `numpy`, `pandas`, `openpyxl`, `pillow`, `lxml` (only when the DSH profile is enabled).

**G2 repairs (`-RepairG2`, implied by `-Apply`)**

- Copy missing hand-placed `@deepseek-ai` packages from the host `node_modules`; create a junction for `dsh-compaction-basic` when the target is missing and the source exists.
- An existing `dsh-compaction-basic` that is **not a junction** (a same-version copy or an old link) is re-linked, keeping the previous directory as `.bak`; this is the documented exception to "only fill gaps".
- Copy local plugins listed in `manifest.g2.localPlugins` from `~/.dsh/plugins`; the public repo's list is empty and must be filled in.
- When `.credentials.yaml` is missing and `~/.dsh` exists, write a comment-only template with no values.
- With no host source or no profile `node_modules`, the affected repairs are skipped and reported; win-bash payload, soul schema, and similar items are guidance only and host data is not modified.

**Other writes**

| Write | Trigger | Backup / rollback |
|---|---|---|
| User PATH additions | `-Apply` filling missing PATH entries | Backup to `%USERPROFILE%\.dsh\path-backup-<timestamp>.txt`, last 10 kept; no write if the backup fails |
| User PATH dedupe | `-Apply` or `-DedupPath` | Backup to `%USERPROFILE%\.dsh\path-dedup-<timestamp>.txt`, last 10 kept; no write if the backup fails |
| Execution policy (CurrentUser) | `-Apply` when the effective policy is Restricted/AllSigned | Set to RemoteSigned; change back with `Set-ExecutionPolicy -Scope CurrentUser` |
| Missing workspace directories | `-Apply` with an existing workspace | Remove the newly created empty directories |
| G2 repair artifacts | `-Apply` / `-RepairG2` | The script prints the G2 change list and paired rollback commands at the end; usually delete the new junction/copied packages or restore `.bak` |
| Proxy launcher vbs + HKCU Run value `DSH` | `-Apply -WithProxy` | Delete the `DSH` value under `HKCU:\Software\Microsoft\Windows\CurrentVersion\Run` and the vbs |
| Scheduled task | `-Apply -WithScheduledTasks` | `Unregister-ScheduledTask -TaskName <name> -Confirm:$false` (name is printed by the script) |
| Inventory exports | `-ExportInventory` | `%USERPROFILE%\.dsh\inventory-<timestamp>.json` and `inventory-<timestamp>-winget.json` by default (`-InventoryPath` overrides) |

**Writes by `verify.mjs`**: only writability probes, created and deleted — `g2-plugin-prereq.js` writes probes in the host app directory and in `~/.dsh/win-bash` (creating that directory if needed), and `p-integrity-migration.js` writes one probe in the workspace; all are removed in `finally`. Apart from these probes and the possible `~/.dsh/win-bash` directory creation, `verify.mjs` modifies nothing.

**`-DryRun`** runs the `-Apply` decision flow while every write action prints `plan:` and is not executed; it still probes currently installed tools. **`-Check`** probes without writing; combined with `-ExportInventory` it also writes the inventory files.

## System tweaks (optional)

The catalog is `tweaks[]` in `config/manifest.json`. **Opt-in per item; revert is a fixed inverse action, not a snapshot restore** — if the original value was a custom value rather than the script's assumed default, reverting will not bring that custom value back.

| id | What | Inverse | Rights | When state is unknown |
|---|---|---|---|---|
| `longpaths` | `LongPathsEnabled=1` | set back to 0 | admin | reads the registry value |
| `power-highperf` | activate the high-performance power plan | switch back to Balanced (GUID `381b4222-f694-41f0-9685-ff5bb260df2e`) | normal | probed by GUID |
| `gamebar-off` | turn off Game Bar background capture (HKCU) | set back to 1 | normal | reads the registry value |
| `defender-exclusions` | add Defender exclusions for the workspace/DSH directories | remove those exclusions | admin | `unknown` if probing fails |
| `hiberfil-off` | `powercfg /hibernate off` | `powercfg /hibernate on` | admin | — |

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\tweaks.ps1 -List
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\tweaks.ps1 -Apply gamebar-off
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\tweaks.ps1 -Revert gamebar-off
```

`-List` is probe-only. Admin-only items fail and are skipped in a non-admin session. Unknown id exits `64`, failed execution exits `1`. When the real state cannot be probed it reports `unknown` rather than guessing.

## Migration flow (DSH users)

1. Install the DSH host with the official installer.
2. Copy the workspace and `~/.dsh\` by hand (must include `profiles\desktop\node_modules`). Missing hand-placed packages and local plugins cannot be restored by `pnpm install`; section G2 will report hard gaps.
3. `bootstrap.ps1 -Check` to see gaps; `bootstrap.ps1 -DryRun` to preview; `bootstrap.ps1 -Apply` to install and repair.
4. Open a new terminal (or restart DSH) so the new PATH takes effect; run `node scripts/verify.mjs` (once DSH data is in place, all 18 sections run under the dsh profile).
5. Fill remaining `00`/`G`/`H` gaps by hand following the report; add `-WithProxy` / `-WithScheduledTasks` as needed.

**Known prerequisites**: `verify.mjs` needs Node (installed by `bootstrap.ps1 -Apply`); `bootstrap.ps1` needs PowerShell 5.1 and winget to auto-install; without winget it degrades to manual-install hints.

## Workspace and paths

`bootstrap.ps1` and `verify.mjs` resolve the workspace in the same order: `-Workspace` parameter (bootstrap only) > `DSH_WORKSPACE` environment variable > `manifest.workspace.default` (empty in the public repo) > built-in fallback `C:\DSH空间`. `DSH_HOME` overrides `~/.dsh`. If unset, section `00` reports "workspace not explicitly configured" as a gap; a non-existent path makes section H report `工作区不存在: …`. `DSH_WORKSPACE` and `DSH_HOME` also serve as the entry point for simulating a bare machine.

## Migration inventory and pending reboot

`bootstrap.ps1 -ExportInventory` exports winget export, both Python pip lists, and global npm packages to `%USERPROFILE%\.dsh\inventory-<timestamp>.json`, with the winget part in `inventory-<timestamp>-winget.json`; `-InventoryPath` changes the output directory.

`-Check` / `-Apply` probe pending-reboot sources at the start (PendingFileRenameOperations, CBS, Windows Update); if detected they tell you to reboot and re-run. Pre-probing before `-ExportInventory` calls is not implemented; export failures are caught by the script's exception handling.

## Verification status and supported environments (reviewed 2026-12-17)

| Environment | Status |
|---|---|
| Windows 10 x64 19045 (this machine, DSH installed) | `bootstrap.ps1 -Apply` and two `verify.mjs` runs were executed on 2026-12-17; final `verify --profile=core`: 0 hard gaps, 2 warnings (missing puppeteer; no DSH scheduled task). `node --test "tests/**/*.test.mjs"`: 134/134 pass. `smoke.ps1` was not re-run on this machine during this review |
| Windows 11 x64 | No `-Apply` run on a physical Windows 11 machine in this review; CI runs read-only checks, tests, and syntax validation on windows-2022 and windows-latest (no `-Apply`, no real installs) |
| Windows 10 1809+ x64 | Gated by the section I build ≥ 17763 check; not verified on an actual 1809 machine |
| ARM64 / offline / no winget | Not verified; without winget auto-install degrades to manual-install hints |
| macOS / Linux | Unsupported |
| Bare-metal end-to-end | Checklist: [docs/裸机验证清单.md](docs/裸机验证清单.md); no archived bare-machine run yet |

**What CI actually does**: on windows-2022 and windows-latest it runs `node --test "tests/**/*.test.mjs"`, installs Pester ≥5 and runs `tests-ps`, runs `node --check` on scripts, parses `bootstrap.ps1` and `smoke.ps1` with the PowerShell Parser, asserts `bootstrap.ps1 -Check` exits in {0,1,2}, and runs `smoke.ps1`. CI does not run `bootstrap.ps1 -Apply` and does not install tools into a real machine. Locally Pester is 3.4.0 (below 5.0); the 30 `tests-ps` cases are run by CI.

## Known limitations

- A real bare-metal end-to-end run is still missing (above).
- Non-standard install paths (non-C drives), machine-level installs in a non-admin session, ARM64, and no-winget environments are untested.
- `Get-CmdVersion` may treat a tool's banner line as its version string (display-only, does not affect verdicts).
- G2 rollback is semi-automatic: the script prints the change list and rollback commands but does not verify rollback; `dsh-compaction-basic` keeps `.bak` before re-linking.
- G2 repair sources (host `node_modules` and `~/.dsh/plugins`) must be copied from the old machine first; if both are empty, packages must be obtained from npm separately.
- MCP write operations (`tool_run` / `env_repair`) are not implemented; the MCP server is read-only (`env_status`, `tool_discover`, `tool_resolve`).
- Sections `00` and `H` overlap on workspace checks on purpose (the former checks stage-one readiness, the latter checks content completeness).

## Using it as a skill

Place the whole directory in the workspace skill library; DSH and agent frameworks compatible with `SKILL.md` frontmatter will pick it up:

```
<workspace>\.agents\skills\win-env-bootstrap\
```

Then trigger it with "装环境" / "换电脑" / "bootstrap". Alternatively run the scripts under `scripts\` directly; the full functionality is there.

## Repository documents

- [SKILL.md](SKILL.md): agent trigger and execution handbook (check table, parameters, traps, migration flow, MCP).
- [MAINTAINING.md](MAINTAINING.md): maintainer handover (file map, invariants, tests and CI, change checklist, known gaps).
- [docs/维护日志.md](docs/维护日志.md): maintenance log in reverse chronological order; [docs/](docs/) also holds archived audit reports (historical documents, not a description of current behaviour).

## License

MIT
