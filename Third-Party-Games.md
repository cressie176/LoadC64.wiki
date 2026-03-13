## 1. Overview

```
┌───────────────────────────────┐          ┌─────────────────────────────────────────────────────────────────┐
│                               │         ╱│                                                                 │
│          ThirdParty           │┼○──────○─│                         ThirdPartyGame                          │
│                               │         ╲├─────────────────────────────────────────────────────────────────┤
├───────────────────────────────┤          │ id: integer [pk]                                                │
│                               │          │ game_id: integer [fk, unique(1)]                                │
│ id: integer [pk]              │          │ third_party_id: integer [fk, unique(1)]                         │
│ name: text [unique, required] │          │ third_party_game_id: integer [unique(third_party_id), required] │
└───────────────────────────────┘          └─────────────────────────────────────────────────────────────────┘
                                                                           ╲│╱
                                                                            ○
                                                                            │
                                                                            │
                                                                            ┼
                                                            ┌───────────────────────────────┐
                                                            │                               │
                                                            │             Game              │
                                                            │                               │
                                                            └───────────────────────────────┘
```

Third-party game records link Load!64 games to entries in external metadata sources such as GameBase64. A `ThirdParty` represents a named external source, and a `ThirdPartyGame` records the identifier by which a game is known in that source.

A game may be linked to at most one record per third-party source. The `third_party_game_id` is the identifier used by the external source (e.g. a GameBase64 numeric ID) and must be unique within that source.

## 2. Tables

### ThirdParty

| Field | Type    | PK  | FK  | Nullable | Unique | Description                                              |
|-------|---------|-----|-----|----------|--------|----------------------------------------------------------|
| id    | integer | yes |     |          |        | Surrogate primary key.                                   |
| name  | text    |     |     |          | yes    | Name of the external source (e.g. `"GameBase64"`).       |

### ThirdPartyGame

| Field               | Type    | PK  | FK              | Nullable | Unique                 | Description                                         |
|---------------------|---------|-----|-----------------|----------|------------------------|-----------------------------------------------------|
| id                  | integer | yes |                 |          |                        | Surrogate primary key.                              |
| game_id             | integer |     | Game.id         |          | 1                      | The Load!64 game this record links to.              |
| third_party_id      | integer |     | ThirdParty.id   |          | 1                      | The external source.                                |
| third_party_game_id | text    |     |                 |          | unique(third_party_id) | The identifier for the game in the external source. |

## 3. Example

**third_party**

| id | name        |
|----|-------------|
| 1  | GameBase64  |

**third_party_game**

| id | game_id | third_party_id | third_party_game_id |
|----|---------|----------------|---------------------|
| 1  | 1       | 1              | 243                 |
| 2  | 2       | 1              | 8765                |
| 3  | 3       | 1              | 412                 |
