## 1. Purpose and Location

**Purpose**: Defines how the game is represented within the Load!64 library view<br/>
**Location**: `<data-dir>/games/<game-slug>--<id>/library.toml`<br/>
**Required**: No<br/>

## 2. Parameters

| Name       | Type    | Required | Notes                                                                                                      |
|------------|---------|----------|------------------------------------------------------------------------------------------------------------|
| hidden     | boolean | no       | If `true`, the game is excluded from normal library views. Defaults to `false` if omitted.               |
| sort_title | string  | no       | Overrides the value used for sorting in the library. If omitted, `title` from `game.toml` is used.       |

`sort_title` is typically used where leading articles would otherwise distort ordering, for example `"Eidolon, The"`.

## 3. Example

```toml
hidden = true
sort_title = "Eidolon, The"
```
