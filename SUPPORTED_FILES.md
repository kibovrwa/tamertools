# Supported Files

TamerTools reads only files that you explicitly choose in your browser. Recognition is based on the supported file name (case-insensitive) and each input is then checked locally. The tool does not scan directories, inspect a full game installation, or execute files.

## Supported and parsed

| Selected file | Local parsing currently performed | What this does not prove |
|---|---|---|
| `Info.json` | Valid JSON-object structure; `PackageName`, `IsServer`, `Version`, and declared dependencies when present. | Installation, dependency satisfaction, compatibility, or successful loading. |
| `PalModSettings.ini` | Readable INI key/value structure; `ActiveModList` and `PackageName` when present. | That a package actually loaded, is current, or is compatible. |
| `UE4SS.log` | UE4SS-style signature, observed loading-style module names, and error-like entries. | Loader version validity, a crash cause, a conflicting Mod, or a clean load. |

## Recognized but limited

| Selected file | Limited condition | Result boundary |
|---|---|---|
| `Info.json` | Invalid JSON or a JSON value that is not an object. | Reported as unsupported or unreadable; no metadata is inferred. |
| `PalModSettings.ini` | Empty input or no readable `ActiveModList` / `PackageName` field. | Reported as unsupported or limited; no active Mod list is guessed. |
| `UE4SS.log` | Selected text lacks a UE4SS or structured-log signature, or contains no matched error-like line. | Reported as unsupported or unknown; absence of a match is not proof of a clean load. |

Files over the current 5 MB browser-side limit are skipped. Empty recognized files are shown as limited and cannot produce a complete analysis.

## Not supported

- File names other than `UE4SS.log`, `PalModSettings.ini`, and `Info.json`
- Raw game folders or automatic directory scans
- Save files, archive files, Mod packages, DLLs, PAK files, executables, and crash dumps
- Generic logs and configuration files that do not use one of the supported names

## Not yet parsed

TamerTools does not yet parse Mod binaries/packages, PAK archives, save data, full install layouts, loader binaries, crash dumps, version databases, load order outside the selected files, or remote compatibility data. It does not determine universal compatibility or a unique root cause.
