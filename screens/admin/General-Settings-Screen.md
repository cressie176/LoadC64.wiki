## Primary Purpose

Configure application-level settings for Load!64.

## Secondary Purpose

- Set the games directory path
- Set paths to VICE machine binaries
- Configure the Load!64 Server host

The General Settings screen is reached from the Admin Hub.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  General Settings                                                    [Back]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Games Directory                                                      │  │
│  │   Machine Binaries                                                     │  │
│  │   Load!64 Server                                                       │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Back] CTA only<br/>
**Interactive:** [Back] CTA only<br/>
**Purpose:** Identify the current screen<br/>

### [Back] CTA

Returns to the previous screen.

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed<br/>
**Purpose:** Navigate to individual setting categories<br/>

| Item             | Behaviour                                                                    |
|------------------|------------------------------------------------------------------------------|
| Games Directory  | Navigate to the [Games Directory Edit screen](Games-Directory-Edit-Screen)   |
| Machine Binaries | Navigate to the [Machine Binary List screen](Machine-Binary-List-Screen)     |
| Load!64 Server   | Navigate to the [Load!64 Server screen](Load64-Server-Screen)                |

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.<br/>
