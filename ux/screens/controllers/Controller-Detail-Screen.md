## Primary Purpose

Review and edit the configuration for a specific controller device.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Device Name> - <Family Name> - <Device GUID>                     [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌───────────────────────────────────────────────────────────────────────┐   │
│  │ > Family                                                              │   │
│  │   Controls                                                            │   │
│  │   Environment Variables                                               │   │
│  └───────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Delete] CTA only<br/>
**Interactive:** [Delete] CTA only<br/>
**Purpose:** Identify the device by name, assigned family, and ID; provide a delete action<br/>

The top bar title follows the format `<Device Name> - <Family Name> - <ID>`.

- If no family is assigned, `(No Family)` is shown in place of `<Family Name>`.
- The ID is the device GUID. If the full GUID is too long to fit, it is truncated with a trailing `…`. The truncation length should be decided closer to implementation time based on available space.

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes, when the device is connected; No when disconnected<br/>
**Order:** Fixed (Family, Controls, Environment Variables)<br/>
**Purpose:** Navigate to editable sections of the controller configuration<br/>

| Item                  | Behaviour                                          |
|-----------------------|----------------------------------------------------|
| Family                | Opens the Family Picker overlay                    |
| Controls              | Navigates to the Controls Overrides screen         |
| Environment Variables | Navigates to the Environment Variables screen      |

When the device is disconnected, all list items are disabled. The bottom bar displays a message and only [Delete] remains available.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display contextual messages<br/>

When the device is disconnected:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Connect <Device Name> to reconfigure.                                       │
└──────────────────────────────────────────────────────────────────────────────┘
```

After assigning a family:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Family set to <Family Name>                                                 │
└──────────────────────────────────────────────────────────────────────────────┘
```

After removing a family assignment:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Family removed                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

### [Delete] CTA

Opens a confirmation overlay before deleting.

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

| Option | Behaviour                                                          |
|--------|--------------------------------------------------------------------|
| Yes    | Delete the controller configuration and return to Controllers list |
| No     | Close the overlay and return to Controller Detail                  |

### Family Picker Overlay

Reached by selecting Family from the list.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Select Family                                                               │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌───────────────────────────────┐                                           │
│  │ > Logitech                    │                                           │
│  │   Microsoft Xbox              │                                           │
│  │   Sony DualShock              │                                           │
│  │   (none)                      │                                           │
│  └───────────────────────────────┘                                           │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (sole focus region while open)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by family name, `(none)` last<br/>
**Purpose:** Assign or remove the controller family for this device<br/>

The currently assigned family (or `(none)`) is pre-selected on entry. Selecting an item saves the assignment immediately and returns to Controller Detail.
