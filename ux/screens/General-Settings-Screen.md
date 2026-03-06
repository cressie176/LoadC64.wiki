## Primary Purpose

Configure application-level settings for Load!64.

## Secondary Purpose

- Set paths to VICE platform binaries
- Configure logging behaviour

The General Settings screen is reached from the Admin Hub. It provides access to the settings defined in `load64.toml`. Changes take effect immediately and are written to disk on confirmation.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  General Settings                                                            │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌───────────────────────────────┐                                           │
│  │ > Platform Binaries           │                                           │
│  │   Log Level                   │                                           │
│  │   Log File                    │                                           │
│  └───────────────────────────────┘                                           │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the current screen<br/>

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed<br/>
**Purpose:** Navigate to individual setting categories<br/>

| Item              | Behaviour                                         |
|-------------------|---------------------------------------------------|
| Platform Binaries | Navigate to Platform Binaries sub-screen          |
| Log Level         | Navigate to Log Level sub-screen                  |
| Log File          | Navigate to Log File sub-screen                   |

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Reserved for status or error messages<br/>

## Platform Binaries Sub-Screen

Reached by selecting Platform Binaries from the General Settings list.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Platform Binaries                                                           │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌───────────────────────────────────────────────────────────────────────┐   │
│  │ > C64         /Applications/VICE/bin/x64sc                           │   │
│  │   C64 DTV     Not configured                                          │   │
│  │   C128        Not configured                                          │   │
│  │   VIC-20      Not configured                                          │   │
│  │   Plus/4      Not configured                                          │   │
│  │   PET         Not configured                                          │   │
│  │   CBM-II      Not configured                                          │   │
│  │   CBM 5x0     Not configured                                          │   │
│  │   SuperCPU    Not configured                                          │   │
│  └───────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed (C64, C64 DTV, C128, VIC-20, Plus/4, PET, CBM-II, CBM 5x0, SuperCPU)<br/>
**Purpose:** View and edit the binary path for each supported platform<br/>

Each row shows:
- Platform display name (fixed width label)
- Configured binary path, or "Not configured" if absent

Selecting an entry opens the PATH EDITOR sub-view for that platform.

Platforms with no configured binary are displayed but not disabled. All platforms are always editable.

### BOTTOM BAR

When a configured path is focused:
```
<path>
```

When "Not configured" is focused:
```
No binary configured. Games on this platform will be unlaunchable.
```

When a path is invalid (file not found or not executable):
```
Binary not found. Games on this platform will be unlaunchable.
```

## PATH EDITOR Sub-View

A text input overlay for entering or editing a binary path.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Platform Binaries                                                           │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌───────────────────────────────────────────────────────────────────────┐   │
│  │   C64         /Applications/VICE/bin/x64sc                           │   │
│  │ > C64 DTV     ┌──────────────────────────────────────────────────┐   │   │
│  │               │ /Applications/VICE/bin/x64dtv_                   │   │   │
│  │               └──────────────────────────────────────────────────┘   │   │
│  │   C128        Not configured                                          │   │
│  └───────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Behaviour

- Opens pre-populated with the current value, or empty if not configured.
- Keyboard input edits the path.
- Enter saves the value and returns to the Platform Binaries list.
- Escape cancels without saving and returns to the Platform Binaries list.
- An empty value clears the configured path ("Not configured").
- The path is validated on save; invalid paths display a warning in the bottom bar but are still saved.

## Log Level Sub-Screen

Reached by selecting Log Level from the General Settings list.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Log Level                                                                   │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌───────────────────────────────┐                                           │
│  │   trace                       │                                           │
│  │   debug                       │                                           │
│  │ > info                        │                                           │
│  │   warn                        │                                           │
│  │   error                       │                                           │
│  └───────────────────────────────┘                                           │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed ascending severity (trace, debug, info, warn, error)<br/>

The current value is pre-selected on entry. The active value is visually indicated.

Selecting an item saves it immediately and returns to General Settings.

## Log File Sub-Screen

Reached by selecting Log File from the General Settings list.

A text input for entering or editing the log file path.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Log File                                                                    │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐   │
│  │ load64.log_                                                           │   │
│  └───────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Behaviour

- Opens pre-populated with the current value, or empty if not configured.
- Enter saves the value and returns to General Settings.
- Escape cancels without saving and returns to General Settings.
- An empty value clears the log file setting (logging to file disabled).

