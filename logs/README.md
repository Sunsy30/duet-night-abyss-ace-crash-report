# Logs

Repo paths mirror the original in-game log directory structure, so a
developer can see where each log came from.

## Launcher log excerpt

**Original logical path:**

```text
<GameRoot>\EMLauncher\Saved\Logs\EMLauncher-backup-2026.12.03-04.30.07.log
```

**Original logical directory:**

```text
<GameRoot>\EMLauncher\Saved\Logs\
```

**Repo path (mirrors the original directory):**

```text
logs/EMLauncher/Saved/Logs/EMLauncher-exit-20261203.txt
```

This is the last 100 lines before the launcher exited at
`2026-12-03 12:30:07` local time (UTC+8). Internal log timestamps are UTC.
The 12:30 session was rotated to the `EMLauncher-backup-2026.12.03-04.30.07.log`
file; the current `EMLauncher.log` belongs to a later 14:31 session.

## Game log directory (not included)

```text
<GameRoot>\DNA Game\EM\Saved\Logs\
  EM.log
  EM-backup-*.log
  cef3.log
```

## Why full logs are not included

Full launcher/game logs and raw `.evtx` event logs may contain account,
session, network, or environment details. They are not included here and can
be provided to the vendor through a private channel if needed.

The curated event summary is in
[`../../analysis/system-events.txt`](../../analysis/system-events.txt).

