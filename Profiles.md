## 1. Overview

```
┌───────────────────────┐                                     
│                       │                                     
│  LaunchConfiguration  │                                     
│                       │                                     
└───────────────────────┘                                     
           │                                                 
           │                                                 
           │                                                 
           ○                                                 
          ╱│╲                                                
  ┌─────────────────┐        ┌─────────────────────────────────┐        ┌───────────────────────────────┐         ┌──────────────────────┐
  │                 │       ╱│                                 │╲       │                               │        ╱│                      │
  │   Controller    │┼─────○─│        ProfileController        │─○─────┼│            Profile            │┼──────○─│   AutosaveSchedule   │
  │                 │       ╲│                                 │╱       │                               │        ╲│                      │
  └─────────────────┘        ├─────────────────────────────────┤        ├───────────────────────────────┤         └──────────────────────┘
                             │                                 │        │                               │         ┌──────────────────────┐
                             │ profile_id: integer [pk, fk]    │        │ id: integer [pk]              │        ╱│                      │
                             │ controller_id: integer [pk, fk] │        │ name: text [unique, required] │┼──────○─│     ViceArgument     │
                             │                                 │        │ default: boolean [required]   │        ╲│                      │
                             │                                 │        │                               │         └──────────────────────┘
                             └─────────────────────────────────┘        └───────────────────────────────┘                                 
                                    ┼                    ┼                                      
                                    │                    │                                      
                                    │                    │                                      
                                ┌───┘                    └──┐                                   
                                │                           │                                   
                                ○                           ○                                   
                               ╱│╲                         ╱│╲                                  
                       ┌──────────────────┐      ┌───────────────────────┐                       
                       │                  │      │                       │                       
                       │    KeyMapping    │      │  EnvironmentVariable  │                       
                       │                  │      │                       │                       
                       └──────────────────┘      └───────────────────────┘
```

Profiles define reusable configuration that can be applied to one or more games, avoiding duplication when many games share the same autosave schedules, control mappings, key mappings, environment variables, or VICE arguments.

A game's [launch configuration](Launch-Configuration) references one or more profiles by name. Profiles are applied in order — later profiles override earlier ones where conflicts occur.

At most one profile may be marked as the default. The default profile is automatically applied to any launch configuration that does not explicitly reference any profiles. If a launch configuration does reference profiles and also requires the default profile, it must include it explicitly alongside the others.

## 2. Tables

### Profile

| Field   | Type    | PK  | FK  | Nullable | Unique | Description                                                         |
|---------|---------|-----|-----|----------|--------|---------------------------------------------------------------------|
| id      | integer | yes |     |          |        | Surrogate primary key.                                              |
| name    | text    |     |     |          | yes    | Display name for the profile (e.g. `"multiplayer"`).                 |
| default | boolean |     |     |          |        | Whether this is the default profile. At most one row may be `true`. |

### ProfileController

| Field         | Type    | PK  | FK             | Nullable | Unique | Description                          |
|---------------|---------|-----|----------------|----------|--------|--------------------------------------|
| profile_id    | integer | yes | Profile.id     |          | 1      | Reference to the profile.            |
| controller_id | integer | yes | Controller.id  |          | 1      | Reference to the controller.         |

## 3. Example

**profile**

| id | name        | default |
|----|-------------|---------|
| 1  | default     | true    |
| 2  | multiplayer | false   |
| 3  | shmups      | false   |
