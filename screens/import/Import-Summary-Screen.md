## Primary Purpose

Review all choices made during the import flow before confirming or managing catalogue sources.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import – The Last Ninja                [Manage Sources]  [Confirm]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  SUMMARY                                                                     │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  ┌────────────┐                                                        │  │
│  │  │            │  Title              The Last Ninja                     │  │
│  │  │            │  Publisher          System 3                           │  │
│  │  │   Cover    │  Year               1987                               │  │
│  │  │            │  Colour Encoding    PAL                                │  │
│  │  │            │  True Drive         No                                 │  │
│  │  └────────────┘  Notes              —                                  │  │
│  │                                                                        │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                  │  │
│  │  │              │  │              │  │              │                  │  │
│  │  │              │  │              │  │              │                  │  │
│  │  │              │  │              │  │              │                  │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘                  │  │
│  │      Loading            Title            Gameplay                      │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Sources: GameBase64:243, MobyGames:1234                                     │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** [Manage Sources], [Confirm], and [Back] CTAs<br/>
**Interactive:** [Manage Sources], [Confirm], and [Back] CTAs<br/>
**Purpose:** Show the game being imported and provide final actions<br/>

The title displays `Import – <title>` where `<title>` is the game title from the Load!64 Catalogue for recognised games, or the ROM filename for unrecognised games.

### [Back] CTA

Returns to the previous screen.

### [Manage Sources] CTA

Returns to the [Game Catalogue Sources List screen](Game-Catalogue-Sources-List-Screen) to add, change, or remove catalogue links. On return, any newly fetched values are available for review on the [Game Info screen](Game-Info-Screen) and [Import Media screen](Import-Media-Screen) before reaching this screen again.

### [Confirm] CTA

Applies all choices — saves the game record with current info fields, media, controls, and catalogue sources — and advances to the next suggestion in the import queue. Confidence tracking data is submitted to the Load!64 Catalogue.

## SUMMARY

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display all choices made during the import flow<br/>

Shows:
- **Cover thumbnail** alongside **Title, Publisher, Year, Colour Encoding, True Drive Emulation, Notes** — the values that will be saved
- **Screenshots** — Loading Screen, Title Screen, Gameplay Screen displayed as thumbnails in a row. Empty slots show a placeholder. See [Media](Media) for expected dimensions per slot.

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Show the catalogues linked during this import session<br/>

Lists all catalogues linked during this session with their IDs. Not shown if no catalogues are linked.

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Sources: <Source>, <Source>                                                 │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Behaviour

- Escape returns to the [Import Controls screen](Import-Controls-Screen) without discarding any choices.
