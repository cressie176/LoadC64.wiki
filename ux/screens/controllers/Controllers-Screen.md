## Primary Purpose

View and manage controller configurations for connected and previously configured devices.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Controllers                                                                 │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Connect any controllers you want to configure.                              │
│                                                                              │
│  LIST                                                                        │
│  ┌───────────────────────────────────────────────────────────────────────┐   │
│  │ > Logitech Dual Action                Logitech                        │   │
│  │   Xbox Wireless Controller            Xbox                            │   │
│  │   DualShock 4                         (no family)                     │   │
│  │   USB Gamepad                         (not configured)                │   │
│  └───────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no controllers are connected and none have been previously configured:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Controllers                                                                 │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Connect any controllers you want to configure.                              │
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
**Order:** Alphabetically by device name<br/>
**Purpose:** Browse connected and previously configured controllers; select one to configure or edit<br/>

The list combines two sources:

- **Connected controllers** — all devices currently detected via HID, whether already configured or not.
- **Disconnected configured controllers** — devices with an existing configuration that are not currently connected.

Each row shows:
- Device display name (from HID data for connected devices, or from the stored configuration `name` field for disconnected ones)
- Controller family name if assigned, `(no family)` if configured but no family assigned, or `(not configured)` if no configuration exists yet

The list updates automatically as controllers are connected or disconnected.

Row behaviour by state:

| State                          | Selectable | Behaviour on selection                                                        |
|--------------------------------|------------|-------------------------------------------------------------------------------|
| Connected, not configured      | Yes        | Auto-creates a configuration from HID data and navigates to Controller Detail |
| Connected, configured          | Yes        | Navigates to Controller Detail                                                |
| Disconnected, configured       | Yes        | Navigates to Controller Detail                                                |

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display contextual messages<br/>

After deleting a controller configuration:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Device Name> deleted                                                       │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Behaviour

- The list updates automatically as controllers are connected or disconnected; no manual refresh is required.
- Selecting a connected, not-yet-configured controller auto-creates a configuration from HID data (device name, GUID, and any other available attributes) and navigates to Controller Detail.
- Selecting a connected or disconnected configured controller navigates to Controller Detail.
