## Primary Purpose

View, add, edit, and remove third-party catalogue links for a game.

## Main Screen Design

### Standard mode

Reached from the [Game Management screen](Game-Management-Screen).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Catalogues                                    [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Links                                                                       │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  Catalogue                    ID                                       │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │ > GameBase64                  243                                      │  │
│  │   MobyGames                   1234                                     │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### No catalogues linked

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Catalogues                                    [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Link a catalogue to enable metadata and media fetch.                        │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### All catalogues linked

When all supported catalogues are already linked, [Add] is not shown:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Catalogues                                           [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Links                                                                       │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  Catalogue                    ID                                       │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │ > GameBase64                  243                                      │  │
│  │   MobyGames                   1234                                     │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Game Title> is linked to all supported catalogues.                         │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Import mode

Reached from the import flow between the [Import Candidate screen](Import-Candidate-Screen) and the [Game Details Edit screen](Game-Details-Edit-Screen).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > <Title> > Catalogues                          [Add]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Links                                                                       │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  Catalogue                    ID                                       │  │
│  ├────────────────────────────────────────────────────────────────────────┤  │
│  │ > GameBase64                  243                                      │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** [Add] (when present) and [Back] CTAs<br/>
**Interactive:** [Add] (when present) and [Back] CTAs<br/>
**Purpose:** Identify the game and provide access to adding catalogue links<br/>

- In standard mode the title is `<Game Title> > Catalogues`.
- In import mode the title is `Import Games > <Title> > Catalogues`.
- See [Import Candidate screen](Import-Candidate-Screen) for the `<Title>` derivation rule.

### [Add] CTA

Navigates to the [Game Catalogue Link Add screen](Game-Catalogue-Link-Add-Screen). Only shown when at least one supported catalogue is not yet linked to this game.

### [Back] CTA

Returns to the previous screen.

## Links

**Type:** Two-column single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by catalogue name<br/>
**Purpose:** View and manage the catalogue links for this game<br/>

The list is titled **Links**. Column headers are **Catalogue** and **ID**. Each row shows the catalogue name and the linked ID.

Pressing Return on a focused row navigates to the [Game Catalogue Link Edit screen](Game-Catalogue-Link-Edit-Screen) for that entry.

### Context Menu

| Action | Behaviour                                                                |
|--------|--------------------------------------------------------------------------|
| Remove | Opens a confirmation overlay before removing the focused catalogue link  |

Remove confirmation overlay:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Remove <Catalogue Name>?     │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Option | Behaviour                                                           |
|--------|---------------------------------------------------------------------|
| Yes    | Remove the catalogue link and return focus to the list              |
| No     | Close the overlay and return focus to the list                      |

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display contextual hints and confirmation messages<br/>

When all supported catalogues are linked:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Game Title> is linked to all supported catalogues.                         │
└──────────────────────────────────────────────────────────────────────────────┘
```

After removing a catalogue link:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Catalogue Name> removed                                                    │
└──────────────────────────────────────────────────────────────────────────────┘
```
