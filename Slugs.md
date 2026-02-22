## Slugs

Slugs are stable, human-readable identifiers used throughout Load!64 for filenames and directory names. They are derived from human-readable names (like game titles or profile names) by applying normalization rules.

### Uniqueness Requirements

Slug uniqueness requirements vary by context:

- **Must be unique**: Controller families and profiles require globally unique slugs within their respective directories.
- **Combined with ID**: Games and controllers combine slugs with unique IDs (e.g., `atic-atac--54321`) to ensure uniqueness while maintaining readability.

### Slug Formation Rules

Valid slugs must conform to the following rules:

- Lowercase ASCII letters (a-z)
- Digits (0-9)
- Hyphen character (-) as a word separator
- Must not begin or end with a hyphen
- Must not contain consecutive hyphens

### Derivation Process

Slugs are typically derived from source text (e.g., game titles) by:

1. Converting to lowercase
2. Replacing spaces and special characters with hyphens
3. Removing any characters not in the allowed set
4. Collapsing consecutive hyphens into a single hyphen
5. Trimming leading and trailing hyphens

#### Examples

| Source Text              | Slug                     |
|--------------------------|--------------------------|
| "Atic Atac"              | `atic-atac`              |
| "The Eidolon"            | `the-eidolon`            |
| "Kung-Fu Master"         | `kung-fu-master`         |
| "Boulder Dash II"        | `boulder-dash-ii`        |
| "Q*bert"                 | `qbert`                  |
