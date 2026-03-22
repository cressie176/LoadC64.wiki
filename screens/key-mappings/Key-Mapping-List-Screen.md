## Primary Purpose

View and manage keyboard remappings for a profile or launch configuration.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> Key Mappings                                       [Add]  [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Esc              RUN/STOP        —                                   │  │
│  │   Left Arrow       CRSR LEFT       —                                   │  │
│  │   Right Arrow      CRSR RIGHT      Profile: Default                    │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

If no key mappings have been set:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> Key Mappings                                                 [Add]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Select Add to add a key mapping.                                            │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no key mappings exist, [Delete] is not shown.

### TOP BAR

**Focusable:** [Add] and [Delete] CTAs only<br/>
**Interactive:** [Add] and [Delete] CTAs only<br/>
**Purpose:** Display the owner name and provide actions to add and delete key mappings<br/>

`<Owner>` is the name of the profile or launch configuration that owns these mappings.

[Delete] is not shown when the list is empty. [Delete] is disabled when the focused row is inherited from a parent owner.

### [Add] CTA

Navigates to the [Key Mapping Edit screen](Key-Mapping-Edit-Screen) with empty fields.

### [Delete] CTA

Disabled when the focused row is inherited from a parent owner. When active, opens a confirmation overlay before deleting the focused key mapping.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Delete <Host Key> mapping?   │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                              |
|--------|------------------------------------------------------------------------|
| Yes    | Delete the mapping and return focus to the list                        |
| No     | Close the overlay and return focus to the list                         |

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by host key label<br/>
**Purpose:** View and select key mappings for editing<br/>

Each row shows:
- Host Key — the physical key pressed (e.g. `Esc`, `Left Arrow`)
- Machine Key — the machine key it maps to (e.g. `RUN/STOP`, `CRSR LEFT`)
- Source: `—` if defined on the current owner, or `Profile: <Name>` if inherited

Selecting a row owned by the current owner navigates to the [Key Mapping Edit screen](Key-Mapping-Edit-Screen) pre-populated with its values.

Selecting an inherited row navigates to the [Key Mapping Edit screen](Key-Mapping-Edit-Screen) pre-populated with the parent's values. Saving creates a new mapping on this owner, overriding the inherited value.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display contextual hints and confirmation messages<br/>

When an inherited row is focused:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Inherited from <Type>: <Name>. Select to override this mapping.             │
└──────────────────────────────────────────────────────────────────────────────┘
```

After saving a mapping:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Host Key> mapping saved                                                    │
└──────────────────────────────────────────────────────────────────────────────┘
```

After deleting a mapping:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Host Key> mapping deleted                                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```
