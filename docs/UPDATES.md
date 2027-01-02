# A list of updates

Players get games and new versions from a signed list: a folder of files on any web space. No server program, no database, no account. This page is for whoever runs such a list, or wants one of their own.

## How it works

- **Your side:** you keep a feed folder, a static website you upload anywhere. It holds:
  - `feed.json`: the catalog of games, builds, sizes and hashes, signed with your private key;
  - `games/<id>/<build>.paradox`: the current pack of each game;
  - `games/<id>/<build>.pidx`: that pack's piece index, kept for older builds too;
  - `launcher/<package>/<build>.apk` and `.pidx`: the launcher's own APK and its piece indexes.
- **The launcher's side:**
  1. It downloads `feed.json` and checks the signature against the public key built into the APK.
  2. It refuses a catalog older than the newest one it has already seen, so a host can't roll players back to an old build.
  3. It compares each game's build with the pack the player has.
- **The download:**
  1. The new pack is split into pieces at its own boundaries (each chunk, the dictionary, the tables), and no piece is larger than 4 MiB.
  2. Pieces the player already holds are copied from their current pack.
  3. Missing pieces are fetched as HTTP range requests over 6 parallel connections, spread across the feed's mirrors. Each piece is checked against its SHA-256 before it is written.
  4. The finished file is checked against the whole-pack SHA-256, then replaces the old pack in one rename. Until then, the old build stays playable.
- **Interruptions:** a download can stop at any time (A to pause, app closed, no network). The next start resumes from the pieces already written.

Measured on a real game: a 2.68 GB pack, rebuilt with a new library and packed with `--base`. 22,081 of 22,399 chunks were unchanged. **The update is 12.9 MB in 2 range requests (0.5% of a full download).**

## Once

```powershell
# 1. A publisher key pair. Keep publisher.key offline and backed up: a lost key means shipping a launcher with a new one.
.\target\release\paradox.exe feed keygen -o C:\keys\publisher.key
#    prints the key id and the line to paste: paradox.feed.key=MFkw...

# 2. An empty feed folder. --mirror adds extra base URLs that serve the same files (repeat it).
.\target\release\paradox.exe feed init --site C:\feed --key C:\keys\publisher.key
```

Then put the feed address and the public key into `android-app/local.properties`. That file is not part of the source, and `-Pparadox.feed.url=...` or `PARADOX_FEED_URL` / `PARADOX_FEED_KEY` work too:

```properties
paradox.feed.url=https://your-host.example/
paradox.feed.key=MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAE...
```

Build the APK with `.\build_apk.ps1 -Release` and ship it. A launcher built without these lines shows Update source: None and makes no network requests.

## With every release

```powershell
# 1. Pack the new build against the one players have now. Unchanged chunks are copied byte for byte
#    and the dictionary is reused, so only what you changed is new.
.\target\release\paradox.exe pack .\my_port -o my_port-1.1.paradox --base my_port-1.0.paradox

# 2. Optional: see what players will download.
.\target\release\paradox.exe feed diff my_port-1.0.paradox my_port-1.1.paradox

# 3. Add it to the feed. This also runs the privacy check (below).
.\target\release\paradox.exe feed publish my_port-1.1.paradox --site C:\feed --key C:\keys\publisher.key --notes "Fixes the boss fight crash"

# 4. Upload. New files first and feed.json last, so no player ever sees a catalog that names a file
#    the host doesn't have yet. For example with rclone:
rclone copy C:\feed remote:bucket --exclude feed.json
rclone copy C:\feed\feed.json remote:bucket

# 5. Check the live feed: signature, listing, and that every base URL serves ranges.
.\target\release\paradox.exe feed show https://your-host.example/ --pubkey C:\keys\publisher.pub
```

Keeping updates small:
- Always pack with `--base` set to the build players have now. The copy in your feed folder (`games/<id>/<build>.paradox`) works, and so does the output file itself when you repack in place.
- Keep the same `--chunk-kb`. Packing refuses a base with another chunk size, because no chunk would match.
- Don't pass `--retrain-dict` unless the data changed a lot. A new dictionary changes every compressed chunk that uses it.
- A code-only change (a new `.so`) downloads just that library's chunks plus the tables.

`publish` keeps the previous pack (`--keep-packs 1`) so players already downloading it can finish, and keeps every older `.pidx`. A player several builds behind still downloads only the pieces they lack. `feed remove <id>` takes a game off the feed.

`paradox feed update <url> --pubkey <.pub> --game <id> --installed <old.paradox> -o new.paradox` updates a pack on the PC the same way the launcher does. Use it to test a feed before you announce it.

## When one place goes, the rest goes on

Everything can lie in one folder. For a release it shouldn't: a complaint about one game, a locked account or a host that closes would take everything with it. So the list, the launcher and every game can be separate projects.

- **A game has a folder and an address of its own,** and the launcher's file can have one too (`publish-apk --home ... --at ...`). The first time:
  ```powershell
  paradox feed publish coin_run.paradox --site C:\feed --key C:\keys\publisher.key --home C:\feeds\coin-run --at https://name.github.io/coin-run/
  ```
  Its files go to `C:\feeds\coin-run`, and the signed list in `C:\feed` names the address (`at`, up to four for copies of the same folder). Later builds need `--home` only. `publish` refuses to put them into the wrong folder. Upload the game's folder first, then the list.
  - **Releases of a project on GitHub** work too, and are better for big files: almost 2 GB each, and no limit on what players load. `--at "https://github.com/name/coin-run/releases/download/{version}/"`: `{version}` becomes the version in `port.json`, all files lie side by side, and every version needs `--at` again, because it is a release of its own. Upload the pack, its `.pidx`, its pictures, and the `.pidx` of the last few builds, so that nobody has to read through their own file first. The launcher asks for the address behind such a file once and keeps it, so pieces come as fast as from anywhere else.
  - If that project goes, only this game can't be downloaded. Who has it goes on playing, and the list and every other game stay where they are.
  - A new home for it: publish again with another `--at`. Launchers read it from the next list.
- **The list has more than one address.** `paradox.feed.url` takes several with a space between them: `https://name.github.io/updates/ https://somewhere-else.example/`. The first one that answers with a signed list that isn't older than one seen before counts. Without that, the next one is asked, and then the mirrors that the last good list named.
  - So a move needs no new launcher: name the new address with `feed init --mirror`, wait until players have seen that list, then take the old one offline.
  - The first address names the feed. Keep it first, also when it is gone: the number of the newest list seen is remembered under it.
  - A second address helps only if it is another company's. Two projects of one account are locked together.
- Splitting keeps trouble in one place. It doesn't make a file allowed that isn't: no foreign game files, anywhere.

## Fast downloads

- Host the folder on object storage behind a CDN, for example Cloudflare R2 or Backblaze B2 behind a CDN. Check the host's terms and egress pricing. The launcher needs plain HTTPS GETs with `Range` support, and `feed show <url>` checks that.
- Set long caching on packs and short caching on the catalog:
  - `games/**`: `Cache-Control: public, max-age=31536000, immutable`. File names are build hashes, so a file never changes.
  - `feed.json`: `Cache-Control: max-age=60`, so a new release is seen within a minute.
- Add mirrors with `feed init --mirror <url>`. The launcher spreads pieces over all base URLs and retries a failed piece on another. An address that fails twice in a row is passed over while another one works. Pieces are hash-checked, so a mirror doesn't need to be trusted.
- Updates need room for the new pack plus 64 MB while downloading. The old pack is removed only when the new one is complete.

## Formats

- **`feed.json`:** `{ "format": "paradox-feed-1", "key": "<key id>", "catalog": "<base64 JSON>", "sig": "<base64 DER ECDSA P-256 / SHA-256 over the catalog bytes>" }`. The catalog holds:
  - `serial`, which goes up by one per publish;
  - `mirrors`;
  - one entry per game: `id`, `kind`, `title`, `version`, `build`, `size`, `sha256`, `pack`, `index`, `index_size`, `index_sha256`, `notes`, `target_game`, and `updates_from`, which maps each older build to its download size;
  - `at`, for a game whose files don't lie beside the list: the base addresses, each ending in `/`. `pack`, `index` and `art` are read from there;
  - `disc` (the id of the disc a player brings) and `copy` (what they bring from a PC), out of the pack's `requires_disc` and `requires_copy`. Launchers say it before the download. Older ones ignore both;
  - `copy_from`: earlier versions of that copy which a launcher renews by itself, and how many bytes it loads from the makers for that;
  - `history` with the notes of older versions, so that someone who missed several sees all of them. Older launchers ignore it;
  - the launcher's entry: `kind` is `launcher`, `id` is the package name, `build` is the APK's SHA-256, plus `version_code` (Android's versionCode) and `signers` (SHA-256 of each signing certificate). Launchers without launcher updates ignore it.
- **`.pidx`:** the magic `PXIDX01\0` plus a gzip body. The body holds the pack size, the whole-pack SHA-256, and for each piece its length and the first 16 bytes of its SHA-256.
  - Pieces are cut at the pack's own region boundaries: header, dictionary, each chunk, art blobs, chunk table, manifest, QuickMeta.
  - An APK (any zip) is cut at each entry's local header and data, the central directory and the end record. The APK signing block ends up as its own piece.
  - Any region over 4 MiB is split into 4 MiB steps.
  - The launcher cuts the pack it already has the same way, so equal pieces are found by hash.
