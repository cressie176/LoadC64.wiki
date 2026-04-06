## Primary Purpose

Manage game configuration and assets.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title>                                                        [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │   GAME                                                                 │  │
│  │ > Game Info                                                            │  │
│  │   Catalogue Sources                                                    │  │
│  │   ROMs                                                                 │  │
│  │   Snapshots                                                            │  │
│  │                                                                        │  │
│  │   MEDIA                                                                │  │
│  │   Cover Thumbnail                                                      │  │
│  │   Loading Screen                                                       │  │
│  │   Title Screen                                                         │  │
│  │   Gameplay Screen                                                      │  │
│  │                                                                        │  │
│  │   CONFIGURATION                                                        │  │
│  │   Controls                                                             │  │
│  │   Profiles                                                             │  │
│  │   VICE Arguments                                                       │  │
│  │   Key Mappings                                                         │  │
│  │   Environment Variables                                                │  │
│  │                                                                        │  │
│  │   DANGER ZONE                                                          │  │
│  │   Delete Game                                                          │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Back] CTA only<br/>
**Interactive:** [Back] CTA only<br/>
**Purpose:** Identify the game being managed<br/>

### [Back] CTA

Returns to the previous screen.

### LIST

**Type:** Single-selection vertical list with group headers<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed<br/>
**Purpose:** Navigate to individual management areas for this game<br/>

Items are organised into four named groups. Group headers (GAME, MEDIA, CONFIGURATION, DANGER ZONE) are non-selectable; directional navigation skips them. Focus wraps vertically. Returning from a sub-screen restores focus to the previously selected item.

The DANGER ZONE group contains destructive or irreversible actions. It is rendered with a distinct visual treatment (e.g. red or warning colour) to make its nature immediately obvious. The exact treatment is an implementation decision but must be applied consistently.

| Item                  | Group         | Behaviour                                                                                |
|-----------------------|---------------|------------------------------------------------------------------------------------------|
| Game Info             | GAME          | Navigate to the [Game Info Edit screen](Game-Info-Edit-Screen)                           |
| Catalogue Sources     | GAME          | Navigate to the [Game Catalogue Sources List screen](Game-Catalogue-Sources-List-Screen) |
| ROMs                  | GAME          | Navigate to the [Game ROM List screen](Game-ROM-List-Screen)                             |
| Snapshots             | GAME          | Navigate to the [Snapshot List screen](Snapshot-List-Screen) in manage mode              |
| Cover Thumbnail       | MEDIA         | Navigate to the [Game Media screen](Game-Media-Edit-Screen) for Cover Thumbnail          |
| Loading Screen        | MEDIA         | Navigate to the [Game Media screen](Game-Media-Edit-Screen) for Loading Screen           |
| Title Screen          | MEDIA         | Navigate to the [Game Media screen](Game-Media-Edit-Screen) for Title Screen             |
| Gameplay Screen       | MEDIA         | Navigate to the [Game Media screen](Game-Media-Edit-Screen) for Gameplay Screen          |
| Controls              | CONFIGURATION | Navigate to the [Game Control List screen](Game-Control-List-Screen)                     |
| Profiles              | CONFIGURATION | Navigate to the [Game Profiles Selection screen](Game-Profiles-Selection-Screen)         |
| VICE Arguments        | CONFIGURATION | Navigate to the [Vice Argument List screen](Vice-Argument-List-Screen)                   |
| Key Mappings          | CONFIGURATION | Navigate to the [Key Mapping List screen](Key-Mapping-List-Screen)                       |
| Environment Variables | CONFIGURATION | Navigate to the [Environment Variable List screen](Environment-Variable-List-Screen)     |
| Delete Game           | DANGER ZONE   | Opens the Delete Game confirmation overlay                                                |

### Delete Game

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Delete The Last Ninja?       │                          │
│                    │                              │                          │
│                    │ This will permanently delete │                          │
│                    │ the game directory and all   │                          │
│                    │ its files from disk.         │                          │
│                    │                              │                          │
│                    │ Type the game title to       │                          │
│                    │ confirm:                     │                          │
│                    │ ┌──────────────────────────┐ │                          │
│                    │ │ _                        │ │                          │
│                    │ └──────────────────────────┘ │                          │
│                    │                              │                          │
│                    │   [Delete]   [Cancel]        │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

The overlay displays the game title. The user must type the title exactly (case-insensitive) to enable [Delete]. [Delete] remains disabled until the entered text matches.

| Option   | Behaviour                                                                                                                                               |
|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Delete] | Delete the game directory and all its files from disk, remove the game from the database, and return to the [Game Carousel screen](Game-Carousel-Screen) |
| [Cancel] | Close the overlay and return focus to the list                                                                                                          |

Deleting a game also permanently deletes all of its associated database records, including ROMs, media, controls, control assignments, launch configuration, snapshots, and compilation membership entries.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.<br/>
