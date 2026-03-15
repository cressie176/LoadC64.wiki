## Primary Purpose

View and manage the control mappings for a controller family or controller device.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> Controls                                                  [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CONTROLS LIST                                                               │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > A       Button South   button_1   —                                  │  │
│  │   B       Button East    button_0   —                                  │  │
│  │   X       Button West    button_2   Logitech                           │  │
│  │   Y       Button North   button_3   Logitech                           │  │
│  │   —       D-Pad Up       —          Logitech                           │  │
│  │   —       D-Pad Down     —          Logitech                           │  │
│  │   —       D-Pad Left     —          Logitech                           │  │
│  │   —       D-Pad Right    —          Logitech                           │  │
│  │   Start   Start          button_7   Logitech                           │  │
│  │   Back    Back           button_8   Logitech                           │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

[Delete] is only shown in the controller context. In the family context there is no top bar CTA.

### TOP BAR

**Focusable:** [Delete] CTA only (controller context); No (family context)<br/>
**Interactive:** [Delete] CTA only (controller context); No (family context)<br/>
**Purpose:** Display the owner name and, in the controller context, provide a delete action<br/>

`<Owner>` is the family name in the family context, or the device name in the controller context.

### [Delete] CTA

Controller context only. Disabled when the focused row is inherited from a family. When active, opens a confirmation overlay before deleting the focused control mapping.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Delete <Control Name>?       │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                                    |
|--------|------------------------------------------------------------------------------|
| Yes    | Delete the control mapping and return to the list                            |
| No     | Close the overlay and return to the list                                     |

Deleting a controller-level mapping restores the inherited value from the assigned family if one exists, or removes the control entirely if no family equivalent exists.

### CONTROLS LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed natural order of canonical names<br/>
**Purpose:** View and edit control mappings<br/>

All canonical controls are always shown, whether mapped or unmapped. Each row shows:
- Control Name (label printed on the physical button, e.g. `A`) — shown as `—` if unmapped
- Canonical Name (Load!64 canonical control, e.g. `Button South`)
- Event (OS event identifier, e.g. `button_1`) — shown as `—` if unmapped
- Source (controller context only): `—` if defined on this controller, or `<Family Name>` if inherited from the assigned family

Selecting any row opens the [Control Edit screen](Control-Edit-Screen) pre-populated with its current values, or empty if unmapped. In the controller context, selecting an inherited row pre-populates the editor with the family's values; saving creates a new controller-level mapping for that control.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display contextual hints and confirmation messages<br/>

When an inherited row is focused (controller context only):

```
├───────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                    │
│  Inherited from Family: <Family Name>. Select to add to this controller.      │
└───────────────────────────────────────────────────────────────────────────────┘
```

After saving a mapping:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Control Name> saved                                                        │
└──────────────────────────────────────────────────────────────────────────────┘
```

After deleting a mapping:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Control Name> deleted                                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```
