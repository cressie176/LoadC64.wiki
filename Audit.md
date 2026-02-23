## 1. Overview
The audit process validates the Load!64 game library and ensures all configuration files, media, ROMs, and snapshots meet requirements before building a cache. Load!64 uses a two-file caching system to enable fast application startup:

```
cache/
├── library.data
└── library-index.toml
```

The audit process executes during cache rebuild when:

- Cache files are missing
- Cache index file is invalid or corrupted
- Cache index digest does not match the recomputed hash (files have changed)
- User manually triggers a library refresh

## 2. Game Library Data

**Purpose**: Stores the serialized game library model in a binary format optimized for fast deserialization.<br/>
**Location**: `<data-dir>/cache/library.data`<br/>
**Required**: Yes (auto-created by audit)<br/>

This file contains the complete in-memory representation of the game library after parsing and validating all configuration files. On startup, Load!64 deserializes this file directly into memory, avoiding the need to re-parse hundreds or thousands of TOML files. This provides near-instantaneous library loading even for large collections.

The file is regenerated whenever the audit process runs.

## 3. Cache Index

**Purpose**: Contains a deterministic fingerprint of all input files to detect when the cache becomes stale.<br/>
**Location**: `<data-dir>/cache/library-index.toml`<br/>
**Required**: Yes (auto-created by audit)<br/>

This file stores a cryptographic hash computed from the paths, sizes, and modification times of all library input files. On startup, Load!64 recomputes this hash and compares it to the cached value. If they differ, the cache is stale and the audit process runs to rebuild it.

**File format**:

| Name            | Type    | Required | Notes                                                                 |
|-----------------|---------|----------|-----------------------------------------------------------------------|
| version         | integer | yes      | Cache index schema version. Increment if the algorithm changes.       |
| hash_algorithm  | string  | yes      | Hash algorithm used to compute the digest, e.g. `blake3`.             |
| digest          | string  | yes      | Lowercase hexadecimal hash of the canonical input byte sequence.      |

### 3.1 Example

```toml
version = 1
hash_algorithm = "blake3"
digest = "6d3a2f0f0d7f2e0f9c1a9f6f6f2b5c3b0d9e4a0a2f4b1c8e3a9d2b1c0e7f1234"
```

## 4. Cache Index Generation

The cache index provides a deterministic fingerprint to detect when library files have changed using the following process:

1. Enumerate the following files:
    - `load64.toml`
    - `games/*/game.toml`
    - `games/*/library.toml`
    - `games/*/roms/*`
    - `games/*/media/*`

2. Record each file's path, size, and mtime.
3. Sort the file records by `path` in ascending lexicographic order.
4. Build canonical string in the format `<path>\0<size>\0<mtime>\n`.
5. Compute a blake3 hash of the resulting byte sequence.
6. Convert the hash to a lowercase hexadecimal string.
7. Persist the algorithm version, hash algorithm used, and digest.

**Cache validation**: On startup, Load!64 recomputes the index hash and compares it to the cached digest. If they differ, the cache is stale and audit runs to rebuild it.

## 5. Validation

The audit process validates the data directory to ensure all configuration files, media, ROMs, and snapshots meet requirements before building the cache.

### Load!64 Configuration (load64.toml)

See [[Load64 Configuration]] for field specifications.

| Check | Severity | Notes |
|-------|----------|-------|
| Valid data types for all fields | Error | Type mismatches prevent deserialization |
| Log level is valid if specified | Error | See [[Load64 Configuration]] for valid log levels |
| Platform binary paths are valid if specified | Error | Paths must be absolute and point to valid VICE binaries |

### Controller Configuration

When building the controller configuration cache, the audit validates the merged configuration after merging controller-specific overrides with controller family defaults.

| Check | Severity | Notes |
|-------|----------|-------|
| All controls have required fields (control_name, canonical_name, event, display_order) | Error | Final merged configuration must be complete |
| All display_order values are unique | Error | Prevents ambiguous control ordering |
| All control_name values are unique | Error | Prevents duplicate control definitions |
| Event identifiers are unique across controls | Warning | Multiple buttons can legitimately fire the same event |

### Game Configuration (game.toml)

See [[Game Configuration File]] for field specifications.

| Check | Severity | Notes |
|-------|----------|-------|
| Required fields present (id, title) | Error | Minimum fields for a valid game entry |
| Valid data types for all fields | Error | Type mismatches prevent deserialization |
| Game id is unique across library | Error | Duplicate IDs cause conflicts |
| Platform identifiers are valid | Error | See [[Game Configuration File]] for valid platforms |
| At least one platform has installed VICE binary | Warning | Game marked as unlaunchable if no platforms available |
| Port assignments are valid | Error | See [[Game Configuration File]] for valid port values |
| Control IDs and display order are valid | Error | Must reference defined controls |
| Cheat addresses are hexadecimal | Error | Invalid format prevents parsing |
| Cheat values are 0-255 | Error | Outside valid byte range |

### Launch Configuration (launch.toml)

See [[Launch Configuration File]] for field specifications.

| Check | Severity | Notes |
|-------|----------|-------|
| Profile references are valid | Error | Must reference existing [[Profiles]] |
| Autosave frequency and retention formats are valid | Error | See [[Duration Formats]] for valid syntax |
| Control mappings reference game.toml controls | Error | Unmapped controls cause runtime errors |
| ROM filenames exist in roms/ directory | Error | Missing ROMs prevent game launch |
| VICE arguments syntax is valid | Error | See [[VICE Argument Merging]] for syntax rules |

### Library Configuration (library.toml)

See [[Library Configuration File]] for field specifications.

| Check | Severity | Notes |
|-------|----------|-------|
| Boolean and string values are valid | Error | Type mismatches prevent deserialization |
| sort_title format is valid if specified | Error | Invalid format causes sorting errors |

### Media Files

See [[Media]] for file specifications.

| Check | Severity | Notes |
|-------|----------|-------|
| File exists and is readable | Warning | Image excluded from cache |
| Valid format | Warning | See [[Media]] for supported formats. Image excluded from cache |
| Dimensions match requirements | Warning | See [[Media]] for required dimensions. Image excluded from cache |
| File is not corrupted or truncated | Warning | Image excluded from cache |

### ROM Files

See [[ROMs]] for file specifications.

| Check | Severity | Notes |
|-------|----------|-------|
| ROM files referenced in launch.toml exist | Warning | Game marked as unlaunchable in state.toml |
| Files are readable | Warning | Game marked as unlaunchable in state.toml |
| Supported format | Warning | See [[ROMs]] for supported formats. Game marked as unlaunchable in state.toml |
| Files are not corrupted | Warning | Game marked as unlaunchable in state.toml |

### Snapshot Files

See [[Snapshots]] for file specifications.

| Check | Severity | Notes |
|-------|----------|-------|
| Valid VICE snapshot format | Warning | See [[Snapshots]] for supported formats. Snapshot marked as unlaunchable in state.toml |
| Not corrupted or truncated | Warning | Snapshot marked as unlaunchable in state.toml |
| Readable by VICE version | Warning | Snapshot marked as unlaunchable in state.toml |

Snapshot files are optional and do not cause validation failure if missing.

## 6. Example Output

```
Error: games/example--12345/game.toml
  - Missing required field: id

Error: games/example--12345/game.toml
  - Invalid platform identifier: C65 (valid: C64, C128, VIC20, PLUS4, PET)

Warning: games/example--12345/game.toml
  - No installed VICE binary for platforms: [VIC20, PLUS4]
  - Game marked as unlaunchable

Warning: games/example--12345/media/title-screen.png
  - Incorrect dimensions: 1920×1080 (expected 1280×800)

Warning: games/example--12345/roms/disk-b.d64
  - File not found (referenced in launch.toml)
  - Game marked as unlaunchable
```
