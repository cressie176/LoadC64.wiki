## Primary Purpose

Review all choices made during the import flow before confirming or augmenting with an additional source.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import – Summary                                   [Add Source]  [Confirm]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  SUMMARY                                                                     │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  ┌────────────┐                                                        │  │
│  │  │            │  Title      The Last Ninja                             │  │
│  │  │            │  Publisher  System 3                                   │  │
│  │  │   Cover    │  Year       1987                                       │  │
│  │  │            │  Notes      —                                          │  │
│  │  │            │                                                        │  │
│  │  └────────────┘                                                        │  │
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
│   Sources: MobyGames:1234, Gamebase64:44354                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Add Source] and [Confirm] CTAs only<br/>
**Interactive:** [Add Source] and [Confirm] CTAs only<br/>
**Purpose:** Identify the current step and provide final actions<br/>

### [Add Source] CTA

Returns to the [Import Third Party ID screen](Import-Third-Party-ID-Screen) to fetch from an additional source. Choices already made in this session are preserved and displayed alongside new options in subsequent steps. Multiple sources are listed in the Sources row.

### [Confirm] CTA

Applies all choices — saves the info fields and media slots to the game record — and returns to the [Game Management screen](Game-Management-Screen). Confidence tracking data is submitted to the Load!64 online service.

### SUMMARY

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display all choices made during the import flow<br/>

Shows:
- **Sources** — all third-party sources used in this session, with their IDs
- **Cover thumbnail** alongside **Title, Publisher, Year, Notes** — the values that will be saved
- **Screenshots** — Loading Screen, Title Screen, Gameplay Screen displayed as thumbnails in a row. Empty slots show a placeholder. See [Media](Media) for expected dimensions per slot.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.<br/>

### Behaviour

- Escape discards all choices made in this session and returns to the [Game Info screen](Game-Info-Screen) without saving anything.
