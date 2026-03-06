## Primary Purpose

View and manage the configuration for a profile.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Profile Name>                                          [Rename]  [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  SETTINGS                                                                    │
│  ┌───────────────────────────────────────────────────────────────────────┐   │
│  │ > Autosaves                   2 schedules                             │   │
│  │   Controls                    5 mappings                              │   │
│  │   VICE Arguments              3 arguments                             │   │
│  └───────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Rename] and [Delete] CTAs only<br/>
**Interactive:** [Rename] and [Delete] CTAs only<br/>
**Purpose:** Display the profile name and provide rename and delete actions<br/>

### SETTINGS

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed (Autosaves, Controls, VICE Arguments)<br/>
**Purpose:** Navigate to individual setting categories for this profile<br/>

Each row shows the category name and a summary count of configured items. If a category has no configured items, the count is shown as `—`.

| Item           | Behaviour                                           |
|----------------|-----------------------------------------------------|
| Autosaves      | Navigate to the Profile Autosaves screen            |
| Controls       | Navigate to the Profile Controls screen             |
| VICE Arguments | Navigate to the Profile VICE Arguments screen       |

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other detail screens. No messages are shown on this screen.<br/>

### [Rename] CTA

Opens a text input overlay for editing the profile name.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Profile Name>                                          [Rename]  [Delete]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐   │
│  │ Two Players_                                                          │   │
│  └───────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

#### Behaviour

- Opens pre-populated with the current profile name.
- Enter saves the new name, renames the profile file using the derived slug, and returns to the Profile Detail screen.
- Escape cancels without saving and returns to the Profile Detail screen.
- If validation fails, the error is shown in the bottom bar and the input remains open.

#### Validation Rules

| Name | Type   | Required | Notes                                                                    |
|------|--------|----------|--------------------------------------------------------------------------|
| Name | String | Yes      | Must not be empty; derived slug must not duplicate an existing profile   |

### [Delete] CTA

Opens a confirmation overlay before deleting.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    ┌──────────────────────────────┐                          │
│                    │ Delete <Profile Name>?       │                          │
│                    │                              │                          │
│                    │   > Yes                      │                          │
│                    │     No                       │                          │
│                    └──────────────────────────────┘                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

If the profile is referenced by one or more games, a warning is shown:

```
<Profile Name> is used by <n> game(s). Deleting it will remove their profile reference.
```

| Option | Behaviour                                                              |
|--------|------------------------------------------------------------------------|
| Yes    | Delete the profile and return to the Profiles screen                   |
| No     | Close the overlay and return to Profile Detail                         |
