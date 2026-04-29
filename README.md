# windows-disk-cleanup

A Codex skill for analyzing Windows disk pressure, comparing storage growth over time, identifying low-risk cleanup candidates, and migrating large folders to another drive without hard-coding the destination.

## Features

- Scan a Windows drive and surface the largest directories and files
- Save scan results as JSON for later comparison
- Compare two scans to explain what grew since the last cleanup
- Separate low-risk cleanup candidates from review-first and avoid-delete paths
- Suggest migration destinations based on available local drive space
- Migrate a directory to another drive and preserve the original path with a junction
- Append restore instructions after migration

## Project Layout

```text
windows-disk-cleanup/
+-- agents/
|   +-- openai.yaml
+-- references/
|   +-- safety-categories.md
+-- scripts/
|   +-- compare_disk_baseline.ps1
|   +-- migrate_directory_with_junction.ps1
|   +-- scan_disk_usage.ps1
|   +-- suggest_migration_targets.ps1
+-- CONTRIBUTING.md
+-- LICENSE
+-- README.md
`-- SKILL.md
```

## Who This Is For

Use this project when:

- your `C:` drive is almost full
- you want to know what changed since the last cleanup
- you need a safer workflow than manually deleting random folders
- you want to move large app or tool directories to another drive while preserving path compatibility

## Quick Start

### 1. Scan current usage

```powershell
powershell -ExecutionPolicy Bypass -File scripts/scan_disk_usage.ps1 -Drive C
```

### 2. Save a baseline for future comparison

```powershell
powershell -ExecutionPolicy Bypass -File scripts/scan_disk_usage.ps1 `
  -Drive C `
  -SavePath C:\Temp\c-drive-baseline.json
```

### 3. Compare growth between two scans

```powershell
powershell -ExecutionPolicy Bypass -File scripts/compare_disk_baseline.ps1 `
  -BaselinePath C:\Temp\older.json `
  -CurrentPath C:\Temp\newer.json
```

### 4. Suggest destination drives for migration

```powershell
powershell -ExecutionPolicy Bypass -File scripts/suggest_migration_targets.ps1 `
  -SourcePath C:\Users\Administrator\Documents\SHARE
```

### 5. Migrate a large directory

```powershell
powershell -ExecutionPolicy Bypass -File scripts/migrate_directory_with_junction.ps1 `
  -SourcePath C:\Users\Administrator\AppData\Local\Arduino15\packages `
  -DestinationRoot X:\migrated-from-c `
  -RestoreGuidePath X:\restore-guides\arduino15-packages.md
```

## Safety Model

This project intentionally does not behave like a blind one-click cleaner.

- It distinguishes low-risk caches from review-first user or application data.
- It flags Windows-managed paths that should not be manually deleted.
- It suggests migration destinations dynamically instead of assuming a fixed backup drive.
- It favors backup and restore documentation when path-changing operations are involved.

Read [references/safety-categories.md](references/safety-categories.md) before deleting or migrating anything non-trivial.

## Using as a Codex Skill

The human-facing project overview lives in this `README.md`.

The Codex-facing skill instructions live in [SKILL.md](SKILL.md), and UI metadata lives in [agents/openai.yaml](agents/openai.yaml).

## Development Notes

- Scripts are written for PowerShell on Windows.
- The skill was manually smoke-tested with representative scan, compare, migration suggestion, and junction migration flows.
- The bundled `skill-creator` validation helper may require `PyYAML` in the local Python environment.

## License

This project currently uses the MIT License. If you want a different open-source license, replace [LICENSE](LICENSE) and update downstream references accordingly.
