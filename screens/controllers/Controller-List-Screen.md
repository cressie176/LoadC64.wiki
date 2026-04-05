## Primary Purpose

View and manage controller configurations for connected and previously configured devices.

## Secondary Purpose

- Delete a controller configuration

The Controllers screen is reached from the Admin Hub. Each row represents a controller model identified by its hardware GUID, not an individual physical device. If two controllers of the same model are connected, they share one configuration row and the count reflects how many are connected.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Controllers                                                         [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │   Device                                             Status            │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │ > USB Gamepad                                        Not configured    │  │
│  │   DualShock 4                                        Disconnected      │  │
│  │   Logitech Dual Action (<n>)                         Connected         │  │
│  │   Xbox Wireless Controller                           Connected         │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no controllers are connected and none have been previously configured:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Controllers                                                          [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Connect any controllers you want to configure.                              │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Back] CTA only<br/>
**Interactive:** [Back] CTA only<br/>
**Purpose:** Identify the current screen<br/>

### [Back] CTA

Returns to the previous screen.

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Unconfigured controllers first, then alphabetically by device name within each group<br/>
**Purpose:** Browse connected and previously configured controllers; select one to configure or edit<br/>

The list combines two sources:

- **Connected controllers** — all devices currently detected via HID, whether already configured or not.
- **Disconnected configured controllers** — devices with an existing configuration that are not currently connected.

The list updates automatically as controllers are connected or disconnected.

Each row shows:
- Device name, with a count in parentheses if more than one of that model is currently connected (e.g. `Logitech Dual Action (2)`)
- Status: `Not configured`, `Connected`, or `Disconnected`

Row behaviour by state:

| State                     | Selectable | Behaviour on selection                                                        |
|---------------------------|------------|-------------------------------------------------------------------------------|
| Connected, Not configured | Yes        | Auto-creates a configuration from HID data and navigates to Controller Detail |
| Connected, Configured     | Yes        | Navigates to Controller Detail                                                |
| Disconnected, Configured  | No         | —                                                                             |

### Context Menu

Only available on configured controllers (Connected or Disconnected).

| Action | Behaviour                                          |
|--------|----------------------------------------------------|
| Delete | Opens the Delete confirmation overlay              |

Delete confirmation overlay:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Delete <Device Name>?        │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                                    |
|--------|------------------------------------------------------------------------------|
| Yes    | Delete the controller configuration and return focus to the list             |
| No     | Close the overlay and return focus to the list                               |

Deleting a controller also permanently deletes all of its control mappings and environment variables.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after deleting a controller configuration<br/>

After deleting a controller configuration:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Device Name> deleted                                                       │
└──────────────────────────────────────────────────────────────────────────────┘
```
