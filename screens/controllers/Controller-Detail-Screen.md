## Primary Purpose

Review and edit the configuration for a specific controller device.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Controllers > <Device Name>                                         [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Family                                                               │  │
│  │   Controls                                                             │  │
│  │   Environment Variables                                                │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Back] CTA only<br/>
**Interactive:** [Back] CTA only<br/>
**Purpose:** Identify the current controller device<br/>

### [Back] CTA

Returns to the previous screen.

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes, when the device is connected; No when disconnected<br/>
**Order:** Fixed (Family, Controls, Environment Variables)<br/>
**Purpose:** Navigate to editable sections of the controller configuration<br/>

| Item                  | Behaviour                                                                                 |
|-----------------------|-------------------------------------------------------------------------------------------|
| Family                | Navigates to the [Controller Family Assignment screen](Controller-Family-Assignment-Screen) |
| Controls              | Navigates to the [Control List screen](Control-List-Screen)                               |
| Environment Variables | Navigates to the [Environment Variable List screen](Environment-Variable-List-Screen)     |

When the device is disconnected, all list items are disabled and only the bottom bar message is shown.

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
