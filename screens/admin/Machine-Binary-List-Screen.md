## Primary Purpose

View and configure the VICE binary path for each supported machine platform.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Machine Binaries                                        [Discover]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Commodore 64      /Applications/VICE/bin/x64sc   ✓                   │  │
│  │   C64 DTV           —                              —                   │  │
│  │   Commodore 128     —                              —                   │  │
│  │   VIC-20            /Applications/VICE/bin/vic-20  ✗                   │  │
│  │   Commodore Plus/4  —                              —                   │  │
│  │   Commodore PET     —                              —                   │  │
│  │   CBM-II            —                              —                   │  │
│  │   CBM 5x0           —                              —                   │  │
│  │   SuperCPU 64       —                              —                   │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Discover] and [Back] CTAs<br/>
**Interactive:** [Discover] and [Back] CTAs<br/>
**Purpose:** Display the screen title and provide access to auto-discovery<br/>

### [Back] CTA

Returns to the previous screen.

### [Discover] CTA

Opens the Auto-Discover overlay. The user provides a path to a VICE application bundle or `bin/` directory. Load!64 scans for known binary names and updates any matching `Machine.binary` values. See [Machines](Machines) for the discovery process.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Machine Binaries                                        [Discover]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                  ┌─────────────────────────────────────────────────┐   │  │
│  │  VICE Path       │ /Applications/VICE  [Browse]                    │   │  │
│  │                  └─────────────────────────────────────────────────┘   │  │
│  │                                                                        │  │
│  │  [Discover]   [Cancel]                                                 │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

The VICE Path field accepts a typed path or a path chosen via the OS file picker (opened by [Browse]). [Discover] runs auto-discovery and returns to the list. [Cancel] returns without changes.

After auto-discovery:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Discovered <n> binaries.                                                    │
└──────────────────────────────────────────────────────────────────────────────┘
```

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed — Commodore 64, C64 DTV, Commodore 128, VIC-20, Commodore Plus/4, Commodore PET, CBM-II, CBM 5x0, SuperCPU 64<br/>
**Purpose:** View and edit the binary path for each supported machine platform<br/>

Each row shows:
- Machine name
- Configured binary path, or `—` if not configured
- Status indicator: `✓` if the binary exists and is executable, `✗` if configured but invalid, `—` if not configured

All rows are always selectable. Selecting a row navigates to the [Machine Binary Edit screen](Machine-Binary-Edit-Screen) for that machine.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display a status message when the focused row requires attention<br/>

When a configured path is invalid:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Reason>. Games on this platform will be unlaunchable.                      │
└──────────────────────────────────────────────────────────────────────────────┘
```

Where `<Reason>` is one of:
- `Binary not found`
- `Binary is not executable`

No message is shown when the focused row is not configured or is valid.
