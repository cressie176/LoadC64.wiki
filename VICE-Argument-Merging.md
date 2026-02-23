## Overview

VICE arguments are merged from multiple configuration sources with a well-defined priority order. This allows defaults to be specified at general levels (controller families, default profile) while permitting overrides at more specific levels (game-specific launch.toml).

## Priority Order

VICE arguments are merged with the following priority (highest first):

1. The game's `launch.toml`
2. Referenced profiles
3. The `default` profile
4. The controller configuration
5. The controller family configuration

Arguments from higher priority sources override those from lower priority sources.

## Removal Tokens

A token beginning with `!` removes previously accumulated arguments matching that option name.

The option name is defined as the substring following the leading `-` or `+` up to `=` or end of token.

### Examples

```toml
vice_args = [
  "-autostart-warp",     # Add argument
  "+confirmonexit",      # Add argument
  "!maximized"           # Remove any previously accumulated -maximized or +maximized arguments
]
```

If a controller family defines `-maximized`, a game's launch.toml can remove it using `!maximized`.

## Use Cases

### Site-wide Defaults

Define common VICE arguments in the `default` profile that apply to all games:

```toml
# profiles/default.toml
vice_args = [
  "-autostart-warp",
  "+confirmonexit"
]
```

### Controller-specific Settings

Configure joystick thresholds and fuzz values for specific controller families:

```toml
# controller-families/logitech.toml
vice_args = [
  "-joythreshold 15000",
  "-joyfuzz 5000"
]
```

### Game-specific Overrides

Override or remove specific arguments for individual games:

```toml
# games/atic-atac--28373/launch.toml
vice_args = [
  "!autostart-warp",     # Disable warp for this game
  "-sound"               # Enable sound
]
```

## Related Documentation

- [Launch Configuration File](Launch-Configuration-File#2-parameters) - vice_args parameter
- [Controller Families](Controller-Families#2-parameters) - vice_args parameter
- [Controllers](Controllers#2-parameters) - vice_args parameter
- [Profiles](Profiles#4-parameters) - vice_args parameter
