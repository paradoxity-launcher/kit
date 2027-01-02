# Bringing a game

A game for the launcher is a native Android library and a folder with its data, packed into one `.paradox` file. The launcher draws the menu around it, brings controllers, saves, settings, achievements and friends, and keeps it up to date. The game brings itself.

**Whose files?** Only what you may hand on goes into a pack. When a game needs files of the original, the player brings their own copy: a disc (`requires_disc`) or a folder on their PC (`requires_copy`). The launcher or the packer makes the data out of it, on the player's own device.

## 1. The way

1. **Build the library** for `arm64-v8a`, Android 9 (API 28) or newer. It exports the entry function, and `paradox_port_bind` to get the launcher's functions. `sample-port/demo_game.cpp` is a whole game in one file.
2. **Open files under `/game`** as if the pack were unpacked there. The usual calls work, also from libraries you didn't write.
3. **Call `report_frame`** after every picture that was shown. This is the one thing that has to be there.
4. **Write `port.json`:** what the game is, and what of it can be changed.
5. **Dress it:** [SKINS.md](SKINS.md). Without a look of its own it wears the launcher's.
6. **Design its touch buttons,** for this game and no other: [INPUT.md](INPUT.md). Without them a finger can only open the menu.
7. **Pack it and try it** on a real device.

## 2. Everything in `port.json`

It lies in the root of the game's folder. Unknown fields are ignored, so new ones never break an old launcher.

**Needed**

| Field | |
|---|---|
| `id` | Small letters, digits, `_`. **Never changes:** saves, settings, achievements and updates hang on it |
| `title` | The name as players know it |
| `entry_lib` | The library in the pack, always in `lib/arm64-v8a/` and ending in `.so`. Without it: `lib/arm64-v8a/libgame.so` |
| `entry_symbol` | The function that starts the game, `int name(int argc, char** argv)`. Without it: `SDL_main` |

**What players see**

| Field | |
|---|---|
| `version` | What players see. Raise it with every release |
| `synopsis` | One or two sentences |
| `developer`, `release_year` | Under Info |
| `engine`, `graphics_api` | One line under Info |
| `art` | Files beside `port.json`, always as a short path: `cover`, `fanart` (wide, no text), `logo` (transparent), `trailer` (mp4; the launcher shows none since 2026-12-30, so leave it out), `touch` (sheet for `touch_skin`). At most 32 MB each |
| `group`, `variant` | Versions of one game share a `group` and one cover. `variant` is this one's name |
| `native_width`, `native_height` | The size the game draws in, when it always draws the same. Left out: it fills any screen |

**What it can do**

| Field | |
|---|---|
| `settings` | A list. Each has `key`, `label`, `desc`, `group`, `default`, `options` (`value`, `label`, `text`, `impact`), and if it fits `section`, `note`, `number`, `live`. All of it in [SETTINGS.md](SETTINGS.md). **With one or more of them the menu over the game opens with L1, R1, Select and Start together,** no longer with Select and Start alone: the launcher then takes it that the game has a settings page of its own there |
| `tuning` | `presets`, best first: `id`, `label`, `min_gpu`, `min_cpu`, `settings` (key and value). The launcher takes the first one the phone is strong enough for. 100 is an Adreno 650, and one fast core of a Snapdragon 865. The last one needs 0. The game can ask for the name of the chosen one: `get_setting("preset")` |
| `multiplayer` | `max_players`, `modes` with `local`, `online`. Only what really works. `live`: the running game goes over to a friend and comes back by itself |
| `achievements` | A list, at most 500: `id` (never changes), `title`, `text`, `points`, `hidden`, `icon`. Icons there are: cup, flag, coin, crown, clock, star, sword, shield, skull, heart, key, lock |
| `touch_skin` | Where each button's picture is on the `touch` sheet |
| `requires_disc` | The disc the player has to bring: `id`, `title`, `dol_sha256`, `prefix` (folder in the pack), `bytes` (room it needs). Made for Wii discs (ISO, RVZ, WBFS, CISO). `platform` is for people, nothing reads it |
| `remove` | Files or folders (`data/old/`) of the player's own data that this version leaves out or brings itself. Has the pack a file of that name, it is used instead. So an update changes the game's data without a new disc or copy. From launcher 0.3.3 on |
| `requires_copy` | The game is made of the player's own copy on a PC: `list` (a file in the pack), `of` (its hash), `title`, `bytes`, `page`, `follows` (earlier versions that the launcher renews by itself). A tool writes it, see "A game made of the player's own copy" |
| `skin` | The folder in the pack that holds the look of the launcher's menu for this game (a `skin.json` and its files). Only with art that is ours. Every other game brings a partial one, with its colours and button signs: [SKINS.md](SKINS.md) |
| `makes_skin` | `true`: the port makes the rest of that look itself, on the device, out of the player's own copy. It then exports `paradox_port_skin`, see section 3. **Every game whose art isn't ours needs it,** or players see a plain page |
| `cloud` | What of its saves goes to the cloud and into the automatic backups. Without this field: everything. `"off"`: nothing, because even packed it is more than 8 MB. Then the launcher shows no cloud and offers a file instead. `"instance/cloud"`: only this folder inside its saves, for a game that makes small copies of big worlds there. Or, in full: `{"folder": "instance/cloud", "each": "worlds", "card": "world.json", "note": "Worlds you make from now on go to the cloud. Older ones stay on this device."}`. `"off": true` in there: nothing goes to the cloud, and the automatic backups on the device still hold only this folder, not the big worlds. `each`: in this folder every folder is a save by itself, so two devices are joined world by world. `card`: the file in each of them with its `name`, for the question which one counts. `note`: one sentence for the player. The game puts a finished copy there when somebody leaves a world, and looks there at its start, before anybody can open one. It is told `cloud_saves` (true or false) with its settings. |
| `credits` | For a game made of mods: `{"folder", "one", "many", "why"}`. The Mods page then names everyone who made one, see below |
| `needs` | `{"memory_gb": 12, "room_mb": 2600, "less_memory": true}`. `less_memory`: after the memory ran out, the launcher gives the game the value `memory_ends` (1, later 2), and the game uses less by itself. Choose how much you use by the device's real memory, **never by how strong its chip is**: a preset for strong phones must not hold anything you never tried. You don't need such a phone for it: choose the preset by hand on the device you have, it must at least start. `memory_gb`: the smallest device the game was made for. On a smaller one the player is told once that it may close by itself, and can play anyway. `room_mb`: what the game unpacks on the device. Without that room it doesn't start, and says how much is missing |
| `touch_accent` | The game's own colour, `#RRGGBB`. While the launcher has no picture of the game, its page and its cover get light in it, also in the games list before the download. The name is from when it coloured the launcher's own touch pad |
| `start_seconds` | How long the very first start takes, when it is much longer than ten seconds. Only for the bar: after that the launcher knows how long it takes on this device |

**The original's files are not on such a disc?** Then the player's own copy on a PC is the source: `requires_copy`, see "A game made of the player's own copy". Other people's files never go into our pack.

**Kept in the pack, but the launcher does nothing with it today:** `recommended_driver`, `min_sdk`, `controls`, `art.icon`, `tuning.benchmark`, and `touch_actions`, which dressed the launcher's own touch pad until it went. Don't rely on them.

**A game made of mods**

- `folder` holds `list.json` and one small picture per mod: `{"v": 1, "things": [{"id", "name", "by", "version", "link", "license", "pic"}]}`. `why` is the one sentence that says why nothing can be turned off.
- Never write that list by hand: `paradox-packer credits <folder of the modpack> <out> [--fetch]` reads it out of the mods and of CurseForge's own list. `--fetch` gets the pictures that are missing from CurseForge.
  It also names every mod without a maker, so that somebody looks it up.
- The page of a mod is the one at CurseForge, because its maker earns something there.
- Names may be in a public pack. The pictures belong to the mods, so they come out of the player's own copy (the data pack has `credits` too, and wins).
- Code: `credits/CreditStore`, `places/CreditWall`, test `whoMadeAModpack`. With `PARADOX_CREDITS=<folder>` it draws a real list.

**What a game unpacks** goes into the folder it gets as `execCacheDir` (`Unpacked`, in the app's own files). It stays through updates of the launcher, shows its size under Storage where the player can clear it, and goes with the game. Links in there that lead to the saves are never followed. The saves themselves never belong there.

**`PARADOX_LOGS=1`** is in the environment when the player turned on Save game logs. Then a game may write more, for example how even it runs. Without it a game writes nothing that costs time.

**What the packer doesn't know doesn't come into the pack,** and then it says `NOT IN IT` with the word: a typing mistake, or a tool that is too old.

**Names that do more:** a setting called Resolution, Frame rate or Picture shape takes the place of the launcher's own row, so that there are never two. The other known names get our short
text and their right place. The list is `WORDS` in `settings/PlainWords.kt`.

## 3. What the game can ask for

The header is `native-host/include/paradox_port.h`. The game exports `paradox_port_bind` and gets a table of functions, before its entry function runs. **Only `report_frame` is a must,** the rest is there to be used when it helps. The table only grows at the
end: look at `sdk_version` before using something newer.

| For | Use | Since |
|---|---|---|
| **Counting pictures: a must** | `report_frame` after each picture that was shown. The launcher's start screen lies over the game until the first one. A game that ends without any counts as failed, and its settings go back to the last ones that worked. FPS and measured costs come from it too | always |
| Files | Nothing at all: open them under `/game` as on a PC. Faster and without detours: `vfs_open`, `vfs_pread` and the others | always |
| Saves | Write under `/game`, or into `cow_save_dir` | always |
| Settings | `get_tweak(key, default)`. More, such as `locale`, `fps_cap`, `touch_in_use`, `preset`: `get_setting`. How strong the phone is (`device.gpu_score`, `device.cpu_score`) can't be asked by name yet, only read out of the whole text: `get_setting("launch_config")` | always, 3 |
| The window, controllers | `get_native_window`, `poll_gamepad(player)`. Buttons by their place, never by their letter | always |
| Achievements | `unlock_achievement(id, title, points)`. Calling it twice does no harm | always |
| The end | `request_exit`. Save before it | always |
| **It can't start** | Log why with `log(6, ...)`, then return something other than 0 before the first picture. The player reads "could not start" and can send a report with your last error in it. Begin it with "Not started: " and they read your sentence itself (what follows on a second line stands small below it: the exact cause, for whoever helps), so write it for them: "Not started: there is no room left. Free some storage and start it again". The launcher writes your last error down the moment you log it, so it stays even when your process is gone right after. Pass on what a part of yours says when it refuses (a Java or a library that ends the whole process), and take its signal handlers off when it did not start: a game once ended on every strong phone, and all anybody could read was "exit 134". "Not started: there is too little free memory" counts as an end for lack of memory (`memory_ends`) | always, read since launcher 0.3.3 |
| Its own crash files | `hs_err*.log`, `crash-*.txt` and `latest.log` near the top of its save folder, of the folder it unpacks into, or in `<its id>/logs` beside its pack go into the player's report by themselves | launcher 0.3.3 |
| The graphics driver the player picked | `vk_get_instance_proc_addr` | 4 |
| Its own touch buttons: a must for players | `set_touch_layout` with every new screen of the game | 5 |
| Keyboard, live settings, pause, button pictures and names, steady speed | [INPUT.md](INPUT.md), "What a game can ask the launcher for" | 6 |
| Two players on two devices | `paradox_together.h`. The game must do exactly the same when it gets the same presses | 7 |
| **Dying in a game with others** | It never ends the session, and nobody is sent home. Who dies watches the others and comes back by the game's own rule. If the game has none, they stand beside the others again after a few seconds, at the latest at the next checkpoint. `net_report` says `together` all the time, and `"screen": "page"` while everybody has fallen and the only way is on. The launcher then writes nothing over the game | 7 |
| **The look of its page:** a must when the art isn't ours | Export `int32_t paradox_port_skin(const char* folder, void (*percent)(int32_t))`, found by name, and say `"makes_skin": true`. The launcher calls it once for each version of the game, after `paradox_port_bind`, without a window and never while somebody plays. Read under `/game`, write a finished look into `folder`, `skin.json` last, and return 0. Anything else: the page stays plain, and the log says so. [SKINS.md](SKINS.md) | by name |
| The fingers themselves, to look around, tap things in the picture or make gestures | `"touch": true` in `set_touch_layout`, then `next_touch` once per frame. [INPUT.md](INPUT.md), "The whole screen" | 8 |
| A long load: the start behind its own loading pages, or opening a world | `report_loading(1, -1, "Opening your world")` when it begins, `report_loading(0, -1, "")` when the first moving picture is there, also when an error page comes instead. Before the first frame for the start. The launcher shows the game's picture and a bar meanwhile, and nothing is pressed by accident. A world that is loading should wait for its player | 9 |

## 4. Files beside a pack

They win over what is inside, so nothing has to be packed again. Official pictures belong here, on the owner's own device, never into a pack.

| File | |
|---|---|
| `<pack>.jpg` or `.png` | Cover |
| `<pack>_fanart.jpg` | Wide picture |
| `<pack>_logo.png` | Logo |
| `<id>.data.paradox` | What the launcher made from the player's disc, or Paradox Packer from their copy on a PC |
| `<pack>.progress.json` | How much is decompiled, for developers |
| `mods/` | Mods and packs with button pictures. A mod shows only in the game its `target_game` names, one without that only where the player put it |

## 5. Pack it, try it

```powershell
# the folder holds port.json, art\ and lib\arm64-v8a\
paradox\target\release\paradox.exe pack .\my_game -o my_game.paradox
paradox\target\release\paradox.exe verify my_game.paradox
paradox\target\release\paradox.exe inspect my_game.paradox      # what the launcher will read

adb push my_game.paradox /sdcard/ParadoxGames/
adb logcat -s ParadoxPort ParadoxVfs                            # what it says while starting
```

Then Settings > Library > Rescan. A debug build of the launcher starts everything, a release build only signed packs.

| Try | Look for |
|---|---|
| First start on a clean install | A picture, sound, a preset that fits the phone |
| Play, save, leave, start again | The save is there |
| Menu over the game, for a minute | The game stands still and goes on afterwards |
| Screen off and on, another app, a call | It comes back, with sound |
| Controller, then finger, then controller | Tips and buttons change at once |
| Second controller, Start | They are in the game, without a menu |
| Every setting, one after the other | You can see or measure the difference. Otherwise it goes |
| 20 minutes on a weak phone | No crash, no slow fall in speed |
| 4:3, 16:9, 21:9 | Nothing important is cut |
| The new version over the old one | Saves, settings and achievements are still there |

`sample-port/` has small ports that check the launcher's side of this: files, picture, reading speed, a crash. Its `virtual_pad.py` is a controller for those who have none.

## 6. A game made of the player's own copy

For a game whose files you may not hand out and that are on no disc, such as a big modpack. The player has it on their PC. They start the packer from this project, it finds their copy, compares it, and makes one file for the phone. Your pack only holds what is yours, and the list of what else belongs to it.

1. Finish the port as one folder that runs, with everything in it.
2. Write a recipe, `paradox/paradox-packer/recipes/<game>.json`:

| Field | |
|---|---|
| `ours` | What you made or may hand out. Only this gets into your pack |
| `from` | Where the other files lie in the player's copy: `to` (start of the path in the pack), `folder` (`instance`: the modpack, `install`: the game it is for), `at` |
| `assets` | The original's pictures, sounds and languages. The player's own index says which files belong to it |
| `free` | Settings, which differ from player to player. Never anything that runs: jar, zip, js and the like are refused, whatever stands here |
| `edits` | Settings that have to be different on a phone. The packer changes them in the copy it makes, never in the player's folder |
| `optional` | Folders in which a listed file may be missing |
| `leave` | Made while playing, nobody needs it |
| `contents` | The game wants a list of all its files (path, size, Blake3): where the packer puts it |
| `port` | Fields for the pack's `port.json` that the finished folder doesn't have yet |
| `credits` | The entry `credits` for `port.json`. It is only written when `make` gets a folder with the names |

3. `paradox-packer make <recipe> <finished folder> <a copy> <out>` splits it. **A file that is neither yours nor in the copy stops it.** That is on purpose: find out what it is, and never add it to `ours` to get rid of the message.
4. `paradox pack <out> -o <game>.paradox` is the pack for players.
5. `paradox-packer pack <out>/needs.json <a copy> <id>.data.paradox`, then `paradox-packer check <game>.paradox <id>.data.paradox`. Both have to succeed.
6. Copy `<out>/needs.json` to `paradox/paradox-packer/lists/<id>.json` and build the packer again. It knows the games in that folder.

The launcher compares every file of a copy with the list before it takes it (`paradox-core/src/needs.rs`). After that the copy is known by one hash. A file that isn't on the list never runs, and libraries for the phone's processor always come from your pack.
