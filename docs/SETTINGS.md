# Settings of a game

A game says in `port.json` what can be changed. The launcher draws the list, in the launcher and over the running game, in the game's look. The game asks for the value with `get_tweak`, or hears about a change while it runs.

**Offer only what works.** A setting that changes nothing on this device isn't shown, and one that nobody can see or measure doesn't belong there.

## Pick the kind

| Kind | When | How it behaves |
|---|---|---|
| **On/off** | Two states that are really yes and no | One tap flips it. A controller's Confirm does the same |
| **List** | A few choices that are not numbers, or that the game has fixed | Opens a sheet with every choice and its cost. Picking closes it |
| **Number** | Resolution, shadow size, view distance, frame rate, and so on | Named levels plus Custom |
| **Slider** | A number you feel instead of calculate: dead zone, button size, sharpness | Slider in the row. Tapping the value opens Custom |
| **Not shown** | The game can't change it | No row at all |

Left and right on a controller may still step through a list without opening it. A tap never does.

## Numbers and Custom

- A level is only a name for a number: Shadows Medium = 1024 px. Store the number, not the name.
- Custom has a big value, minus and plus, a slider for the usual range, and a number pad.
  The slider's range is not a limit. Typing goes beyond it.
- Show the result while the player changes it. In the launcher that is one line, `Estimate GPU Medium`, because no game runs.
  Over a game, hold the top button to see the picture.
- A connected keyboard types into it. Finger, controller and keyboard all work.
- **Warn, don't block.** Say what will happen in one sentence, and let the player continue.
- A game with fixed steps snaps to the nearest step and says so before the player confirms.
  Example: a game that draws in whole steps of 480p makes 960 out of 1000.
- The only values that are refused are ones the game cannot use at all, such as an empty field or
  0 for resolution. Say why. **In the new launcher not even those are refused:** the window takes the nearest number that works and says so while the player types. "The least is 240p."
  "It works in steps of 480p, so it will use 960p." From three times the screen's height on: "Far more than your screen shows. The game may close. If it does, set a lower one here."
- **Safety net:** the last settings that reached the first picture are kept. If the game closes before
  its first picture, it starts with those next time and says so (`play/PlayStore`).

## Order and sections

Sections, always in this order. Leave out the empty ones:
**Performance** (Preset, Resolution, Frame rate, Dynamic resolution, Power), **Graphics** (groups: World,
Light, Camera, Picture), **Controls**, **Sound**, **Game**, **Saves**, **Mods**, **Advanced**.

- Preset is the first row of Performance. It turns to **Custom** when something it sets is edited.
- **A preset is one choice, not many copied values.** Its rows take their value from it and say "Set by the preset." Only the preset counts as changed, not each row.
- Sort the rest by how much they matter to the player, most important first.
- Each thing has one home. The cover's options and the game page show the same list.
- Launcher-wide settings never repeat what a game sets itself.
- **Share how games run** (launcher, Advanced) is off until the player says yes. A row like it never comes in front of players switched on.
- Developer things live in Advanced under Developer options, hidden until turned on. Turning it off also turns them off.

## Names

Two words at most, and the same name in every game. Say what the player sees, not how it is made.

| Not | But |
|---|---|
| Internal resolution, Resolution scale, Picture size | Resolution |
| Frame rate limit, Smooth motion | Frame rate (keep Smooth motion if the game's own speed stays fixed, and explain it) |
| Picture mode, Graphics preset | Preset |
| Present mode, VSync | Screen sync: Smooth or Fast |
| Lowest 3D detail | Dynamic resolution |
| MSAA, Edge smoothing | Anti-aliasing |
| Archive RAM cache | Loading cache |
| Performance HUD | FPS counter |
| Device class | Your phone (information, not a setting) |

## Texts

1. **What it does** (row and sheet). One sentence, what the player sees.
   *How sharp shadows are and how far they reach.*
2. **In this game** (sheet). Where it shows here, or why it is worth it. One sentence, true for this
   game, checked in this game. Leave it out if there is nothing special.
   *Matters most at night around fires.*
3. **Each choice** gets two to five words. *Soft edges. Good. Sharp, far.*
4. **On your phone** is filled in by the launcher from the cost.
5. **When it applies**: nothing if right away, otherwise *Needs a game restart*.

Never in player text: device names, chip names, `Vulkan`, `pipeline`, `ADPF`, `render pass`, file names,
other versions of the game, comparisons with a console the player doesn't have, jokes about slow phones.
The technical detail may go under Advanced > Details.

### What the launcher does with a game's older texts

Games keep their own `port.json`. `PlainWords` only changes what is shown, never the value:

- A known setting gets the shared name and sentence. The game's own sentence becomes the note in the list.
- Sentences with developer words or console comparisons are left out. When a text explains choice by choice and one of
  them has to go, all of them go.
- `1x (480p)` shows as 480p, `High (PS4)` as High, `As picture mode` as From preset, `Low (30 fps)` as Low with 30 FPS under it.
- Choices like `2x (960p)` also give the setting a Custom number in steps of 480p, without a `number` field.

A good text in the game's own `port.json` is still better. Use `section`, `note` and `text` below.
