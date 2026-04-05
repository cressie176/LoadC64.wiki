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
│  │ > Game Info                                                            │  │
│  │   ROMs                                                                 │  │
│  │   Cover Thumbnail                                                      │  │
│  │   Loading Screen                                                       │  │
│  │   Title Screen                                                         │  │
│  │   Gameplay Screen                                                      │  │
│  │   Catalogue Sources                                                    │  │
│  │   Snapshots                                                            │  │
│  │   Controls                                                             │  │
│  │   Controllers                                                          │  │
│  │   Profiles                                                             │  │
│  │   VICE Arguments                                                       │  │
│  │   Key Mappings                                                         │  │
│  │   Environment Variables                                                │  │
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

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed<br/>
**Purpose:** Navigate to individual management areas for this game<br/>

| Item                  | Behaviour                                                                                      |
|-----------------------|------------------------------------------------------------------------------------------------|
| Game Info             | Navigate to the [Game Info Edit screen](Game-Info-Edit-Screen)                                           |
| ROMs                  | Navigate to the [Game ROM List screen](Game-ROM-List-Screen)                                   |
| Cover Thumbnail       | Navigate to the [Game Media screen](Game-Media-Edit-Screen) for Cover Thumbnail                |
| Loading Screen        | Navigate to the [Game Media screen](Game-Media-Edit-Screen) for Loading Screen                 |
| Title Screen          | Navigate to the [Game Media screen](Game-Media-Edit-Screen) for Title Screen                   |
| Gameplay Screen       | Navigate to the [Game Media screen](Game-Media-Edit-Screen) for Gameplay Screen                |
| Catalogue Sources     | Navigate to the [Game Catalogue Sources List screen](Game-Catalogue-Sources-List-Screen)       |
| Snapshots             | Navigate to the [Snapshot List screen](Snapshot-List-Screen) in manage mode                    |
| Controls              | Navigate to the [Game Control List screen](Game-Control-List-Screen)                           |
| Controllers           | Navigate to the [Controller Selection screen](Controller-Selection-Screen)                     |
| Profiles              | Navigate to the [Game Profiles Selection screen](Game-Profiles-Selection-Screen)               |
| VICE Arguments        | Navigate to the [Vice Argument List screen](Vice-Argument-List-Screen)                         |
| Key Mappings          | Navigate to the [Key Mapping List screen](Key-Mapping-List-Screen)                             |
| Environment Variables | Navigate to the [Environment Variable List screen](Environment-Variable-List-Screen)           |
| Delete Game           | Opens the Delete Game confirmation overlay                                                      |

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
