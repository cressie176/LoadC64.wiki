## Primary Purpose

Select a media slot to view or change the image assigned to it.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Media                                                [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Cover Thumbnail          cover.jpg                                   │  │
│  │   Loading Screen           loading.jpg                                 │  │
│  │   Title Screen             —                                           │  │
│  │   Gameplay Screen          gameplay.jpg                                │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Back] CTA only<br/>
**Interactive:** [Back] CTA only<br/>
**Purpose:** Identify the game and provide a back action<br/>

### [Back] CTA

Returns to the [Game Management screen](Game-Management-Screen).

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed (Cover Thumbnail, Loading Screen, Title Screen, Gameplay Screen)<br/>
**Purpose:** Navigate to the media edit screen for the chosen slot<br/>

Each row shows the slot name and the filename of the currently assigned image, or `—` if no image is assigned. Selecting a slot navigates to the [Media List screen](Media-List-Screen) for that slot.

| Slot             | Navigates to                                                                   |
|------------------|--------------------------------------------------------------------------------|
| Cover Thumbnail  | [Media List screen](Media-List-Screen) for Cover Thumbnail           |
| Loading Screen   | [Media List screen](Media-List-Screen) for Loading Screen            |
| Title Screen     | [Media List screen](Media-List-Screen) for Title Screen              |
| Gameplay Screen  | [Media List screen](Media-List-Screen) for Gameplay Screen           |

Returning from the Media List screen restores focus to the previously selected slot.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.<br/>
