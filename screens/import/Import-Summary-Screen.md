## Primary Purpose

Review all choices made during the import flow before confirming or managing catalogue sources.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > <Title> > Summary       [Manage Sources]  [Confirm]  [Back]  │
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
│  Sources: GameBase64: 243, MobyGames: 1234                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** [Manage Sources], [Confirm], and [Back] CTAs<br/>
**Interactive:** [Manage Sources], [Confirm], and [Back] CTAs<br/>
**Purpose:** Show the game being imported and provide final actions<br/>

- The title displays `Import Games > <Title> > Summary`. 
- See [Import Candidate screen](Import-Candidate-Screen) for the `<Title>` derivation rule.

### [Back] CTA

Returns to the previous screen.

### [Manage Sources] CTA

Returns to the [Game Catalogue Sources List screen](Game-Catalogue-Sources-List-Screen) to add, change, or remove catalogue links. On return, any newly fetched values are available for review on the [Game Info Edit screen](Game-Info-Edit-Screen) and [Import Media screen](Import-Media-Screen) before reaching this screen again.

### [Confirm] CTA

Applies all choices — saves the game record with current info fields, media, controls, profiles, compilations, and catalogue sources — and advances to the next suggestion in the import queue.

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

- Escape returns to the [Import Compilations screen](Import-Compilations-Screen) without discarding any choices.
