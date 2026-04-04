## Primary Purpose

Set the URL of the Load!64 online service.

## Secondary Purpose

- Enable or disable online features (ROMSet lookup, metadata import, confidence tracking)

If no URL is configured, all online features are unavailable. Clearing the URL disables them.

## Main Screen Design

When a URL is configured:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Server URL                                                                  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │  URL              │ https://api.load64.app_                         │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │ [Save]   [Cancel]                                                      │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

When no URL is configured:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Server URL                                                                  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FORM                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                   ┌─────────────────────────────────────────────────┐  │  │
│  │  URL              │ _                                               │  │  │
│  │                   └─────────────────────────────────────────────────┘  │  │
│  │                                                                        │  │
│  │  [Save]   [Cancel]                                                     │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Online features are disabled. Enter a server URL to enable them.            │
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
**Purpose:** Enter or edit the Load!64 server URL<br/>

Pre-populated with the current URL if configured, or empty if not.

Leaving the field empty and saving clears the configured URL, disabling all online features.

### [Save] / [Cancel]

- [Save] validates the URL. If valid, saves it and returns to the [General Settings screen](General-Settings-Screen). If invalid, displays an error in the bottom bar and keeps the form open.
- [Cancel] discards changes and returns to the [General Settings screen](General-Settings-Screen).

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display status messages and validation errors<br/>

When no URL is configured:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  Online features are disabled. Enter a server URL to enable them.            │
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

| Name | Type   | Required | Notes                                             |
|------|--------|----------|---------------------------------------------------|
| URL  | String | No       | If provided, must be a valid HTTP or HTTPS URL.   |
