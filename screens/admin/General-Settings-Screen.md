## Primary Purpose

Configure application-level settings for Load!64.

## Secondary Purpose

- Set the games directory path
- Set paths to VICE machine binaries
- Configure the Load!64 server URL

The General Settings screen is reached from the Admin Hub.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  General Settings                                                            │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Games Directory                                                      │  │
│  │   Machine Binaries                                                     │  │
│  │   Server URL                                                           │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Identify the current screen<br/>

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
| Server URL       | Navigate to the [Server URL Edit screen](Server-URL-Edit-Screen)             |

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other screens. No messages are shown on this screen.<br/>
