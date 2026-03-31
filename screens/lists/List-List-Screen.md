## Primary Purpose

Manage game lists.

## Secondary Purpose

- Navigate to a list to add or remove games
- Rename or delete a user-defined list
- Select a list to browse on the Game Carousel

The Lists screen is reached from the Admin Hub (admin mode) or from the [Lists] CTA on the Game Carousel (browse mode). Lists are named collections of games used to organise the library. `"Untested Games"` is a reserved list that appears at the top and can be navigated into to add or remove games, but cannot be renamed or deleted.

## Main Screen Design

### Admin mode

Reached from the Admin Hub. `"All Games"` is not shown as games cannot be meaningfully added to or removed from it.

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

If no user-defined lists exist in admin mode:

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

### Browse mode

Reached from the [Lists] CTA on the Game Carousel. No management CTAs are shown. `"All Games"` is included as it is a valid list to browse.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Lists                                                                       │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > All Games                   142 games                                │  │
│  │   Untested Games              5 games                                  │  │
│  │   Favourites                  3 games                                  │  │
│  │   Multiplayer                 12 games                                 │  │
│  │   Platform Games              8 games                                  │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** [Add], [Rename], and [Delete] CTAs only (admin mode); No (browse mode)<br/>
**Interactive:** [Add], [Rename], and [Delete] CTAs only (admin mode); No (browse mode)<br/>
**Purpose:** Identify the current screen and, in admin mode, provide access to create, rename, and delete lists<br/>

[Rename] and [Delete] are not shown in admin mode when no user-defined lists exist, or when `"Untested Games"` is focused.

### [Add] CTA

Admin mode only. Navigates to the [List Edit screen](List-Edit-Screen) with an empty input.

### [Rename] CTA

Admin mode only. Navigates to the [List Edit screen](List-Edit-Screen) pre-populated with the current list name. Not shown when `"Untested Games"` is focused.

### [Delete] CTA

Admin mode only. Opens the Delete confirmation for the currently focused list. Not shown when `"Untested Games"` is focused.

## LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** All Games first (browse mode only), then Untested Games, then user-defined lists alphabetically by name<br/>
**Purpose:** Browse and select lists<br/>

Each row shows:
- List name
- Game count (e.g. "3 games", "1 game", "0 games")

| Mode       | Selecting an entry                                                                     |
|------------|----------------------------------------------------------------------------------------|
| Admin mode | Navigate to the [List Detail screen](List-Detail-Screen)                               |
| Browse mode | Return to the [Game Carousel screen](Game-Carousel-Screen) with the selected list active |

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after creating, renaming, or deleting a list (admin mode only)<br/>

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

## Delete Confirmation

Admin mode only. Opens when [Delete] is activated for the focused list.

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
