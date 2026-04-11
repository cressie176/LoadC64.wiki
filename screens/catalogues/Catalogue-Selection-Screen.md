## Primary Purpose

Select a third-party catalogue to fetch metadata and media from during a game details edit or import flow.

## Main Screen Design

### Import mode

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > <Title> > Game Details > Catalogues                  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > GameBase64                                                           │  │
│  │   MobyGames                                                            │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Simple edit mode

Reached from [Game Details Edit screen](Game-Details-Edit-Screen) via [Fetch] when editing from Game Management.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Game Details > Catalogues                            [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > GameBase64                                                           │  │
│  │   MobyGames                                                            │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** [Back] CTA<br/>
**Interactive:** [Back] CTA<br/>
**Purpose:** Show navigation context and provide a back action<br/>

- In import mode the title is `Import Games > <Title> > Game Details > Catalogues`.
- In simple edit mode the title is `<Game Title> > Game Details > Catalogues`.
- See [Import Candidate screen](Import-Candidate-Screen) for the `<Title>` derivation rule.

### [Back] CTA

Returns to the [Game Details Edit screen](Game-Details-Edit-Screen).

## LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by catalogue name<br/>
**Purpose:** Pick a catalogue to fetch from<br/>

Lists all supported catalogues, whether or not a source ID is already known for this game. Each row shows the catalogue name only.

Selecting a catalogue navigates to the [Catalogue Fetch screen](Catalogue-Fetch-Screen) for that catalogue.

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are displayed on this screen.<br/>
