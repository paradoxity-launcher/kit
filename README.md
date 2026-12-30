<p align="center"><img src="art/banner.svg" alt="Paradoxity Kit" width="820"></p>

<p align="center"><b>Anyone can bring a port to the launcher. Here are the guide, the header, the tools and a sample game.</b></p>

You have a game that runs as a native Android library. With this kit it becomes one file that the [launcher](https://github.com/paradoxity-launcher/launcher) shows, starts, updates and dresses in its own look. You keep your engine and your code. The launcher brings controllers, touch, saves, settings, achievements, graphics drivers, updates and friends.

## Five minutes

```powershell
git clone https://github.com/paradoxity-launcher/kit; cd kit
powershell -ExecutionPolicy Bypass -File tools\pack_sample.ps1 -Out coin_run.paradox
adb push coin_run.paradox /sdcard/ParadoxGames/
```

That builds and packs **Coin Run**, a whole game in one C++ file ([sample-port/demo_game.cpp](sample-port/demo_game.cpp)), with settings, touch buttons, saves, achievements, music and playing together. Change it, pack it again, see what happens. A debug build of the launcher starts it without a signature.

What you need: Rust with `aarch64-linux-android`, the Android NDK, CMake, Ninja.

## The way to your own

| | |
|---|---|
| **[Bringing a game](docs/GAME.md)** | `port.json`, the functions a game can call, packing, and what to try before players get it |
| **[Settings](docs/SETTINGS.md)** | What of your game can be changed, and how to say it so that people understand |
| **[Buttons, touch and typing](docs/INPUT.md)** | Touch buttons made for your game, and tips with the right signs |
| **[Dressing it](docs/SKINS.md)** | The launcher in the look of your game: pictures, letters, sounds, signs |
| **[Updates](docs/UPDATES.md)** | A signed list on any web space. Players load only what changed |
| **[The pack format](docs/PACKS.md)** | What is inside a `.paradox` file, byte by byte |

## The smallest game there is

```cpp
#include "paradox_port.h"

static const ParadoxHostApi* launcher;

extern "C" __attribute__((visibility("default"))) void paradox_port_bind(const ParadoxHostApi* api) { launcher = api; }

extern "C" __attribute__((visibility("default"))) int SDL_main(int, char**) {
    while (running()) {
        draw();
        launcher->report_frame();   // the launcher's start screen goes when the first picture is there
    }
    return 0;
}
```

## What is in here

| Folder | |
|---|---|
| `native-host/include` | The SDK: one header, no library to link |
| `sample-port` | Coin Run, and small ports that each test one thing |
| `paradox/paradox-cli` | `paradox`: pack, check, sign, compare, publish |
| `paradox/paradox-packer` | For games made of the player's own copy: a small program that makes one file out of it |
| `paradox/paradox-core` | The format itself, as a Rust library |
| `tools/skin` | Making and checking a look |

## Rules

- **Only what you may hand on goes into a pack.** No files of the original. The player brings their own copy.
- **`port.json` and the SDK only grow.** Your game from today runs in the launcher of tomorrow.
- **Players' launchers only start signed packs.** For your own tests use a debug build. When it runs, [show it to us](https://github.com/paradoxity-launcher/kit/issues/new?template=port.yml). We look through it, sign it, and it appears in the launcher under your name: [how it goes](https://github.com/paradoxity-launcher/.github/blob/main/CONTRIBUTING.md#bring-a-port).

## Licence

**Your game keeps its own licence, whatever it is.** What it takes along from here, the header and the sample, is [MIT](native-host/include/LICENSE). What you pack with the tools stays yours.

The tools themselves are [GPL-3.0-or-later](LICENSE): change them as you like, and when you hand them on, hand on their source. All of it in one place: [NOTICE.md](NOTICE.md). What we use from others: [THIRD_PARTY.md](THIRD_PARTY.md).
