## 1. Overview

Defines user-configurable application settings for Load!64. Platform binaries are configured via [Machines](Machines).

If `games_directory` is not set, Load!64 will prompt the user to provide it on startup. Once set, an [audit](Audit) is run to discover games and populate the database.

## 2. Tables

### Load64Configuration

| Field             | Type    | PK  | FK  | Nullable | Unique | Description                                                                                  |
|-------------------|---------|-----|-----|----------|--------|----------------------------------------------------------------------------------------------|
| games_directory   | text    |     |     | yes      |        | Absolute path to the directory containing game folders. Load!64 prompts for this if not set. |
| show_splashscreen | boolean |     |     |          |        | Whether to show the splashscreen on startup. Defaults to `true`.                             |
| server_url        | text    |     |     | yes      |        | URL of the Load!64 online service (e.g. `https://api.load64.app`). Used for ROMSet lookup, metadata import, and confidence tracking. If not set, online features are unavailable. |

## 3. Example

| games_directory        | show_splashscreen | server_url                    |
|------------------------|-------------------|-------------------------------|
| /Users/steve/Games/C64 | true              | https://api.load64.app        |
