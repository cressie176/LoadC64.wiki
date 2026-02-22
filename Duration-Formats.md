## Duration Formats

Load!64 uses human-readable duration strings for time-based configuration parameters such as autosave frequency and retention.

### Format

Duration strings consist of one or more number-unit pairs where:
- Numbers can be integers or decimals
- Units are standard abbreviations (e.g., `s`, `m`, `h`, `d`)
- Multiple units can be combined (e.g., `1h30m`)

### Examples

| Duration String | Meaning                    |
|-----------------|----------------------------|
| `10s`           | 10 seconds                 |
| `5m`            | 5 minutes                  |
| `1h`            | 1 hour                     |
| `2d`            | 2 days                     |
| `1h30m`         | 1 hour and 30 minutes      |
| `2m30s`         | 2 minutes and 30 seconds   |

### Implementation

Load!64 uses a standard duration parsing library for handling these formats. The library determines:
- Supported units and their abbreviations
- Validation rules and error messages
- Parsing behavior for combined durations

Refer to the library's documentation for comprehensive format specifications and validation details.
