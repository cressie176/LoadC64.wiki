## 1. Load!64 Configuration File

**Purpose**: Defines the user configurable application and emulator settings required to run Load!64.<br/>
**Location**: `<data-dir>/load64.toml`<br/>
**Required**: Yes<br/>

#### Parameters

| Name               | Type   | Required | Notes                                                                 |
|--------------------|--------|----------|-----------------------------------------------------------------------|
| platform_binaries  | table  | no       | Maps platform identifiers to VICE binary absolute paths.             |
| log_level          | string | no       | One of: `trace`, `debug`, `info`, `warn`, `error`.                   |
| log_file           | string | no       | An absolute or relative file path for capturing log output.          |

#### Platform Binaries

The `platform_binaries` table maps platform identifiers to their corresponding VICE emulator binaries. At least one platform binary should be configured for Load!64 to launch games. Games requiring unconfigured platforms will be marked as unlaunchable.

**Parameters**:

| Name       | Type   | Required | Notes                                                                      |
|------------|--------|----------|----------------------------------------------------------------------------|
| c64        | string | no       | Absolute path to VICE x64sc binary for Commodore 64.                      |
| c64dtv     | string | no       | Absolute path to VICE x64dtv binary for C64 Direct-to-TV.                 |
| c128       | string | no       | Absolute path to VICE x128 binary for Commodore 128.                      |
| vic20      | string | no       | Absolute path to VICE xvic binary for VIC-20.                             |
| plus4      | string | no       | Absolute path to VICE xplus4 binary for Commodore Plus/4.                 |
| pet        | string | no       | Absolute path to VICE xpet binary for Commodore PET.                      |
| cbm2       | string | no       | Absolute path to VICE xcbm2 binary for Commodore CBM-II.                  |
| cbm5x0     | string | no       | Absolute path to VICE xcbm5x0 binary for Commodore CBM 5x0.               |
| scpu64     | string | no       | Absolute path to VICE xscpu64 binary for SuperCPU 64.                     |

#### Example

```toml
[platform_binaries]
c64 = "/Applications/VICE/bin/x64sc"
c64dtv = "/Applications/VICE/bin/x64dtv"
c128 = "/Applications/VICE/bin/x128"
vic20 = "/Applications/VICE/bin/xvic"
plus4 = "/Applications/VICE/bin/xplus4"
pet = "/Applications/VICE/bin/xpet"
cbm2 = "/Applications/VICE/bin/xcbm2"
cbm5x0 = "/Applications/VICE/bin/xcbm5x0"
scpu64 = "/Applications/VICE/bin/xscpu64"

# Logging
log_level = "debug"
log_file  = "load64.log"
```


  

