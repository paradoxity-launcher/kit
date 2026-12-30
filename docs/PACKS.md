# The pack format

A `.paradox` file is a read-only file system that a game can use without unpacking it, on storage that may be slow, and that can be updated piece by piece.

## In one picture

```
┌──────────┬────────────┬─────────────────────────┬─────┬─────────────┬──────────┬───────────┬───────────┐
│ header   │ dictionary │ chunks, one after       │ art │ chunk table │ manifest │ QuickMeta │ signature │
│ 80 bytes │            │ another                 │     │ 52 each     │ JSON     │ JSON      │ 104 bytes │
└──────────┴────────────┴─────────────────────────┴─────┴─────────────┴──────────┴───────────┴───────────┘
```

Every file is cut into chunks (128 KB unless you say otherwise). A chunk that occurs twice is stored once. A chunk is kept compressed only when that saves enough, because plain bytes are read at the full speed of the storage. The dictionary is trained on the pack's own small files.

All numbers are little-endian.

## Header

| At | Size | |
|---|---|---|
| 0 | 8 | `PARADOX\0`. Older packs: `GPACK01\0` |
| 8 | 2 | Layout: 1, or 2 when files are runs of one block store (data made from a disc) |
| 10 | 1 | How hard it was packed: 0 lossless, 1 handheld, 2 ultra |
| 11 | 1 | Bits: 1 has a dictionary, 2 the manifest is compressed, 4 equal chunks are stored once, 8 media was made smaller |
| 12 | 4 | Size of a chunk |
| 16 | 8 + 4 | Dictionary: where, how long |
| 28 | 4 | How many chunks |
| 32 | 8 | Chunk table: where |
| 40 | 8 + 4 + 4 | Manifest: where, how long, how long unpacked |
| 56 | 8 + 4 | QuickMeta: where, how long |
| 68 | 8 | Bytes of all files together |
| 76 | 4 | CRC-32 of the 76 bytes before |

A reader refuses a layout it doesn't know. New things therefore go into the two JSON parts, where unknown fields are ignored.

## Chunk table

| At | Size | |
|---|---|---|
| 0 | 8 | Where it lies |
| 8 | 4 | Bytes in the pack |
| 12 | 4 | Bytes unpacked |
| 16 | 1 | 0 plain, 1 Zstandard, 2 Zstandard with the dictionary |
| 17 | 3 | Zero |
| 20 | 32 | BLAKE3 of the unpacked bytes |

## Manifest

What `port.json` says, and all files: path with `/`, size, and the numbers of its chunks in order. In layout 2 a file is a list of runs (`at`, `len`) in one long store of blocks, because a disc repeats itself in steps of 2 KB.

## QuickMeta

Plain JSON near the end: title, version, settings, achievements, and where the art lies. A launcher reads the header and this part, and knows a pack after two short reads. Pictures are stored as they are, so they are read just as fast.

`content_hash` names a build: BLAKE3 over the paths, sizes and chunk hashes of all files. A mod says for which build it was made.

## Signature

The last 104 bytes: `PDXSIGN1`, the hash of the art, and an ECDSA P-256 signature over the header, dictionary, chunk table, manifest, QuickMeta and that hash. The chunk table holds the hash of every chunk, so checking a pack of any size takes milliseconds, and each chunk is compared when it is read. Readers that know no signatures stop at the end of the QuickMeta and never see it.

Any change of the art or the QuickMeta drops the signature, so sign last.

## Kinds

| `kind` | |
|---|---|
| `game` | The base. Older packs name no kind and are games |
| `mod` | Files laid over a game, and paths it takes away |
| `glyphs` | Pictures of the buttons for one kind of controller |
| `data` | Made on the player's device from their disc or copy. Lies below every mod |
| `look` | How the launcher looks while this game is in front |

Lookups go from the top layer down: what the game wrote, mods, the pack, its data.

## Trying it

```powershell
paradox pack my_game -o my_game.paradox
paradox inspect my_game.paradox
paradox verify my_game.paradox      # reads every chunk
paradox bench my_game.paradox       # how fast a game can read it
```

The code is `paradox/paradox-core/src`: `format.rs` for everything on this page, `vfs.rs` for reading, `packer.rs` for writing, `trust.rs` for signatures.
