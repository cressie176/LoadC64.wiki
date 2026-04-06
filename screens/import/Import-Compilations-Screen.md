## Primary Purpose

Select which compilations the imported game should belong to.

## Main Screen Design

With compilations available and some selected:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > <Title> > Compilations                       [Next]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Add new compilation…                                                 │  │
│  │   [x] Favourites                                                       │  │
│  │   [ ] Multiplayer                                                      │  │
│  │   [x] Platform Games                                                   │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  2 selected                                                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

With no compilations defined:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > <Title> > Compilations                       [Next]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Add new compilation…                                                 │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Next] and [Back] CTAs only<br/>
**Interactive:** [Next] and [Back] CTAs only<br/>
**Purpose:** Show the game being imported and provide progression actions<br/>

The title displays `Import Games > <Title> > Compilations`. See [Import Candidate screen](Import-Candidate-Screen) for the `<Title>` derivation rule.

### [Next] CTA

Navigates to the [Import Summary screen](Import-Summary-Screen) with the current selections applied. If no compilations are selected, the game is not added to any compilation.

### [Back] CTA

Returns to the previous screen.

### LIST

**Type:** Multi-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** `Add new compilation…` first, then user-defined compilations alphabetically<br/>
**Purpose:** Select which compilations to add the game to, or create a new one<br/>

The first row is always `Add new compilation…` (no checkbox). Selecting it navigates to the [Compilation Edit screen](Compilation-Edit-Screen) in import mode with an empty input. On save, the new compilation is created and the user is returned here with it pre-selected.

All other rows show:
- A checkbox indicating pending selection (`[x]` selected, `[ ]` unselected)
- Compilation name

Selecting a row toggles its pending selection. Selections take effect when [Confirm] is activated on the [Import Summary screen](Import-Summary-Screen).

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display the current selection count<br/>

Shows the number of compilations currently selected:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <n> compliations selected                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no compilations are selected, the bottom bar is empty.

### Behaviour

- Escape returns to the [Import Profiles screen](Import-Profiles-Screen) without discarding any selections.
