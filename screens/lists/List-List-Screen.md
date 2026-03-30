## Primary Purpose

Manage game lists.

## Secondary Purpose

- Navigate to a list to add or remove games
- Rename or delete a user-defined list

The Lists screen is reached from the Admin Hub. Lists are named collections of games used to organise the library. `"Untested Games"` is a reserved list that appears at the top and can be navigated into to add or remove games, but cannot be renamed or deleted. The `"All Games"` list is not shown here as games cannot be meaningfully added to or removed from it.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Lists                                            [Add]  [Rename]  [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Untested Games              5 games                                  │  │
│  │   Favourites                  3 games                                  │  │
│  │   Multiplayer                 12 games                                 │  │
│  │   Platform Games              8 games                                  │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

If no user-defined lists exist:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Lists                                                                [Add]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Untested Games              5 games                                  │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no user-defined lists exist, [Rename] and [Delete] are not shown. When "Untested Games" is focused, [Rename] and [Delete] are also not shown as it is a reserved list.

### TOP BAR

**Focusable:** [Add], [Rename], and [Delete] CTAs only<br/>
**Interactive:** [Add], [Rename], and [Delete] CTAs only<br/>
**Purpose:** Identify the current screen and provide access to create, rename, and delete lists<br/>

[Rename] and [Delete] are not shown when no user-defined lists exist.

### [Add] CTA

Navigates to the [List Edit screen](List-Edit-Screen) with an empty input.

### [Rename] CTA

Navigates to the [List Edit screen](List-Edit-Screen) pre-populated with the current list name. Not shown when `"Untested Games"` is focused.

### [Delete] CTA

Opens the Delete confirmation for the currently focused list. Not shown when `"Untested Games"` is focused.

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Untested Games first, then user-defined lists alphabetically by name<br/>
**Purpose:** Browse and select lists<br/>

Each row shows:
- List name
- Game count (e.g. "3 games", "1 game", "0 games")

Selecting an entry navigates to the [List Detail screen](List-Detail-Screen).

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after creating, renaming, or deleting a list<br/>

After creating a list:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <List Name> created                                                         │
└──────────────────────────────────────────────────────────────────────────────┘
```

After renaming a list:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Old List Name> renamed to <New List Name>                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

After deleting a list:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <List Name> deleted                                                         │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Delete Confirmation

Opens when [Delete] is activated for the focused list.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Delete <List Name>?          │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

If the list contains games, a warning is shown:

```
<List Name> contains <n> game(s). Deleting it will not remove the games from your library.
```

| Option | Behaviour                                                                    |
|--------|------------------------------------------------------------------------------|
| Yes    | Delete the list and return focus to the nearest remaining list               |
| No     | Close the overlay and return focus to the list                               |
