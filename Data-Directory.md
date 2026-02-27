## 1. Overview
```
Load64/
├── load64.toml
├── cache/
├── controllers/
├── controller-families/
├── games/
├── lists/
├── profiles/
└── state/
```

## 2. Contents

| Path | Description | Reference |
|------|-------------|-----------|
| load64.toml | Main configuration file defining application and emulator settings | [Load!64 Configuration](Load64-Configuration) |
| cache/ | Stores optimized library data for fast application startup | [Audit](Audit#cache) |
| controllers/ | Device-specific controller configurations | [Controllers](Controllers) |
| controller-families/ | Reusable controller configuration templates | [Controller Families](Controller-Families) |
| games/ | Game library with metadata, ROMs, snapshots, and launch configurations | [Games](Games), [Media](Media), [ROMs](ROMs), [Snapshots](Snapshots) |
| lists/ | User-defined game lists for organising and filtering the library | [Lists](Lists) |
| profiles/ | Reusable launch configurations shared across multiple games | [Profiles](Profiles) |
| state/ | Application runtime state persistence | [State](State) |
