## Primary Purpose

Manage reusable launch configuration profiles.

## Secondary Purpose

- Create new profiles
- Rename existing profiles
- Delete profiles that are no longer needed

The Profiles screen is reached from the Admin Hub. Profiles are reusable launch configurations (autosave schedules, control mappings, and VICE arguments) that can be applied to one or more games. The `default` profile, if present, is implicitly applied to all games before any other profiles.

## Main Screen Design

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Profiles                                                             [Add]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  LIST                                                                        │
│  ┌───────────────────────────────────────────────────────────────────────┐   │
│  │ > Default                                                             │   │
│  │   Shmups                                                              │   │
│  │   Two Players                                                         │   │
│  └───────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

If no profiles exist:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR                                                                      │
│  Profiles                                                             [Add]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  No profiles configured.                                                     │
│  Select Add to create one.                                                   │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### TOP BAR

**Focusable:** [Add] CTA only<br/>
**Interactive:** [Add] CTA only<br/>
**Purpose:** Identify the current screen and provide access to create a new profile<br/>

### [Add] CTA

Navigates to the Add Profile screen.

### LIST

**Type:** Single-selection vertical list<br/>
**Focusable:** Yes (primary focus region)<br/>
**Interactive:** Yes<br/>
**Order:** Alphabetically by profile name<br/>
**Purpose:** Browse and select profiles for editing<br/>

Each row shows the profile name (e.g. `Default`, `Two Players`, `Shmups`).

Selecting an entry navigates to the Profile Detail screen.

### BOTTOM BAR

**Focusable:** No<br/>
**Interactive:** No<br/>
**Purpose:** Display confirmation messages after deleting a profile<br/>

After deleting a profile:

```
├──────────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR                                                                   │
│  <Profile Name> deleted                                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```
