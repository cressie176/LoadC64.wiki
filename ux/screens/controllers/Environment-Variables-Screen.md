## Primary Purpose

View and edit environment variable overrides for a specific controller device.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Environment                                                          [Add]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌───────────────────────────────────────────────────────────────────────┐   │
│  │ > SDL_JOYSTICK_DEVICE=/dev/input/js1                                  │   │
│  └───────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no overrides have been added:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Environment                                                          [Add]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  No overrides.                                                               │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Add] CTA only<br/>
**Interactive:** [Add] CTA only<br/>
**Purpose:** Display the section title and provide an action to add a new environment variable<br/>

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Insertion order<br/>
**Purpose:** View and edit individual environment variable overrides<br/>

Each row displays a single environment variable string (e.g. `KEY=value`). Selecting an entry opens the Entry Editor overlay for that entry.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display instructions while the entry editor is active, and confirmation messages after saving or deleting an entry<br/>

No message is displayed in the bottom bar while the entry editor is active.

After saving an entry:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Variable saved                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

After deleting an entry:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Variable deleted                                                            │
└──────────────────────────────────────────────────────────────────────────────┘
```

### [Add] CTA

Opens the Entry Editor overlay with an empty input to create a new environment variable.

### Entry Editor Overlay

Inline text input for adding or editing a single environment variable string.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Environment                                                          [Add]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐   │
│  │ SDL_JOYSTICK_MFI=0                                                    │   │
│  └───────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  [Delete]                                                                    │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

#### Behaviour

- Opens pre-populated with the current value when editing an existing entry, or empty when adding a new one.
- Enter saves the entry to the controller configuration file and returns to the list.
- Escape cancels without saving and returns to the list.
- [Delete] is only shown when editing an existing entry. Deletes the entry and returns to the list.
- The value must not be empty. If validation fails, the error is shown in the bottom bar and the input remains open.
