# VICE TCP Monitor

Reference guide for using VICE's binary monitor protocol in Load!64.

## Connection Setup

Launch VICE with both binary and text monitors:

```bash
x64sc -binarymonitor -binarymonitoraddress 127.0.0.1:6502 \
      -remotemonitor -remotemonitoraddress 127.0.0.1:6510
```

- **Binary monitor (port 6502)**: Structured protocol for most operations
- **Text monitor (port 6510)**: Text-based commands for disk attach/detach

Connection timing: Wait ~2 seconds after VICE starts before connecting.

## Binary Protocol Overview

### Command Structure

| Offset | Size | Field        | Description                                    |
|--------|------|--------------|------------------------------------------------|
| 0      | 1    | STX          | Start of command (0x02)                        |
| 1      | 1    | API Version  | Currently 0x02                                 |
| 2-5    | 4    | Length       | Command body length (little endian)            |
| 6-9    | 4    | Request ID   | For matching responses (little endian)         |
| 10     | 1    | Command Type | Numeric command identifier                     |
| 11+    | var  | Body         | Command-specific data                          |

**Note**: Length does NOT include the header (bytes 0-10), only the body.

### Response Structure

| Offset | Size | Field           | Description                                 |
|--------|------|-----------------|---------------------------------------------|
| 0      | 1    | STX             | Start of response (0x02)                    |
| 1      | 1    | API Version     | Currently 0x02                              |
| 2-5    | 4    | Length          | Response body length (little endian)        |
| 6      | 1    | Response Type   | Usually matches command ID                  |
| 7      | 1    | Error Code      | 0x00 = success                              |
| 8-11   | 4    | Request ID      | Matches request, or 0xffffffff for events   |
| 12+    | var  | Body            | Response-specific data                      |

### Error Codes

| Code   | Meaning                    |
|--------|----------------------------|
| 0x00   | Success                    |
| 0x01   | Object doesn't exist       |
| 0x02   | Invalid memspace           |
| 0x80   | Incorrect command length   |
| 0x81   | Invalid parameter value    |
| 0x82   | API version not understood |
| 0x83   | Command type not understood|
| 0x8f   | General failure            |

All multi-byte values use **little endian** byte order.

---

## Operations

### 1. Check VICE Launch and Version

#### Ping (0x81)

Verify VICE is responsive.

**Command**: `02 02 00 00 00 00 [request_id] 81`

**Response**: Empty body, error code 0x00 indicates success.

**Minimum VICE version**: 3.5

#### VICE Info (0x85)

Get version information.

**Command**: `02 02 00 00 00 00 [request_id] 85`

**Response body**:
```
ML | MV[0..ML-1] | SL | SV[0..SL-1]
```

| Field | Description                                        |
|-------|----------------------------------------------------|
| ML    | Main version length (typically 4)                  |
| MV    | Main version bytes (e.g., 0x03 0x05 0x00 0x00 = 3.5.0.0) |
| SL    | SVN revision length                                |
| SV    | SVN revision (little endian, 0 if not SVN build)   |

**Minimum VICE version**: 3.6

---

### 2. Quit VICE

**Command**: Quit (0xbb)

**Binary format**: `02 02 00 00 00 00 [request_id] bb`

**Response**: Empty body.

**Effect**: VICE terminates and TCP connection closes.

**Minimum VICE version**: 3.5

---

### 3. Detect VICE Process End

Monitor TCP connection status:
- Read returning 0 bytes = connection closed
- Write failures = connection lost
- Distinguish `WouldBlock` (no data) from actual errors

---

### 4. Pause Emulation

**Command**: Registers Get (0x31)

**Binary format**: `02 02 01 00 00 00 [request_id] 31 [memspace]`

- Memspace: 0x00 (main CPU)

**Response body**:
```
RC RC [ IS { RI | RV RV } ... ]
```

| Field | Description                              |
|-------|------------------------------------------|
| RC    | Register count (2 bytes)                 |
| IS    | Item size (1 byte, always 3)             |
| RI    | Register ID (1 byte)                     |
| RV    | Register value (2 bytes)                 |

**Effect**: Emulation stops, enters monitor mode.

**Important**: When paused, stop autosave timers to prevent unwanted snapshots.

**Minimum VICE version**: 3.5

---

### 5. Resume Emulation

**Command**: Exit (0xaa)

**Binary format**: `02 02 00 00 00 00 [request_id] aa`

**Response**: Empty body.

**Effect**: Exits monitor mode, continues emulation.

**Important**: Restart autosave timers when resuming.

**Minimum VICE version**: 3.5

---

### 6. Swap Joystick Ports

**Commands**: Resource Get (0x51) and Resource Set (0x52)

**Resources**:
- `JoyPort1Device` (integer)
- `JoyPort2Device` (integer)

**Device IDs**:
- 0 = None
- 1 = Joystick
- 2 = Paddles
- 3 = Mouse (1351)
- 11 = Joystick (hit keypad)

#### Get Resource (0x51)

**Command body**:
```
NL | RN[0..NL-1]
```

Example - Get JoyPort1Device:
```
02 02 0e 00 00 00 [request_id] 51 0d 4a 6f 79 50 6f 72 74 31 44 65 76 69 63 65
```

- NL: 0x0d (13 bytes)
- RN: "JoyPort1Device"

**Response body**:
```
RT | VL | RV[0..VL-1]
```

| Field | Description                              |
|-------|------------------------------------------|
| RT    | Resource type (0x00=String, 0x01=Integer)|
| VL    | Value length                             |
| RV    | Resource value                           |

#### Set Resource (0x52)

**Command body**:
```
RT | NL | RN[0..NL-1] | VL | RV[0..VL-1]
```

Example - Set JoyPort1Device to Joystick (1):
```
02 02 0f 00 00 00 [request_id] 52 01 0d 4a 6f 79 50 6f 72 74 31 44 65 76 69 63 65 01 01
```

- RT: 0x01 (Integer)
- NL: 0x0d (13 bytes)
- RN: "JoyPort1Device"
- VL: 0x01 (1 byte)
- RV: 0x01 (value 1 = Joystick)

**Response**: Empty body.

**Swap procedure**:
1. Get current JoyPort1Device value
2. Get current JoyPort2Device value
3. Set JoyPort1Device to port 2's value
4. Set JoyPort2Device to port 1's value

**Minimum VICE version**: 3.5

---

### 7. Save Snapshot

**Command**: Dump (0x41)

**Command body**:
```
SR | SD | FL | FN[0..FL-1]
```

| Field | Description                                          |
|-------|------------------------------------------------------|
| SR    | Save ROMs? (0x00=false, >=0x01=true)                 |
| SD    | Save disks? (0x00=false, >=0x01=true)                |
| FL    | Filename length (1 byte)                             |
| FN    | Filename (ASCII, not null-terminated)                |

Example - Save `/path/to/snapshot.vsf` with ROMs and disks:
```
02 02 [length] [request_id] 41 01 01 [FL] [filename bytes...]
```

**Response**: Empty body.

**Important**:
- Filename must be absolute path or relative to VICE working directory
- Parent directory must exist
- After saving, do NOT send Exit (0xaa) if you want to remain paused
- Recommended: SR=1, SD=1 for complete state

**Minimum VICE version**: 3.5

---

### 8. Load Snapshot

**Command**: Undump (0x42)

**Command body**:
```
FL | FN[0..FL-1]
```

| Field | Description                                   |
|-------|-----------------------------------------------|
| FL    | Filename length (1 byte)                      |
| FN    | Filename (ASCII, not null-terminated)         |

Example - Load `/path/to/quickstart.vsf`:
```
02 02 [length] [request_id] 42 [FL] [filename bytes...]
```

**Response body**:
```
PC PC
```

| Field | Description                      |
|-------|----------------------------------|
| PC    | Current program counter (2 bytes)|

**Effect**: Restores complete machine state, emulator paused in monitor mode. Use Exit (0xaa) to resume.

**Minimum VICE version**: 3.5

---

### 9. Swap Disks

**Method**: Use text monitor (port 6510) for attach/detach operations.

**Text monitor protocol**: Line-based text commands, newline-terminated.

#### Detach Disk

```
detach 8\n
```

#### Attach Disk

```
attach 8 "/full/absolute/path/to/disk.d64"\n
```

**Workflow**:
1. Connect to text monitor (port 6510)
2. Send `detach 8\n`
3. Send `attach 8 "/path/to/new-disk.d64"\n`
4. If paused, send Exit (0xaa) via binary monitor to resume

**Important**: Must use absolute paths. Text monitor responses can be ignored.

**Minimum VICE version**: 3.5

---

### 10. Apply Cheats (Memory Write)

**Command**: Memory Set (0x02)

**Command body**:
```
FX | SA SA | EA EA | MS | BI BI | MM[0..EA-SA]
```

| Field | Description                                         |
|-------|-----------------------------------------------------|
| FX    | Side effects? (0x00=false, >=0x01=true)             |
| SA    | Start address (2 bytes, little endian)              |
| EA    | End address inclusive (2 bytes, little endian)      |
| MS    | Memspace (0x00=main, 0x01-0x04=drives 8-11)         |
| BI    | Bank ID (2 bytes, use 0 for main memory)            |
| MM    | Memory bytes to write (EA-SA+1 bytes)               |

Example - Write 0x09 to address 0x07e2 (infinite lives):
```
02 02 07 00 00 00 [request_id] 02 00 e2 07 e2 07 00 00 00 09
```

- FX: 0x00 (no side effects - recommended for cheats)
- SA: 0x07e2
- EA: 0x07e2 (single byte)
- MS: 0x00 (main memory)
- BI: 0x0000
- MM: 0x09

**Response**: Empty body.

**Important**: Set FX=0x00 for cheats to avoid hardware side effects.

**Multiple writes**: For cheats requiring multiple addresses, send multiple Memory Set commands (one per address or range).

**Minimum VICE version**: 3.5

---

### 11. Capture Screenshot

**Command**: Resource Set (0x52) with `VICE_SCREENSHOT`

**Command body**:
```
RT | NL | RN[0..NL-1] | VL | RV[0..VL-1]
```

Example - Save screenshot to `/path/to/screenshot.png`:
```
02 02 [length] [request_id] 52 00 11 56 49 43 45 5f 53 43 52 45 45 4e 53 48 4f 54 [path_length] [path bytes...]
```

- RT: 0x00 (String)
- NL: 0x11 (17 bytes)
- RN: "VICE_SCREENSHOT" (ASCII)
- VL: [length of path]
- RV: "/path/to/screenshot.png" (ASCII)

**Response**: Empty body.

**Format**: Always saves as PNG regardless of extension.

**Naming convention**: Save alongside snapshots with matching base names:
- `autosave-10s-001.vsf` → `autosave-10s-001.png`
- `quickstart.vsf` → `quickstart.png`

**Workflow for autosaves**:
1. Pause emulation (Registers Get 0x31)
2. Stop autosave timers
3. Capture screenshot (Resource Set with VICE_SCREENSHOT)
4. Save snapshot (Dump 0x41)
5. Resume emulation (Exit 0xaa)
6. Restart autosave timers

**Minimum VICE version**: 3.5

---

## Event Responses

VICE sends unsolicited responses with Request ID `0xffffffff`:

| Response | Code | When                                    |
|----------|------|-----------------------------------------|
| Register Info | 0x31 | Emulator stops (entering monitor)  |
| Stopped  | 0x62 | Checkpoint hit, step complete           |
| Resumed  | 0x63 | After Exit command                      |
| JAM      | 0x61 | CPU executes illegal instruction        |

### JAM Response (0x61)

**Response body**: `PC PC` (program counter where jam occurred)

**Meaning**: CPU crash/illegal instruction. Emulator stopped, user intervention required (reset or restore snapshot).

---

## Additional Commands

### Reset (0xcc)

**Command body**: `RS` (1 byte)

**Reset types**:
- 0x00 = Reset system (soft)
- 0x01 = Power cycle (hard)
- 0x08-0x0b = Reset drives 8-11

**Minimum VICE version**: 3.5

---

## Memory Spaces

| ID   | Memspace       |
|------|----------------|
| 0x00 | Main memory    |
| 0x01 | Drive 8        |
| 0x02 | Drive 9        |
| 0x03 | Drive 10       |
| 0x04 | Drive 11       |

---

## Further Reading

- **VICE Manual - Binary Monitor**: https://vice-emu.sourceforge.io/vice_13.html
- **VICE Manual - Monitor Commands**: https://vice-emu.sourceforge.io/vice_12.html
- **VICE Manual - Resources**: https://vice-emu.sourceforge.io/vice_6.html
