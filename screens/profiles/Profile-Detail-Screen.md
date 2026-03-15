## Primary Purpose

View and manage the configuration for a profile.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  <Profile Name>                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  SETTINGS                                                                    │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ > Autosaves               2 schedules                                  │  │
│  │   Controllers             3 controllers                                │  │
│  │   VICE Arguments          1 argument                                   │  │
│  │   Key Mappings            0 mappings                                   │  │
│  │   Environment Variables   0 variables                                  │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display the profile name<br/>

### SETTINGS

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Fixed (Autosaves, Controllers, VICE Arguments, Key Mappings, Environment Variables)<br/>
**Purpose:** Navigate to individual setting categories for this profile<br/>

Each row shows the category name and a summary count of configured items, using singular when the count is 1.

| Item                  | Count label                                      | Behaviour                                                                            |
|-----------------------|--------------------------------------------------|--------------------------------------------------------------------------------------|
| Autosaves             | `<n> schedule` / `<n> schedules`                 | Navigate to the [Autosave Schedule List screen](Autosave-Schedule-List-Screen)       |
| Controllers           | `<n> controller` / `<n> controllers`             | Navigate to the [Controller Selection screen](Controller-Selection-Screen)           |
| VICE Arguments        | `<n> argument` / `<n> arguments`                 | Navigate to the [Vice Argument List screen](Vice-Argument-List-Screen)               |
| Key Mappings          | `<n> mapping` / `<n> mappings`                   | Navigate to the [Key Mapping List screen](Key-Mapping-List-Screen)                   |
| Environment Variables | `<n> variable` / `<n> variables`                 | Navigate to the [Environment Variable List screen](Environment-Variable-List-Screen) |

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Structural consistency with other detail screens. No messages are shown on this screen.<br/>
