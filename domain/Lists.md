## 1. Overview

```
┌───────────────────────────────┐             ┌─────────────────────────────────────────────────────┐             ┌───────────────────────────────┐
│                               │╲           ╱│                                                     │╲           ╱│                               │
│             Game              │─○─────────○─│                    GameListEntry                    │─○─── ─────○─│           GameList            │
│                               │╱           ╲│                                                     │╱           ╲│                               │
└───────────────────────────────┘             ├─────────────────────────────────────────────────────┤             ├───────────────────────────────┤
                                              │ game_id: integer [pk, fk(Game), unique(1)]          │             │ id: integer [pk]              │
                                              │ game_list_id: integer [pk, fk(GameList), unique(1)] │             │ name: text [unique, required] │
                                              └─────────────────────────────────────────────────────┘             └───────────────────────────────┘
```

Lists are user-defined named collections of games, used to organise and filter the library. A game may belong to zero or more lists, and a list may contain zero or more games. Games within a list are sorted alphabetically by the game's `sort_title`.

In addition to user-defined lists, Load!64 provides a built-in `"All Games"` list which is computed dynamically and contains every game in the library. Load!64 also maintains an `"Untested Games"` list: every imported game is automatically added to it, and the user removes games from it manually once satisfied they work correctly. Both names are reserved and cannot be used for user-defined lists.

## 2. Tables

### GameList

| Field | Type    | PK  | FK  | Nullable | Unique | Description                                                                                         |
|-------|---------|-----|-----|----------|--------|-----------------------------------------------------------------------------------------------------|
| id    | integer | yes |     |          |        | Surrogate primary key.                                                                              |
| name  | text    |     |     |          | yes    | Human-readable display name (e.g. `"Favourites"`). Must not be `"All Games"` or `"Untested Games"`. |

### GameListEntry

| Field        | Type    | PK  | FK          | Nullable | Unique | Description            |
|--------------|---------|-----|-------------|----------|--------|------------------------|
| game_id      | integer | yes | Game.id     |          | 1      | Reference to the game. |
| game_list_id | integer | yes | GameList.id |          | 1      | Reference to the list. |

## 4. Example

**game_list**

| id | name        |
|----|-------------|
| 1  | Favourites  |
| 2  | Multiplayer |
| 3  | New         |

**game_game_list**

| game_id | game_list_id |
|---------|--------------|
| 1       | 1            |
| 2       | 1            |
| 3       | 1            |
| 4       | 2            |
| 2       | 2            |
