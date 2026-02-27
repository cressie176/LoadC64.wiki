## 1. Overview
```
lists/
└── <list-title-slug>.toml
```

**Required**: No<br/>
**Auto-generated**: No<br/>

Lists define named collections of games for organising and filtering the library. Each list is stored as a TOML file named after the list's slug.

## 2. Reserved Names

The name `"All Games"` is reserved for the implicit list that includes every game in the library. A user-defined list cannot use this name.

## 3. Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| name | String | Yes | Human-readable display name for the list (e.g. `"Favourites"`). Must not be `"All Games"`. |
| games | Array of Strings | Yes | Ordered array of game references in `<game-slug>--<id>` format (e.g. `["atic-atac--54321", "wizball--98765"]`). |

## 4. Example

```toml
name = "Favourites"
games = [
    "atic-atac--54321",
    "wizball--98765",
    "boulder-dash-ii--11223",
]
```

The file for this list would be saved as `lists/favourites.toml`.

## 5. Game References

Each entry in the `games` array uses the `<game-slug>--<id>` format. See [Slugs](Slugs) for slug rules and [Games](Games) for how game slugs and IDs are assigned.
