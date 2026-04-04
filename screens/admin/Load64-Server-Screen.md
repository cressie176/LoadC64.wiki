## Primary Purpose

Set the host address of the Load!64 Server.

## Secondary Purpose

- Enable or disable online features (ROMSet lookup, metadata import, confidence tracking)

If no host is configured, all online features are unavailable. Clearing the host disables them.

## Main Screen Design

When a host is configured:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Load!64 Server                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │  Host             │ api.load64.app:443_                             │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │ [Save]   [Cancel]                                                      │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no host is configured:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Load!64 Server                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │  Host             │ _                                               │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │  [Save]   [Cancel]                                                     │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Online features are disabled. Enter a Load!64 Server host to enable them.  │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the current screen<br/>

### FORM

**Type:** Form<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Purpose:** Enter or edit the Load!64 Server host address<br/>

Pre-populated with the current host if configured, or empty if not.

Leaving the field empty and saving clears the configured host, disabling all online features.

### [Save] / [Cancel]

- [Save] validates the host. If valid, saves it and returns to the [General Settings screen](General-Settings-Screen). If invalid, displays an error in the bottom bar and keeps the form open.
- [Cancel] discards changes and returns to the [General Settings screen](General-Settings-Screen).

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display status messages and validation errors<br/>

When no host is configured:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Online features are disabled. Enter a Load!64 Server host to enable them.  │
└──────────────────────────────────────────────────────────────────────────────┘
```

After a validation error:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Error message>                                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Validation Rules

| Name | Type   | Required | Notes                                              |
|------|--------|----------|----------------------------------------------------|
| Host | String | No       | If provided, must be a valid hostname and port.    |
