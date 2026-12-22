# macjunk

A terminal tool that scans your Mac for unnecessary files — caches, logs, dev tool junk — and lets you clean them interactively.

```
          _
      ___|_|___
     |_________|    macjunk v1.0.0
        |     |     macOS junk cleaner
        |     |
        |_____|
```

## Install

```bash
brew tap GalileaRestrepo/macjunk
brew install macjunk
```

## Usage

```bash
macjunk              # interactive scan + clean
macjunk -n           # dry-run (shows what would be deleted)
macjunk -y           # auto-clean all safe items
macjunk --help
```

## What it scans

| Category | Safe? |
|---|---|
| App Caches | ✓ safe |
| User Logs | ✓ safe |
| Trash | ✓ safe |
| npm / pip / Homebrew / Yarn / Cargo / CocoaPods caches | ✓ safe |
| Xcode DerivedData & iOS Simulator caches | ✓ safe |
| Claude vm_bundles | ✓ safe |
| VS Code / Cursor extension caches | ✓ safe |
| Xcode Archives | ⚠ review |
| iOS Backups | ⚠ review |
| Docker VM data | ⚠ review |

Items marked **review** are shown in the table but never auto-deleted — you must pick them manually.

## License

MIT
