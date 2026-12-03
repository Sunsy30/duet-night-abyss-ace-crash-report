# 《二重螺旋》Windows 0x0000000A 蓝屏问题反馈（ACE-BASE.sys）

**提交人：** Sunsy30（GitHub）  
**游戏 UID：** 1004831133416  
**反馈日期：** 2026-12-03

> 本仓库是玩家侧技术反馈，不代表官方结论。仓库当前为私有；原始 minidump 位于 [`dump/`](dump/)，仅限被邀请的 collaborator 下载。该文件可能包含崩溃时的内存片段，请勿公开转发。

## 一、问题摘要

2026-12-03 13:16:54，本机在**未运行游戏、启动器已退出约 46 分钟**的情况下发生 Windows 蓝屏，错误码：

```text
0x0000000A (0x8, 0x2, 0x1, 0xFFFFF803B20FC6A8)
IRQL_NOT_LESS_OR_EQUAL
```

分析 `%SystemRoot%\Minidump\120326-19796-01.dmp` 后，崩溃指令位于：

```text
ntoskrnl!KeStackAttachProcess+0x1E8
```

调用栈上有多层 `ACE-BASE.sys` 返回地址。时间线显示：启动器退出时 `ACE-CORE` 已卸载，但 `ACE-BASE` 仍驻留内核，约 46 分钟后触发本次蓝屏。怀疑与 ACE-BASE 的进程附加/后台扫描路径有关，希望官方协助确认并修复。

> 说明：本次是完整的 BugCheck，有 minidump；另有一次 12-02 的硬挂（无 dump），作为疑似相关现象附在后面。

## 二、环境信息

| 项目 | 信息 |
|---|---|
| 操作系统 | Windows 11 家庭版 中文版 10.0.26300（64 位） |
| 机型 | LENOVO 82JW（Legion 5 15ACH6H） |
| CPU | AMD Ryzen 5 5600H（6 核 12 线程） |
| 内存 | 64 GB（59.9 GB 可用） |
| 核显 | AMD Radeon Graphics，驱动 31.0.21927.4000（2026-11-24） |
| 独显 | NVIDIA GeForce RTX 3050 Laptop，驱动 32.0.15.8129（2025-09-05） |
| BIOS | HHCN37WW（2024-01-17） |
| 启动器 | `EMLauncher.exe`，文件日期 2026-11-16 |
| 游戏主程序 | `EM-Win64-Shipping.exe`，文件日期 2026-12-01 |

ACE 组件版本（崩溃时）：

| 组件 | 版本 / 说明 |
|---|---|
| `ACE-BASE.sys` | **1.0.2603.17210**，PE 时间戳 2026-03-20，崩溃时已加载 |
| 游戏目录 `ACE-CORE.sys` | **29.6.2608.440**（2026-08 构建） |
| 游戏目录 `ACE-Service64.exe` | 29.6.2608.244 |
| 12:30 卸载的过滤驱动 | `ACE-CORE106010076`、`ACE-CORE206010076`（2026-08-24） |

补充：崩溃后再次启动游戏时，ACE 组件被重新安装/更新，`ACE-BASE.sys` 文件时间变为 2026-12-03 14:35，但版本仍为 1.0.2603.17210；`ACE-CORE` 仍为 29.6.2608.440。目前游戏已重新启动，尚未再次出现 0xA。

## 路径说明（逻辑位置）

为避免暴露个人文件系统路径，本文使用以下逻辑位置：

| 逻辑路径 | 实际含义 |
|---|---|
| `<GameRoot>` | 游戏安装根目录（包含 `EMLauncher.exe`、`DNA Game`、`EMLauncher`、`Engine` 等） |
| `<GameRoot>\EMLauncher\Saved\Logs\` | 启动器日志目录 |
| `<GameRoot>\DNA Game\EM\Saved\Logs\` | 游戏日志目录 |
| `%ProgramData%\AntiCheatExpert\` | ACE 数据/状态目录（如 `ace-drc.dat`） |
| `%ProgramFiles%\AntiCheatExpert\` | ACE 安装目录 |
| `%SystemRoot%\System32\drivers\ACE-BASE.sys` | ACE 内核驱动 |
| `%SystemRoot%\Minidump\` | Windows 内核转储目录 |

> 本次崩溃时游戏进程 `EM-Win64-Shipping.exe` 并未运行，因此 dump 中没有游戏模块的内存基址；以上是文件系统逻辑位置。

## 三、时间线

| 时间（本地，UTC+8） | 事件 |
|---|---|
| 12-03 03:19 | 启动器启动，进入游戏 |
| 12-03 03:51 | 游戏日志最后一次关闭（游戏退出） |
| 12-03 12:30:03 / 12:30:04 | `ACE-CORE106010076`、`ACE-CORE206010076` 文件系统过滤驱动成功卸载 |
| 12-03 12:30:07 | 启动器日志记录退出（12:30 会话已轮转为 `EMLauncher-backup-2026.12.03-04.30.07.log`） |
| 12-03 13:16:54 | 系统蓝屏 0x0000000A |
| 12-03 13:53:32 | 重新开机 |
| 12-03 13:53:52 | 系统事件 1001 记录 BugCheck 并生成 minidump |
| 12-03 14:30–14:35 | 再次启动游戏，ACE 组件重新安装/更新，观察中 |

关键点：游戏退出后启动器仍保持了较长时间；启动器退出时 ACE-CORE 正常卸载，但 **ACE-BASE 没有随之卸载**，约 46 分钟后发生蓝屏。

## 四、崩溃转储分析

### 4.1 BugCheck 参数

```text
BugCheckCode : 0x0000000A
Param1       : 0x0000000000000008   （被访问的地址）
Param2       : 0x0000000000000002   （IRQL = DISPATCH_LEVEL）
Param3       : 0x0000000000000001   （写操作）
Param4       : 0xFFFFF803B20FC6A8   （出错指令地址）
```

### 4.2 出错地址映射

```text
ntoskrnl 加载基址 : 0xFFFFF803B1E00000
出错偏移          : +0x2FC6A8
最近导出函数      : KeStackAttachProcess（起始 0x2FC4C0）
即                : KeStackAttachProcess + 0x1E8
```

### 4.3 调用栈中的 ACE-BASE 帧

```text
ntoskrnl!KeStackAttachProcess+0x1E8
ACE-BASE.sys+0x76636
ACE-BASE.sys+0x7678B
ACE-BASE.sys+0x79D2A
ACE-BASE.sys+0x7E5F1
ACE-BASE.sys+0x255E3
ACE-BASE.sys+0x40ED3F
ACE-BASE.sys+0xF4764
ACE-BASE.sys+0x407624
ACE-BASE.sys+0x85000
ACE-BASE.sys+0x3E242
ACE-BASE.sys+0x42F5C9
ACE-BASE.sys+0x3D9E0
```

`ACE-BASE.sys` 在崩溃时的加载信息：

```text
基址 : 0xFFFFF80341400000
大小 : 0x680000
版本 : 1.0.2603.17210
```

### 4.4 初步判断

- 崩溃发生在 `KeStackAttachProcess` 内部，参数显示在 **DISPATCH_LEVEL** 下向地址 `0x8` 执行写操作，符合“无效/空进程对象 + 偏移 0x8”或“在过高 IRQL 调用进程附加”的特征。
- 调用栈上连续出现 `ACE-BASE.sys` 返回地址，说明是 ACE-BASE 的代码路径调用了 `KeStackAttachProcess`。
- 转储的已加载模块列表中能看到 `ACE-BASE.sys`，但**没有 ACE-CORE**；与 12:30 ACE-CORE 已卸载、ACE-BASE 残留的时间线一致。
- 本次 dump 中没有 GPU 超时（TDR）、WHEA 或 AMD/NVIDIA 驱动相关栈帧，暂不支持“显卡/显卡驱动导致”的判断。

### 4.5 ACE-BASE 文件完整性

已对比 `%SystemRoot%\System32\drivers\ACE-BASE.sys` 与 `<GameRoot>\...\AntiCheatExpert\ACE-BASE.sys`：

- 版本、大小、PE 时间戳一致；
- 所有 PE 节区（`.text`、`.rdata`、`.data` 等）哈希完全一致；
- 仅 66 字节差异位于 PE 头/签名区，数字签名有效（Microsoft Windows Hardware Compatibility Publisher）。

因此暂可排除“ACE-BASE 文件损坏或被替换”的情况，问题更像是该版本驱动在特定调用路径下的缺陷。

## 五、已做的排查与修复

1. **重新安装/更新 ACE**：崩溃后通过官方启动器重新安装 ACE 组件，`ACE-BASE.sys` 文件时间已更新，但版本仍为 1.0.2603.17210。
2. **显卡驱动**：AMD 核显驱动已更新至 31.0.21927.4000（2026-11-24）；NVIDIA 驱动为 32.0.15.8129。
3. **硬件状态**：已检查 SSD 健康状态与 WHEA 记录，未发现异常；本次 dump 也没有 GPU TDR。
4. **其他驱动**：崩溃时 MuMu、UU、ExceedShare 等驱动均处于正常状态，且调用栈上没有这些驱动。
5. **复现情况**：无法稳定复现。可参考的时间线是：启动器退出、ACE-CORE 卸载后，ACE-BASE 仍驻留，随后在空闲状态蓝屏。

## 六、希望官方协助确认 / 修复

1. 请确认 `ACE-BASE 1.0.2603.17210` + `ACE-CORE 29.6.2608.440` 是否为当前正确的组件组合；如果不是，请提供正确的修复/更新包。
2. 请确认 ACE-BASE 在启动器/游戏退出后**是否应该卸载**。目前观察到 ACE-CORE 已卸载但 ACE-BASE 仍驻留，随后触发 0xA；如果这是异常状态，请修复其生命周期。
3. 如果这是已知问题，请告知修复版本或临时规避方案；如果暂时无法修复，请给出“退出游戏后如何安全卸载 ACE-BASE”的官方建议。
4. 需要的话，我可以提供 minidump、系统事件日志、启动器/游戏日志，配合做进一步定位；也可以按官方要求运行诊断版本或开启 ACE 日志。

## 七、可提供的材料

- Minidump：`%SystemRoot%\Minidump\120326-19796-01.dmp`（5,670,222 字节）
- 系统事件：1001（BugCheck）、41（Kernel-Power）、6008（意外关机）
- 日志：完整原始日志已包含在 `logs/EMLauncher/Saved/Logs/`、
  `logs/DNA Game/EM/Saved/Logs/` 和 `logs/DNA Game/EM/Saved/Crashes/`
- ACE 文件版本清单、`dxdiag` / `msinfo32`（如需要）
- 备注：原始 minidump 位于 `dump/120326-19796-01.dmp`；本仓库为私有，仅 collaborator 可下载，请勿公开转发。

## 八、给开发参考的定位建议（可选）

以下仅作为排查方向，供反作弊/客户端开发参考：

1. 检查 `ACE-BASE.sys 1.0.2603.17210` 中调用 `KeStackAttachProcess` 的路径（栈上偏移约 `+0x76636` 至 `+0x7E5F1`），确认：
   - 调用时 IRQL 是否 <= APC_LEVEL；
   - 传入的 EPROCESS 是否经过引用/有效性校验；
   - `KeStackAttachProcess` / `KeUnstackDetachProcess` 是否严格配对。
2. 在启动器/游戏退出时，确保 ACE-BASE 的后台工作线程停止，并随 ACE-CORE 一起卸载，避免残留驱动在空闲时扫描进程。
3. 统一 ACE-BASE / ACE-CORE / ACE-Service 的版本与更新流程，避免旧版 ACE-BASE 与新版 ACE-CORE 混用。
4. 建议在进程附加/分离路径增加 ETW/WPP 日志，记录 PID、EPROCESS 和 IRQL，便于下次复现时直接定位。

## 历史相关现象（疑似，仅供关联参考）

2026-12-02 19:47–19:49 左右，本机发生过一次**硬挂**（系统无响应，随后强制重启）：

- 系统事件 41：`BugcheckCode = 0`，没有生成 minidump；
- 当时正在启动游戏，ACE 驱动在 19:49 左右有更新/重载活动；
- 与本次 0xA 的共同点是 ACE 驱动参与，但该次没有 BugCheck，不能作为同一问题的确证。

## 附件说明

本仓库包含：

- 原始 minidump：`dump/120326-19796-01.dmp`（本仓库为私有，仅 collaborator 可下载；可能含崩溃时的内存片段，请勿公开转发）；
- 完整原始日志：`logs/EMLauncher/Saved/Logs/`、`logs/DNA Game/EM/Saved/Logs/`、`logs/DNA Game/EM/Saved/Crashes/`；
- Windows 事件日志：`logs/Windows/System32/winevt/Logs/System.evtx`、`Application.evtx`；
- LiveKernelReports：`dump/LiveKernelReports/` 下小于 100MB 的 dump；
- ACE 数据文件：`raw/ProgramData/AntiCheatExpert/ace-drc.dat`；
- 脱敏分析、事件摘要、版本和哈希：`analysis/`；
- 启动器退出摘录：`logs/EMLauncher/Saved/Logs/EMLauncher-exit-20261203.txt`。

不包含：

- `%SystemRoot%\LiveKernelReports\UcmUcsiCx.sys-20261202-1952.dmp`（1001.7MB，超过 GitHub 单文件 100MB 限制）；
- 任何本地脚本或自动化工具。

原始 dump 的 SHA256 和 ACE-BASE 文件哈希见 [`analysis/hashes.txt`](analysis/hashes.txt)。

