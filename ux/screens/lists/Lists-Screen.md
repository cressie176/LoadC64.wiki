## Primary Purpose

Manage user-defined game lists.

## Secondary Purpose

- Create new lists
- Rename existing lists
- Delete lists that are no longer needed

The Lists screen is reached from the Admin Hub. Lists are named collections of games used to organise the library. The "All Games" list is implicit and cannot be created, renamed, or deleted here. Game membership within lists (add, remove, move, copy) is handled by the Manage overlay on the Game Carousel screen.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Lists                                                                [Add]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌───────────────────────────────────────────────────────────────────────┐   │
│  │ > Favourites                  3 games                                 │   │
│  │   Multiplayer                 12 games                                │   │
│  │   Platform Games              8 games                                 │   │
│  └───────────────────────────────────────────────────────────────────────┘   │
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
│  No lists configured.                                                        │
│  Select Add to create one.                                                   │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Add] CTA only<br/>
**Interactive:** [Add] CTA only<br/>
**Purpose:** Identify the current screen and provide access to create a new list<br/>

### [Add] CTA

Navigates to the Add List screen.

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by list name ("All Games" excluded)<br/>
**Purpose:** Browse and select user-defined lists for management<br/>

Each row shows:
- List name
- Game count (e.g. "3 games", "1 game", "0 games")

Selecting an entry navigates to the List Detail screen.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after deleting a list<br/>

After deleting a list:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <List Name> deleted                                                         │
└──────────────────────────────────────────────────────────────────────────────┘
```

