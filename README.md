# TamerTools — Palworld Mod Troubleshooting Tool

https://tamertools.gg/

TamerTools is a **Public Beta** browser tool for evidence-first Palworld Mod troubleshooting. It helps organize what selected local files visibly show and what still needs checking before you make a reversible change.

## Local by design

- Browser-local processing for files you explicitly select
- No account required
- No file upload for analysis
- No cloud storage of analysis content
- A Synthetic Demo is available to show the report format without selecting a personal file

The report can show extracted facts, deterministic checks, heuristic indicators, and unknowns. It does **not** guarantee a unique crash cause, a conflicting Mod, compatible installation, successful runtime loading, or a fix.

## Current file coverage

TamerTools currently recognizes and locally reads these selected file names:

- `UE4SS.log`
- `PalModSettings.ini`
- `Info.json`

The exact coverage, limited states, and unsupported inputs are documented in [SUPPORTED_FILES.md](SUPPORTED_FILES.md). TamerTools does not scan a game directory, inspect save files, or execute files.

## Use and contribute safely

- Use the tool: https://tamertools.gg/
- Submit a solved case: https://tamertools.gg/submit-a-solved-case/
- Read the privacy boundary: [PRIVACY.md](PRIVACY.md)
- Report a public documentation or browser-tool bug: use the repository’s Bug report template with only redacted, publicly safe text.
- Report a security concern or ask about an inspected redacted case: [SECURITY.md](SECURITY.md)

Never post raw logs, save files, credentials, tokens, local paths, server information, complete configurations, or executable files in a GitHub Issue.

## Repository boundary

**This repository contains public product documentation, not the TamerTools application source code.**

It is not an open-source repository, does not include a software license, and does not accept pull requests containing product source, private research, real user reports, or test fixtures.
