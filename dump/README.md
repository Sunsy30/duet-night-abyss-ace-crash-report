# Kernel minidump

This directory contains the original Windows kernel crash dump for the
0x0000000A report.

| Item | Value |
|---|---|
| File | `120326-19796-01.dmp` |
| Size | 5,670,222 bytes |
| SHA256 | `9C52770146F9D476E8D678CD9B2BEAD06C819583DB71496EB3BE75430EA4393C` |
| Source | `%SystemRoot%\Minidump\120326-19796-01.dmp` |
| Format | PAGEDU64, triage dump |
| BugCheck | `0x0000000A (0x8, 0x2, 0x1, 0xFFFFF803B20FC6A8)` |

## Warning

A kernel dump can contain fragments of memory from the crashed system,
including paths, process names, and other runtime data. This repository is
**private**, and the dump should only be shared with the game vendor/support
staff who need it for diagnosis. Do not redistribute it publicly.

## Opening the dump

With WinDbg / WinDbg Preview:

```text
windbg -z 120326-19796-01.dmp
```

Then run:

```text
!analyze -v
```

The key results are also summarized in
[`../analysis/crash-analysis.txt`](../analysis/crash-analysis.txt).

