# Logs

Repo paths mirror the original in-game/system directories.

## Included raw originals

| Repo path | Original logical location |
|---|---|
| `logs/EMLauncher/Saved/Logs/` | `<GameRoot>\EMLauncher\Saved\Logs\` |
| `logs/DNA Game/EM/Saved/Logs/` | `<GameRoot>\DNA Game\EM\Saved\Logs\` |
| `logs/DNA Game/EM/Saved/Crashes/` | `<GameRoot>\DNA Game\EM\Saved\Crashes\` |
| `logs/Windows/System32/winevt/Logs/System.evtx` | `%SystemRoot%\System32\winevt\Logs\System.evtx` |
| `logs/Windows/System32/winevt/Logs/Application.evtx` | `%SystemRoot%\System32\winevt\Logs\Application.evtx` |
| `dump/LiveKernelReports/` | `%SystemRoot%\LiveKernelReports\` (dumps under 100MB) |
| `raw/ProgramData/AntiCheatExpert/ace-drc.dat` | `%ProgramData%\AntiCheatExpert\ace-drc.dat` |

`logs/EMLauncher/Saved/Logs/EMLauncher-exit-20261203.txt` is a 100-line
shutdown excerpt in addition to the full launcher logs.

## Excluded

- `%SystemRoot%\LiveKernelReports\UcmUcsiCx.sys-20261202-1952.dmp`
  (1001.7MB, exceeds GitHub's 100MB per-file limit).
- Any other file >= 100MB.
- Local scripts or automation tools (not game logs).

## Launcher exit excerpt

The 12:30 session was rotated to
`<GameRoot>\EMLauncher\Saved\Logs\EMLauncher-backup-2026.12.03-04.30.07.log`;
the current `EMLauncher.log` belongs to a later 14:31 session. The excerpt
keeps the last 100 lines before the launcher exited at
`2026-12-03 12:30:07` local time (UTC+8). Internal log timestamps are UTC.

## Privacy

The raw logs and event logs may contain account names, session data,
network details, or local file-system paths. This repository is private;
do not publish it or share the raw files outside the vendor/support channel.

The curated event summary is in
[`../analysis/system-events.txt`](../analysis/system-events.txt).
