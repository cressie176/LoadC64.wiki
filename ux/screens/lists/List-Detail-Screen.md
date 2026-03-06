## Primary Purpose

View and manage the games and settings for a user-defined list.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <List Name>                                             [Rename]  [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  GAMES LIST                                                                  │
│  ┌───────────────────────────────────────────────────────────────────────┐   │
│  │ > Atic Atac                                                           │   │
│  │   Boulder Dash II                                                     │   │
│  │   Wizball                                                             │   │
│  └───────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  3 games                                                                     │
└──────────────────────────────────────────────────────────────────────────────┘
```

If the list is empty:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <List Name>                                             [Rename]  [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  This list is empty. Use Manage on the Game Carousel to add games.           │
│                                                                              │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  0 games                                                                     │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Rename] and [Delete] CTAs only<br/>
**Interactive:** [Rename] and [Delete] CTAs only<br/>
**Purpose:** Display the list name and provide rename and delete actions<br/>

### GAMES LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** No<br/>
**Order:** Insertion order (as stored in the list file)<br/>
**Purpose:** Display the games in this list for review<br/>

The list is read-only here; reordering and membership changes are performed via the Manage overlay on the Game Carousel screen.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Always display the game count for the current list<br/>

Always shows the game count:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <n> games                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### [Rename] CTA

Opens a text input overlay for editing the list name.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <List Name>                                             [Rename]  [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐   │
│  │ Favourites_                                                           │   │
│  └───────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

#### Behaviour

- Opens pre-populated with the current list name.
- Enter saves the new name, renames the list file, and returns to the List Detail screen.
- Escape cancels without saving and returns to the List Detail screen.
- The name must not be empty, must not be "All Games", and must not duplicate an existing list name.
- If validation fails, the error is shown in the bottom bar and the input remains open.

### [Delete] CTA

Opens a confirmation overlay before deleting.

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

| Option | Behaviour                                                              |
|--------|------------------------------------------------------------------------|
| Yes    | Delete the list and return to Lists screen                             |
| No     | Close the overlay and return to List Detail                            |
