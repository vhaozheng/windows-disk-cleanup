# Contributing

## Goals

Keep this project safe, practical, and predictable for Windows disk cleanup work.

Prefer improvements that:

- reduce the chance of destructive mistakes
- make scan output easier to interpret
- improve migration and restore reliability
- keep destination-drive recommendations dynamic

## Scope

Good contributions include:

- better scan coverage for common Windows growth hotspots
- safer heuristics for cleanup classification
- more robust migration validation
- clearer restore note generation
- better documentation and examples

Avoid contributions that:

- blindly delete Windows-managed directories
- hard-code migration targets such as always using `F:`
- remove review-first safety checks

## Local Testing

Run representative smoke tests after changing scripts.

### Scan

```powershell
powershell -ExecutionPolicy Bypass -File scripts/scan_disk_usage.ps1 -Drive C
```

### Save a baseline

```powershell
powershell -ExecutionPolicy Bypass -File scripts/scan_disk_usage.ps1 `
  -Drive C `
  -SavePath C:\Temp\c-drive-baseline.json
```

### Compare two scans

```powershell
powershell -ExecutionPolicy Bypass -File scripts/compare_disk_baseline.ps1 `
  -BaselinePath C:\Temp\older.json `
  -CurrentPath C:\Temp\newer.json
```

### Suggest migration targets

```powershell
powershell -ExecutionPolicy Bypass -File scripts/suggest_migration_targets.ps1 `
  -SourcePath C:\Users\Administrator\Documents
```

### Test migration on a disposable folder

```powershell
powershell -ExecutionPolicy Bypass -Command "& 'scripts/migrate_directory_with_junction.ps1' `
  -SourcePath 'C:\Temp\sample-folder' `
  -DestinationRoot 'D:\migration-test' `
  -RestoreGuidePath 'D:\migration-test\restore.md' `
  -Confirm:`$false"
```

## Validation

If your Python environment includes `PyYAML`, you can also run the Codex skill validator:

```powershell
python C:\Users\Administrator\.codex\skills\.system\skill-creator\scripts\quick_validate.py .
```

## Style

- Keep `SKILL.md` optimized for Codex invocation, not for long human tutorials.
- Keep `README.md` optimized for GitHub readers.
- Use imperative instructions in skill docs.
- Prefer explicit safety checks over convenience shortcuts.
