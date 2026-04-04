## Primary Purpose

Manage game configuration and assets.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> – Manage                                               [Back]  │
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
│  │   External IDs                                                         │  │
│  │   Snapshots                                                            │  │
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
| Game Info             | Navigate to the [Game Info screen](Game-Info-Screen)                                           |
| ROMs                  | Navigate to the [Game ROM List screen](Game-ROM-List-Screen)                                   |
| Cover Thumbnail       | Navigate to the [Game Media screen](Game-Media-Edit-Screen) for Cover Thumbnail                |
| Loading Screen        | Navigate to the [Game Media screen](Game-Media-Edit-Screen) for Loading Screen                 |
| Title Screen          | Navigate to the [Game Media screen](Game-Media-Edit-Screen) for Title Screen                   |
| Gameplay Screen       | Navigate to the [Game Media screen](Game-Media-Edit-Screen) for Gameplay Screen                |
| External IDs          | Navigate to the [External ID List screen](Game-External-ID-List-Screen)                        |
| Snapshots             | Navigate to the [Snapshot List screen](Snapshot-List-Screen) in manage mode                    |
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
