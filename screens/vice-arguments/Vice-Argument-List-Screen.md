## Primary Purpose

View and manage VICE command-line arguments for a profile or launch configuration.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> VICE Arguments                                     [Add]  [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > -autostart-warp                       —                              │  │
│  │   +confirmonexit                        —                              │  │
│  │   -sidmodel                             8580   Profile: Default        │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

If no arguments have been set:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Owner> VICE Arguments                                               [Add]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Select Add to add a VICE argument.                                          │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no arguments exist, [Delete] is not shown.

### TOP BAR

**Focusable:** [Add] and [Delete] CTAs only<br/>
**Interactive:** [Add] and [Delete] CTAs only<br/>
**Purpose:** Display the owner name and provide actions to add and delete VICE arguments<br/>

`<Owner>` is the name of the profile or launch configuration that owns these arguments.

[Delete] is not shown when the list is empty. [Delete] is disabled when the focused row is inherited from a parent owner.

### [Add] CTA

Navigates to the [Vice Argument Edit screen](Vice-Argument-Edit-Screen) with empty fields.

### [Delete] CTA

Disabled when the focused row is inherited from a parent owner. When active, opens a confirmation overlay before deleting the focused argument.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Delete <Argument Name>?      │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                              |
|--------|------------------------------------------------------------------------|
| Yes    | Delete the argument and return focus to the list                       |
| No     | Close the overlay and return focus to the list                         |

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by argument name ignoring the leading `-` or `+` prefix, then `-` before `+` for arguments with the same name<br/>
**Purpose:** View and select VICE arguments for editing<br/>

Multiple arguments with the same name are permitted and each appears as a separate row.

Each row shows:
- Argument name (e.g. `-autostart-warp`, `+confirmonexit`)
- Argument value (e.g. `8580`) — shown as `—` if no value
- Source: `—` if defined on the current owner, or `Profile: <Name>` if inherited from a profile

Selecting a row owned by the current owner navigates to the [Vice Argument Edit screen](Vice-Argument-Edit-Screen) pre-populated with its name and value.

Selecting an inherited row navigates to the [Vice Argument Edit screen](Vice-Argument-Edit-Screen) pre-populated with the parent's values. Saving adds a new argument to this owner. Unlike environment variables, this does not override the inherited argument — both will be passed to VICE, with higher-priority sources taking precedence where VICE treats them as conflicting.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display contextual hints and confirmation messages<br/>

When an inherited row is focused:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Inherited from <Type>: <Name>. Select to add a copy to this owner.          │
└──────────────────────────────────────────────────────────────────────────────┘
```

After saving an argument:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Argument Name> saved                                                       │
└──────────────────────────────────────────────────────────────────────────────┘
```

After deleting an argument:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Argument Name> deleted                                                     │
└──────────────────────────────────────────────────────────────────────────────┘
```
