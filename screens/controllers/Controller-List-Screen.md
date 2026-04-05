## Primary Purpose

View and manage controller configurations for connected and previously configured devices.

## Secondary Purpose

- Clear a controller configuration back to unconfigured state
- Delete a controller configuration

The Controllers screen is reached from the Admin Hub. Each row represents a controller model identified by its hardware GUID, not an individual physical device. If two controllers of the same model are connected, they share one configuration row. The Count column reflects how many physical devices of that model Load!64 is aware of.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Controllers                                                         [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │   Device              Count    Family            Connected  Configured │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │ > USB Gamepad             1    —                 Yes        No         │  │
│  │   DualShock 4             1    Sony DualShock    No         Yes        │  │
│  │   Logitech Dual Act…      2    Logitech          Yes        Yes        │  │
│  │   Xbox Wireless Ctrl      1    Microsoft Xbox    Yes        Yes        │  │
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
│  Controllers                                                         [Back]  │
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
- Device name
- Count: total count of physical devices of this model Load!64 is aware of
- Family: the assigned controller family name, or `—` if none
- Connected: `Yes` if one or more devices of this model are currently detected via HID, `No` otherwise
- Configured: `Yes` if a configuration exists for this device, `No` otherwise

Row behaviour by state:

| Connected | Configured | Can Configure | Can Delete | Can Clear | Behaviour on selection                                                        |
|-----------|------------|---------------|------------|-----------|-------------------------------------------------------------------------------|
| Yes       | Yes        | Yes           | No         | Yes       | Navigates to Controller Detail                                                |
| Yes       | No         | Yes           | No         | No        | Auto-creates a configuration from HID data and navigates to Controller Detail |
| No        | Yes        | No            | Yes        | Yes       | —                                                                             |
| No        | No         | No            | Yes        | No        | —                                                                             |

### Context Menu

| Action | Availability                              | Behaviour                                         |
|--------|-------------------------------------------|---------------------------------------------------|
| Clear  | Configured controllers only               | Opens the Clear confirmation overlay              |
| Delete | Disconnected configured controllers only  | Opens the Delete confirmation overlay             |

Clear resets the controller back to unconfigured state, discarding all control mappings and environment variables, but keeps the row visible if the device is still connected. Use Clear when you want to reconfigure a connected controller from scratch. Use Delete to remove a disconnected controller's record entirely.

Clear confirmation overlay (single device):

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Clear <Device Name>?         │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

Clear confirmation overlay (multiple devices):

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌───────────────────────────────┐                         │
│                    │ Clear <Device Name>?          │                         │
│                    │                               │                         │
│                    │ <n> devices will be affected. │                         │
│                    │                               │                         │
│                    │   > Yes                       │                         │
│                    │     No                        │                         │
│                    └───────────────────────────────┘                         │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                                         |
|--------|-----------------------------------------------------------------------------------|
| Yes    | Reset the controller to unconfigured state and return focus to the list           |
| No     | Close the overlay and return focus to the list                                    |

Clearing a controller permanently deletes all of its control mappings and environment variables.

Delete confirmation overlay:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                  ┌────────────────────────────────────┐                      │
│                  │ Delete <Device Name>?              │                      │
│                  │                                    │                      │
│                  │ 1 of <n> devices will be affected. │                      │
│                  │                                    │                      │
│                  │   > Yes                            │                      │
│                  │     No                             │                      │
│                  └────────────────────────────────────┘                      │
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
**Purpose:** Display confirmation messages after clearing or deleting a controller configuration<br/>

After clearing a controller configuration (single device):

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Device Name> cleared                                                       │
└──────────────────────────────────────────────────────────────────────────────┘
```

After clearing a controller configuration (multiple devices):

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Device Name> cleared (<n> devices affected)                                │
└──────────────────────────────────────────────────────────────────────────────┘
```

After deleting a controller configuration:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Device Name> deleted                                                       │
└──────────────────────────────────────────────────────────────────────────────┘
```
