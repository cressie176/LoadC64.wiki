## 1. The Problem with Game Identity

There is no authoritative, centralised database for Commodore 64 games. The major community sites — MobyGames, Lemon64, GameBase64, CSDb — each maintain their own catalogues independently, with no shared identifiers between them. The same game may appear under different titles across databases, use different spellings, or be absent from some entirely.

Even within a single database, game identity is ambiguous:

- **Identical titles, different games**: Many titles were reused. "Jet" on one label is a different product from "Jet" on another.
- **Variants of the same game**: A single title may exist as an original release, a cracked version, a trained version with cheats, a cartridge port, a tape release, a disk release, a compilation appearance, and regional variants with different language or copyright screens. These are meaningfully different artefacts.
- **No stable cross-site ID**: A game's identifier on MobyGames has no relationship to its identifier on Lemon64 or GameBase64. Linking them requires manual curation.

Because of this fragmentation, no metadata source can reliably be used as the primary key for a game. The only thing that uniquely and unambiguously identifies a specific game artefact is the ROM itself. Load!64 therefore builds identity upward from the ROM content, using cryptographic hashes as its foundation.

---

## 2. Identity Layers

Load!64 separates game identity into four layers.

```
ROM files
   │  sha-256 each file
   ▼
ROM Hash              one per ROM file
   │  sort + concatenate + sha-256
   ▼
ROMSet ID (rsid)      one per ROM collection
   │  catalogue lookup
   ▼
Load!64 Global ID     one per abstract game in the Load!64 Catalogue

Load!64 Local ID      one per library entry, allocated on import
```

| Identifier        | Scope          | Assigned by       | Purpose                                        |
|-------------------|----------------|-------------------|------------------------------------------------|
| ROM Hash          | ROM file       | Computed locally  | Identify a specific ROM file by content        |
| ROMSet ID (rsid)  | ROM collection | Computed locally  | Identify a specific variant or multi-disk set  |
| Load!64 Global ID | Catalogue      | Load!64 Catalogue | Identify the abstract game across all variants |
| Load!64 Local ID  | Installation   | Allocated locally | Identify a library entry on this machine       |

## 3. ROM Hash

Each ROM file is hashed individually using SHA-256. Identity is derived entirely from file content. A multi-disk game produces one ROM Hash per file.

## 4. ROMSet ID (rsid)

A ROMSet is the exact collection of ROM files required to run a game. The rsid is a deterministic identifier derived from that collection.

### 4.1. Generation

1. Compute sha256 for each ROM file → [hash_1, hash_2, ...]
2. Sort the hashes lexicographically
3. Concatenate the sorted hashes (no separator)
4. Compute sha256 of the result → rsid

Sorting before hashing ensures the result is stable regardless of import order. Two users who import the same disks in different order produce the same rsid.

## 5. Load!64 Global ID

The Load!64 Global ID is a permanent, globally unique identifier for an abstract game in the Load!64 Catalogue. It is assigned and curated by the Load!64 Catalogue — not generated locally.

When a game is imported, Load!64 queries the Load!64 Catalogue using the rsid. If the Load!64 Catalogue recognises the ROMSet, it returns the corresponding Load!64 Global ID. If the rsid is not recognised, the game remains local-only with no Load!64 Global ID.

Because the Load!64 Global ID represents the abstract game rather than a specific ROM variant, many ROMSets may map to the same Load!64 Global ID:

```
rsid for NTSC release   ─┐
rsid for PAL release    ─┼──►  Load!64 Global ID
rsid for trained crack  ─┘
```

An rsid maps to at most one Load!64 Global ID.

### 5.1. Third-Party IDs

The Load!64 Catalogue associates each Load!64 Global ID with identifiers from third-party databases. These are used to facilitate importing metadata and media from external sources. Third-party IDs are optional. Not every game will have an entry in every database.

## 6. Load!64 Local ID

The rsid is a 64-character hex string — precise and stable, but unwieldy for day-to-day use. The Load!64 Local ID is a positive integer allocated on import, incrementing with each new game added to the library. It has no meaning outside the local machine.

## 7. Folder Naming

Game folders are named by combining the slug (derived from `sort_title`) with the first 8 characters of the rsid, separated by `--`:

```
<slug>--<short-rsid>/
```

For example:

```
last-ninja-the-1987--a3f9c2d1/
```

The short rsid provides sufficient uniqueness for a personal library while remaining readable. It is content-derived, so it is stable across machines for the same ROM collection.

The folder path (relative to the games directory) is stored in the database. Load!64 uses this stored path to locate game assets. The folder name itself has no special meaning to Load!64 after import — it is not parsed or validated at runtime.

## 8. Folder Re-association

If Load!64 cannot find a game's folder at the stored path — because the user renamed or moved it — it falls back to a ROM-based recovery:

1. Scan the games directory for folders containing a `roms/` subdirectory.
2. For each candidate folder, compute the rsid from its ROM files.
3. Match the computed rsid against known rsids in the database.
4. If a match is found, update the stored `folder_path` for that game.

If the user renames a folder and also replaces or removes the ROM files, no match is possible and Load!64 treats the folder as a new game on next import.
