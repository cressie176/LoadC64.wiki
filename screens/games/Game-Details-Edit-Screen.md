## Primary Purpose

Edit game info fields, and optionally review and apply values imported from a third party catalogue.

## Main Screen Design

### Simple edit mode

Used when reached from [Game Management screen](Game-Management-Screen).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Game Title> > Game Details                                         [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                                                                        │  │
│  │  Title                                                                 │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ The Last Ninja_         │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Publisher                                                             │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ System 3_               │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Year                                                                  │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ 1987_                   │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Colour Encoding                                                       │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ PAL                  \/ │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  True Drive Emulation                                                  │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ No                   \/ │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Notes                                                                 │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ _                       │                                           │  │
│  │  │                         │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  [Fetch]   [Save]   [Cancel]                                           │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Import mode — no fetch yet

Used when reached from the import flow before any fetch has been performed. The form shows only current values; no imported column is visible.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > <Title> > Game Details                        [Next]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                                                                        │  │
│  │  Title                                                                 │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ The Last Ninja_         │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Publisher                                                             │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ System 3_               │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Year                                                                  │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ 1987_                   │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Colour Encoding                                                       │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ PAL                  \/ │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  True Drive Emulation                                                  │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ No                   \/ │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Notes                                                                 │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ _                       │                                           │  │
│  │  │                         │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  [Fetch]                                                               │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Import mode — after fetch

After a fetch has been performed, the breadcrumb updates to include the source and the imported column appears for fields where the fetched value differs from the current value.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Import Games > <Title> > Game Details > <Source>             [Next]  [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                                                                        │  │
│  │  Title                                                                 │  │
│  │  ┌─────────────────────────┐       ┌─────────────────────────┐         │  │
│  │  │ The Last Ninja_         │  [<]  │ Last Ninja, The         │         │  │
│  │  └─────────────────────────┘       └─────────────────────────┘         │  │
│  │                                                                        │  │
│  │  Publisher                                                             │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ System 3_               │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Year                                                                  │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ 1987_                   │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Colour Encoding                                                       │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ PAL                  \/ │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  True Drive Emulation                                                  │  │
│  │  ┌─────────────────────────┐                                           │  │
│  │  │ No                   \/ │                                           │  │
│  │  └─────────────────────────┘                                           │  │
│  │                                                                        │  │
│  │  Notes                                                                 │  │
│  │  ┌─────────────────────────┐       ┌─────────────────────────┐         │  │
│  │  │ _                       │  [<]  │ Classic arcade…         │         │  │
│  │  │                         │       │                         │         │  │
│  │  └─────────────────────────┘       └─────────────────────────┘         │  │
│  │                                                                        │  │
│  │  [Fetch]                                                               │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

## TOP BAR

**Focusable:** [Back] CTA (simple edit mode); [Next] and [Back] CTAs (import mode)<br/>
**Interactive:** [Back] CTA (simple edit mode); [Next] and [Back] CTAs (import mode)<br/>
**Purpose:** Identify the screen and the current mode<br/>

- In simple edit mode the title is `<Game Title> > Game Details`.
- In import mode before a fetch the title is `Import Games > <Title> > Game Details`.
- In import mode after a fetch the title is `Import Games > <Title> > Game Details > <Source>`.
- See [Import Candidate screen](Import-Candidate-Screen) for the `<Title>` derivation rule.
- See [User Experience](User-Experience) for the `<Source>` format.

### [Next] CTA

Import mode only. Saves the current field values to the game record, records acceptance or rejection of each imported value for confidence tracking, and navigates to the [Cover Art screen](Cover-Art-Screen) in import mode.

### [Back] CTA

In simple edit mode, returns to the [Game Management screen](Game-Management-Screen).

In import mode, returns to the [Game Catalogue Links screen](Game-Catalogue-Links-Screen).

## FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Edit game details fields, and in import mode review and apply imported values field by field<br/>

| Field                | Type             | Required | Notes                                       |
|----------------------|------------------|----------|---------------------------------------------|
| Title                | Text input       | Yes      | Must not be empty.                          |
| Publisher            | Text input       | No       |                                             |
| Year                 | Text input       | No       |                                             |
| Colour Encoding      | Dropdown         | Yes      | PAL, NTSC, or Unknown. Defaults to Unknown. |
| True Drive Emulation | Dropdown         | Yes      | Yes or No. Defaults to No.                  |
| Notes                | Multi-line input | No       |                                             |

In import mode after a fetch, fields where the fetched value differs from the current value show a read-only imported input to the right and a `[<]` button between them. Fields that already match show only the current input. Colour Encoding and True Drive Emulation are not supplied by third party catalogues and are never shown in the two-column import layout.

### Colour Encoding values

| Option  | Stored value |
|---------|--------------|
| PAL     | `pal`        |
| NTSC    | `ntsc`       |
| Unknown | `unknown`    |

### True Drive Emulation values

| Option | Stored value |
|--------|--------------|
| Yes    | `true`       |
| No     | `false`      |

### [<] button

Import mode only. Appears between the current and imported inputs for each field where the values differ. Pressing it copies the imported value into the current input. Focus moves to the current input after copying, allowing immediate editing.

Long imported values (e.g. Notes) are truncated in the imported input with a trailing `…`. The full value is copied when `[<]` is pressed.

### [Fetch] button

Available in both simple edit mode and import mode. Located in the form footer alongside [Save] and [Cancel] (simple mode) or alone (import mode). Opens a context menu listing the catalogues currently linked to this game:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Fetch from                   │                          │
│                    │                              │                          │
│                    │   > GameBase64               │                          │
│                    │     MobyGames                │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

Selecting a catalogue fetches game details from that catalogue using the Pattern B async operation (see [User Experience](User-Experience)). On success, the imported column is populated with the fetched values and the breadcrumb updates to include the source. [Fetch] remains available after a fetch has been performed, allowing the user to re-fetch from the same or a different catalogue.

If no catalogues are linked to the game, [Fetch] is disabled. When [Fetch] is focused, the bottom bar shows:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  No catalogues linked. Add a catalogue link to enable fetch.                 │
└──────────────────────────────────────────────────────────────────────────────┘
```

### [Save] / [Cancel]

Simple edit mode only.

- [Save] saves the current field values to the game record and returns to the [Game Management screen](Game-Management-Screen).
- [Cancel] discards changes and returns to the [Game Management screen](Game-Management-Screen).

## BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display fetch hints and validation errors<br/>

When [Fetch] is focused and no catalogues are linked:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  No catalogues linked. Add a catalogue link to enable fetch.                 │
└──────────────────────────────────────────────────────────────────────────────┘
```

While fetching:

```
├────────────────────────────────────────────────────────���─────────────────────┤
│ BOTTOM BAR                                                                   │
│  Fetching from <Catalogue Name>…                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

After a fetch error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Could not fetch from <Catalogue Name>. Check the ID and try again.          │
└──────────────────────────────────────────────────────────────────────────────┘
```

After a validation error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Error message>                                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Confidence Tracking

Import mode only. When [Next] is pressed, Load!64 records the outcome for each field against the third party catalogue:

- Field value matches fetched value → acceptance recorded
- Field value differs from fetched value (user typed their own) → rejection recorded

See [Game Import](Game-Import) for details.

## Validation Rules

| Name  | Type   | Required | Notes              |
|-------|--------|----------|--------------------|
| Title | String | Yes      | Must not be empty. |
