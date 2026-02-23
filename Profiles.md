## Location

**Directory**: `<data-dir>/profiles/`<br/>
**Filename**: `<profile-slug>.toml`<br/>
**Required**: No<br/>

## Purpose

Profiles define reusable launch configuration that can be applied to one or more games. They use the same structure and parameters as the [Launch Configuration File](Configuration#42-launch-configuration-file), allowing common settings to be shared across multiple games. This avoids duplication when many games share the same autosave schedules, control mappings, or VICE arguments.

## Referencing Profiles

A game references profiles from its `launch.toml` configuration:

```toml
profiles = ["two-player", "shmups"]
```

Profiles are applied in array order. Later profiles override earlier ones where conflicts occur.

## Default Profile

The `default` profile (if it exists) is implicitly applied before all other profiles. This allows site-wide defaults to be defined once and automatically applied to all games.

## Supported Parameters

See [Launch Configuration File](Configuration#42-launch-configuration-file) for the parameters table. Only parameters marked "Profile: yes" can be defined in profile files.

Profile-compatible parameters include:
- `autosaves` - Rolling autosave schedules
- `controls` - Controller input mappings
- `vice_args` - VICE command line arguments
