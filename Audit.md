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
5. Compute a hash of the resulting byte sequence using BLAKE3.
6. Convert the hash to a lowercase hexadecimal string.
7. Persist the algorithm version, hash algorithm name, and digest.

**Recommended hash algorithm**: [BLAKE3](https://github.com/BLAKE3-team/BLAKE3) - Extremely fast cryptographic hash function, ideal for file integrity checking. Rust implementation: [blake3 crate](https://crates.io/crates/blake3).

**Cache validation**: On startup, Load!64 recomputes the index hash and compares it to the cached digest. If they differ, the cache is stale and audit runs to rebuild it.

## 5. Validation

The audit process validates the data directory to ensure all configuration files, media, ROMs, and snapshots meet requirements before building the cache.

**Severity levels**:
- **Fatal**: Aborts the audit process and prevents cache generation
- **Error**: Affected game excluded from cache, audit continues with remaining games
- **Warning**: Recorded in state.toml, may affect launchability, audit continues

### Load!64 Configuration (load64.toml)

| Check | Severity | Notes |
|-------|----------|-------|
| Valid data types for all fields | Fatal | Type mismatches prevent deserialization |
| Log level is valid if specified | Fatal | Invalid log level prevents deserialization |
| Platform binary paths are valid if specified | Fatal | Paths must be absolute and point to valid VICE binaries |

See [[Load64 Configuration]] for field specifications.

### Controller Configuration

When building the controller configuration cache, the audit validates the merged configuration after merging controller-specific overrides with controller family defaults.

| Check | Severity | Notes |
|-------|----------|-------|
| All controls have required fields (control_name, canonical_name, event, display_order) | Fatal | Final merged configuration must be complete |
| All control_name values are unique | Fatal | Prevents duplicate control definitions |
| All display_order values are unique | Warning | Non-unique values result in non-deterministic ordering |
| Event identifiers are unique across controls | Warning | Multiple buttons can legitimately fire the same event |

### Game Configuration (game.toml)

| Check | Severity | Notes |
|-------|----------|-------|
| Required fields present | Error | Game excluded from cache |
| Valid data types for all fields | Error | Game excluded from cache |
| Game id is unique across library | Fatal | Duplicate IDs cause cache conflicts |
| Platform identifiers are valid | Error | Game excluded from cache |
| At least one platform has installed VICE binary | Warning | Game marked as unlaunchable in state.toml |
| Port assignments are valid | Error | Game excluded from cache |
| Control IDs and display order are valid | Error | Game excluded from cache |
| Cheat addresses are hexadecimal | Error | Game excluded from cache |
| Cheat values are 0-255 | Error | Game excluded from cache |

See [[Game Configuration File]] for field specifications.

### Launch Configuration (launch.toml)

| Check | Severity | Notes |
|-------|----------|-------|
| Profile references are valid | Error | Game excluded from cache |
| Autosave frequency and retention formats are valid | Error | Game excluded from cache |
| Control mappings reference game.toml controls | Error | Game excluded from cache |
| ROM filenames exist in roms/ directory | Error | Game excluded from cache |
| VICE arguments syntax is valid | Error | Game excluded from cache |

See [[Launch Configuration File]] for field specifications. See also [[Profiles]], [[Duration Formats]], and [[VICE Argument Merging]].

### Library Configuration (library.toml)

| Check | Severity | Notes |
|-------|----------|-------|
| Boolean and string values are valid | Error | Game excluded from cache |
| sort_title format is valid if specified | Error | Game excluded from cache |

See [[Library Configuration File]] for field specifications.

### Media Files

| Check | Severity | Notes |
|-------|----------|-------|
| File exists and is readable | Warning | Image excluded from cache |
| Valid format | Warning | Image excluded from cache |
| Dimensions match requirements | Warning | Image excluded from cache |
| File is not corrupted or truncated | Warning | Image excluded from cache |

See [[Media]] for file specifications.

### ROM Files

| Check | Severity | Notes |
|-------|----------|-------|
| ROM files referenced in launch.toml exist | Warning | Game marked as unlaunchable in state.toml |
| Files are readable | Warning | Game marked as unlaunchable in state.toml |
| Supported format | Warning | Game marked as unlaunchable in state.toml |
| Files are not corrupted | Warning | Game marked as unlaunchable in state.toml |

See [[ROMs]] for file specifications.

### Snapshot Files

| Check | Severity | Notes |
|-------|----------|-------|
| Valid VICE snapshot format | Warning | Snapshot marked as unlaunchable in state.toml |
| Not corrupted or truncated | Warning | Snapshot marked as unlaunchable in state.toml |
| Readable by VICE version | Warning | Snapshot marked as unlaunchable in state.toml |

Snapshot files are optional and do not cause validation failure if missing.

See [[Snapshots]] for file specifications.

## 6. Example Output

```
Fatal: load64.toml
  - Invalid log level: verbose

Error: games/example--12345/game.toml
  - Missing required field: id
  - Game excluded from cache

Error: games/example--56789/game.toml
  - Invalid platform identifier: C65

Warning: games/example--99999/game.toml
  - No installed VICE binary for platforms: [VIC20, PLUS4]
  - Game marked as unlaunchable in state.toml

Warning: games/example--99999/media/title-screen.png
  - Incorrect dimensions: 1920×1080 (expected 1280×800)
  - Image excluded from cache

Warning: games/example--99999/roms/disk-b.d64
  - File not found (referenced in launch.toml)
  - Game marked as unlaunchable in state.toml
```
