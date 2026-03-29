## Primary Purpose

Manage game configuration and assets.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Manage                                                       │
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
│  │   Third-party Databases                                                │  │
│  │   Saves                                                                │  │
│  │   Controls                                                             │  │
│  │   Controllers                                                          │  │
│  │   Profiles                                                             │  │
│  │   VICE Arguments                                                       │  │
│  │   Key Mappings                                                         │  │
│  │   Environment Variables                                                │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the game being managed<br/>

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed<br/>
**Purpose:** Navigate to individual management areas for this game<br/>

| Item                  | Behaviour                                                                                      |
|-----------------------|------------------------------------------------------------------------------------------------|
| Game Info             | Navigate to the [Game Info screen](Game-Info-Screen)                                           |
| ROMs                  | Navigate to the [Game ROM List screen](Game-ROM-List-Screen)                                   |
| Cover Thumbnail       | Navigate to the [Game Media screen](Game-Media-Edit-Screen) for Cover Thumbnail                |
| Loading Screen        | Navigate to the [Game Media screen](Game-Media-Edit-Screen) for Loading Screen                 |
| Title Screen          | Navigate to the [Game Media screen](Game-Media-Edit-Screen) for Title Screen                   |
| Gameplay Screen       | Navigate to the [Game Media screen](Game-Media-Edit-Screen) for Gameplay Screen                |
| Third-party Databases | Navigate to the [Game Third-party Database List screen](Game-Third-Party-Database-List-Screen) |
| Saves                 | Navigate to the [Save List screen](Save-List-Screen) in manage mode                            |
| Controls              | Navigate to the [Game Control List screen](Game-Control-List-Screen)                           |
| Controllers           | Navigate to the [Controller Selection screen](Controller-Selection-Screen)                     |
| Profiles              | Navigate to the [Game Profiles Selection screen](Game-Profiles-Selection-Screen)               |
| VICE Arguments        | Navigate to the [Vice Argument List screen](Vice-Argument-List-Screen)                         |
| Key Mappings          | Navigate to the [Key Mapping List screen](Key-Mapping-List-Screen)                             |
| Environment Variables | Navigate to the [Environment Variable List screen](Environment-Variable-List-Screen)           |


### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.<br/>
