The audit process validates the Load!64 game library and ensures all configuration files, media, ROMs, and snapshots meet requirements before building the cache.

## Cache

Load!64 uses a two-file caching system to enable fast application startup:

```
cache/
├── library.data
└── library-index.toml
```

### library.data

**Purpose**: Stores the serialized game library model in a binary format optimized for fast deserialization.<br/>
**Location**: `<data-dir>/cache/library.data`<br/>
**Required**: Yes (auto-created by audit)<br/>

This file contains the complete in-memory representation of the game library after parsing and validating all configuration files. On startup, Load!64 deserializes this file directly into memory, avoiding the need to re-parse hundreds or thousands of TOML files. This provides near-instantaneous library loading even for large collections.

The file is regenerated whenever the audit process runs.

### library-index.toml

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

**Example**:

```toml
version = 1
hash_algorithm = "blake3"
digest = "6d3a2f0f0d7f2e0f9c1a9f6f6f2b5c3b0d9e4a0a2f4b1c8e3a9d2b1c0e7f1234"
```

## When Audit Runs

The audit process executes during cache rebuild when:
- Cache files are missing
- Cache index file is invalid or corrupted
- Cache index digest does not match the recomputed hash (files have changed)
- User manually triggers a library refresh

## Cache Index Generation

The cache index provides a deterministic fingerprint to detect when library files have changed.

**Process**:

1. Enumerate the following files:
    - `load64.toml`
    - `controllers/*.toml`
    - `controller-families/*.toml`
    - `games/*/game.toml`
    - `games/*/launch.toml`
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

## Validation Checks

### Configuration Files

**Controller Configuration**:

When the audit process builds the controller configuration cache, it validates the merged configuration (after merging controller-specific overrides with controller family defaults):

**Validation Errors (Fail)**:
- All controls must have all required fields after merging (control_name, canonical_name, event, display_order)
- All display_order values must be unique within the merged control set
- All control_name values must be unique within the merged control set

**Validation Warnings (Continue)**:
- Duplicate event identifiers across different controls (may indicate configuration error, though multiple buttons can legitimately fire the same event)

This approach allows controller configurations to use partial override syntax while ensuring the final merged configuration is complete and valid before runtime.

**Game Configuration (game.toml)**:
- Required fields present: `id`, `title`
- Valid data types for all fields
- Unique game `id` across library
- Valid platform identifiers (C64, C128, VIC20, PLUS4, PET)
- At least one platform has installed VICE binary in load64.toml
- Valid port assignments (1 or 2)
- Valid control IDs and display order
- Valid cheat addresses (hexadecimal) and values (0-255)

**Launch Configuration (launch.toml)**:
- Valid profile references
- Valid autosave frequency and retention formats
- Valid control mappings referencing game.toml controls
- Valid ROM filenames exist in roms/ directory
- Valid VICE arguments syntax

**Library Configuration (library.toml)**:
- Valid boolean and string values
- Valid sort_title format if specified

### Media Files

**Required dimensions**:

| File                | Required Dimensions |
|---------------------|---------------------|
| cover-thumbnail.png | 270 × 360           |
| gameplay-screen.png | 1280 × 800          |
| loading-screen.png  | 1280 × 800          |
| title-screen.png    | 1280 × 800          |

**Validation**:
- File exists and is readable
- Valid PNG or JPEG format
- Dimensions exactly match requirements
- Not corrupted or truncated

**Failures**:
- Incorrect dimensions trigger warnings
- Cache will not load until issues resolved
- User must recapture screenshots with correct framing

### ROM Files

**Validation**:
- All ROM files referenced in launch.toml exist
- Files are readable
- Supported formats: .d64, .d71, .d81, .t64, .prg, .crt, etc.
- Files not corrupted

### Snapshot Files

**Validation**:
- Valid VICE snapshot (.vsf) format
- Not corrupted or truncated
- Readable by VICE version

**Optional files** (no validation failure if missing):
- quickstart.vsf
- snapshot.vsf
- autosave-*.vsf

## Audit Output

### Success

If all validations pass:
1. Cache is rebuilt with validated data
2. Library loads normally
3. Games appear in UI
4. Games without installed platforms are marked as unlaunchable

### Failure

If validations fail:
1. Audit report generated with detailed errors
2. Cache not created/updated
3. Load!64 displays error summary
4. User must fix issues and retry

**Example failure messages**:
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

Error: games/example--12345/roms/disk-b.d64
  - File not found (referenced in launch.toml)
```

## Resolution Steps

For users encountering audit failures:

1. **Configuration errors**: Fix TOML syntax and required fields
2. **Platform compatibility**: Install missing VICE binaries or update platforms list in game.toml
3. **Media dimension errors**: Recapture screenshots with correct dimensions using VICE TCP Monitor
4. **Missing ROM files**: Add missing files or update launch.toml references
5. **Corrupted files**: Replace corrupted media/ROM/snapshot files

After fixing issues, restart Load!64 or manually trigger cache rebuild to re-run audit.

## Performance

The audit process:
- Scans all game directories recursively
- Parses all TOML configuration files
- Reads image file headers for dimension validation
- Checks file existence and permissions

For large libraries (1000+ games), initial audit may take several seconds. Subsequent startups use cached data unless files change.
