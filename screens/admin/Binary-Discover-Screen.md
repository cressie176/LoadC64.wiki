## Primary Purpose

Discover VICE binary paths automatically by scanning a user-supplied path to a VICE application bundle or `bin/` directory.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Binaries > Discover                                                 [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  DISCOVER FORM                                                               │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                  ┌────────────────────────────────────────┐            │  │
│  │  VICE Path       │ /Applications/VICE                     │  [Browse]  │  │
│  │                  └────────────────────────────────────────┘            │  │
│  │                                                                        │  │
│  │  [Discover]   [Cancel]                                                 │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Back] CTA only<br/>
**Interactive:** [Back] CTA only<br/>
**Purpose:** Display the screen title and provide a way to return without running discovery<br/>

### [Back] CTA

Returns to the [Binary List screen](Binary-List-Screen) without making any changes.

### DISCOVER FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Accept a path to a VICE application bundle or `bin/` directory and run auto-discovery<br/>

The VICE Path field accepts a typed path or a path chosen via the OS file picker opened by [Browse].

### [Discover] CTA

Runs auto-discovery against the supplied path. Load!64 scans for known VICE binary names and updates any matching `Machine.binary` values. See [Machines](Machines) for the discovery process.

After discovery completes, returns to the [Binary List screen](Binary-List-Screen) with a confirmation message in the bottom bar:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Discovered <n> binaries.                                                    │
└──────────────────────────────────────────────────────────────────────────────┘
```

### [Cancel] CTA

Returns to the [Binary List screen](Binary-List-Screen) without making any changes.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display the discovery result after auto-discovery completes<br/>

### Validation Rules

| Name      | Type   | Required | Notes                                                             |
|-----------|--------|----------|-------------------------------------------------------------------|
| VICE Path | String | Yes      | Must be a path to a VICE application bundle or `bin/` directory  |
