## Primary Purpose

Manage controller family templates used as a seed configuration for physical devices.

## Secondary Purpose

- Navigate to a family to manage its control mappings
- Rename or delete a family

The Controller Families screen is reached from the Admin Hub.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Controller Families                              [Add]  [Rename]  [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Logitech                                                             │  │
│  │   Microsoft Xbox                                                       │  │
│  │   Sony DualShock                                                       │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

If no families exist:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Controller Families                                                  [Add]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Select Add to create a controller family.                                   │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no families exist, [Rename] and [Delete] are not shown.

### TOP BAR

**Focusable:** [Add], [Rename], and [Delete] CTAs only<br/>
**Interactive:** [Add], [Rename], and [Delete] CTAs only<br/>
**Purpose:** Identify the current screen and provide access to create, rename, and delete families<br/>

[Rename] and [Delete] are not shown when no families exist.

### [Add] CTA

Navigates to the [Controller Family Edit screen](Controller-Family-Edit-Screen) with an empty input.

### [Rename] CTA

Navigates to the [Controller Family Edit screen](Controller-Family-Edit-Screen) pre-populated with the current family name.

### [Delete] CTA

Opens the Delete confirmation for the currently focused family.

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by family name<br/>
**Purpose:** Browse and select controller families for editing<br/>

Selecting a family navigates to the [Controls screen](../shared/Control-List-Screen.md) for that family.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after creating, renaming, or deleting a controller family<br/>

After creating a family:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Family Name> created                                                       │
└──────────────────────────────────────────────────────────────────────────────┘
```

After renaming a family:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Old Family Name> renamed to <New Family Name>                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

After deleting a family:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Family Name> deleted                                                       │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Delete Confirmation

Opens when [Delete] is activated for the focused family.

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

If the family is referenced by one or more controllers, a warning is shown:

```
<Family Name> is used by <n> controller(s). Deleting it will remove their family reference.
```

| Option | Behaviour                                                                    |
|--------|------------------------------------------------------------------------------|
| Yes    | Delete the family and return focus to the nearest remaining family           |
| No     | Close the overlay and return focus to the list                               |
