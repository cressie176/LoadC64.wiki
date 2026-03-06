## Primary Purpose

View and manage the control mappings for a controller family.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Family Name>                                           [Rename]  [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CONTROLS LIST                                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐     │
│  │ > button_south   A                 button_1                         │     │
│  │   button_east    B                 button_0                         │     │
│  │   button_west    X                 button_2                         │     │
│  │   button_north   Y                 button_3                         │     │
│  │   dpad_up        —                 —                                │     │
│  │   dpad_down      —                 —                                │     │
│  │   dpad_left      —                 —                                │     │
│  │   dpad_right     —                 —                                │     │
│  │   start          Start             button_7                         │     │
│  │   back           Back              button_8                         │     │
│  └─────────────────────────────────────────────────────────────────────┘     │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Rename] and [Delete] CTAs only<br/>
**Interactive:** [Rename] and [Delete] CTAs only<br/>
**Purpose:** Display the family name and provide rename and delete actions<br/>

### CONTROLS LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed natural order of canonical names<br/>
**Purpose:** View and edit control mappings for every canonical control<br/>

All canonical controls are always shown, whether mapped or unmapped. Each row shows:
- Canonical name (Load!64 canonical control, e.g. `button_south`)
- Control name (label printed on the physical button, e.g. "A") — shown as `—` if unmapped
- Event identifier (OS event, e.g. `button_0`) — shown as `—` if unmapped

Selecting any row opens the Control Editor screen for that canonical name.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after saving or deleting a control mapping<br/>

After saving a mapping:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Canonical Name> mapped to <Control Name>                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

After deleting a mapping:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Canonical Name> unmapped                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### [Rename] CTA

Opens the Rename overlay for the family name.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐   │
│  │ Logitech_                                                             │   │
│  └───────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

#### Behaviour

- Opens pre-populated with the current family name.
- Enter saves the new name, renames the family file, updates any controller references, and returns to the Controller Family Detail screen.
- The name must not be empty. If validation fails, the error is shown in the bottom bar.
- CLAUDE: Displaying errors in the bottom bar may be inconsistent for an overlay

### [Delete] CTA

Opens a confirmation overlay before deleting.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Delete <Family Name>?        │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

If the family is referenced by one or more controller configurations, a warning is shown:

```
<Family Name> is used by <n> controller(s). Deleting it will remove their family reference.
```

Confirming Yes deletes the family file and returns to the Controller Families list. The bottom bar displays a confirmation message.

| Option | Behaviour                                                              |
|--------|------------------------------------------------------------------------|
| Yes    | Delete the family and return to Controller Families list               |
| No     | Close the overlay and return to Controller Family Detail               |

CLAUDE: Should this have been buttons instead of a list?
