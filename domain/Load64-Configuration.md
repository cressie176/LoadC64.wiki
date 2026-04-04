## 1. Overview

Defines user-configurable application settings for Load!64. Platform binaries are configured via [Machines](Machines).

If `games_directory` is not set, Load!64 will prompt the user to provide it on startup. Once set, an [audit](Audit) is run to discover games and populate the database.

## 2. Tables

### Load64Configuration

| Field             | Type    | PK  | FK  | Nullable | Unique | Description                                                                                                                                                                     |
|-------------------|---------|-----|-----|----------|--------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| games_directory   | text    |     |     | yes      |        | Absolute path to the directory containing game folders. Load!64 prompts for this if not set.                                                                                    |
| server            | text    |     |     | yes      |        | Host and port of the Load!64 Server (e.g. `api.load64.app:443`). Used for ROMSet lookup, metadata import, and confidence tracking. If not set, online features are unavailable. |
| show_splashscreen | boolean |     |     |          |        | Whether to show the splashscreen on startup. Defaults to `true`.                                                                                                                |

## 3. Example

| games_directory        | server             | show_splashscreen |
|------------------------|--------------------|-------------------|
| /Users/steve/Games/C64 | api.load64.app:443 | true              |
