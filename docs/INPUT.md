# Buttons, touch and typing

The launcher reads the controllers and tells the game what is pressed, by the place of a button and never by its letter. It knows which controller is in use, so tips always show the right signs.

## Touch buttons of a game

Each game brings its own layout and art.

**Every game, and the launcher has none**. So never draw a general pad, not even in a preview, and look first whether the game has a set already.

- **Style:** take shapes, colours and materials from the game's own menus and world. Draw them new. Don't copy pictures from another project or release.
- **Only what the screen needs:** Confirm on a title screen, directions and Back in menus, the full set in play.
- **Names:** every button has an action name: Attack, Jump, Grab. Tips use the same name.
- 48 dp is the smallest target, with 8 dp between targets. Thumbs reach the lower corners. Keep the centre free.
- **A finger counts exactly where the button is drawn**. No invisible border around it, and beside a round one is beside it, also inside the square around it. The finger next to a button is meant
  for the game. A button that is hard to hit gets bigger, in its picture too. The launcher does this for what a game sends it (`ExactTouch` and the round pictures of `TouchSkin`). A game that draws its buttons itself has to do the same.
- **What the player does most always has a button**, also with empty hands and also where tapping the thing itself works. A moving enemy is hard to hit with a finger. The button helps: it
  means the enemy a little beside the middle too, never a pet or somebody peaceful. And a short press counts as much as a long one: the game may need a moment until it looks who was meant.
- A held and a pressed look, 10 to 15 % smaller or brighter, so the player sees the touch.
- The player can move, resize and hide them, per game: menu > Settings > Controls > Move the touch buttons (below).
- Touching the screen shows them. Player 1's controller hides them, but never cuts off a finger that is still down. When Play was pressed with a finger and there is no controller, they are there from the first picture.
- A game without its own set isn't ready for players. It can be opened and played with a controller, and a small handle at the edge opens the menu.
- The launcher's own standard pad is gone since 2026-12-30. An older pack that still lets the player choose it (`touch_layout`) gets its own set.

### Moving them

- Finger: drag a button, two fingers change its size, the bar has one before, one after, smaller, larger, Hide, Undo, Reset, Reset all, Done. It never lies on the chosen button: it goes up, or down.
- Controller: LB, RB pick a button, the D-pad moves it, LT, RT change its size, X hides, Y undoes, B or Start is done.
- Sizes from 60 to 250 %, in steps of 5. Nothing can leave the screen. The game stays paused below. What is hidden stays visible here, but pale.
- The button that opens the menu can be moved, but not hidden: without it a finger could not get back to where it is brought back.
- Saved in `files/touch/` as a distance from the game's own place, so a new version of the game can still move its buttons (`runner/TouchPlaces.kt`).
- **A game that draws its buttons itself** says `"own": true` in its layout. The launcher then draws none, moves none, and takes the touch of one button only: the one that opens the menu. "Move the touch buttons" sends the game the setting `touch.edit` = `1`, the game shows its own editor and reports `touch.edit` = `0` when the player is done.
- **The number of pictures per second** stands in the corner the look names (`counter`). A game that has something there says in its layout where it is free: `"speed": {"x": 134, "y": 44}`, the middle of its left edge in dp, or `"speed": false` on a page that is full.

**What a game brings:** one sheet with its button pictures (`art.touch`), `touch_skin` with their places on it, and `set_touch_layout` (SDK v5) with every new screen of the game: which buttons are there, where, how big, and what
each one presses. The game reads the sheet straight out of its pack when it starts. There is no copy of it that could be missing (README rule 24). One of them has `"guide": true` and opens the menu. `python tools/skin/make_touch.py` packs the pictures and says what is missing, off the screen or smaller than a finger needs.
`touch_actions` dressed the launcher's own pad. It is not read any more, and a new game leaves it out. `touch_accent` is the game's colour now ([GAME.md](GAME.md)).

### The whole screen (SDK v8)

The whole screen takes touch, except where buttons lie. A game that wants more than buttons gets the fingers themselves: looking around, tapping things in its picture, gestures.

- It asks for each of its screens: `"touch": true` in `set_touch_layout`. Then it calls `next_touch` once per frame until that returns 0. Without it nothing changes.
- **A finger that lands on a button never comes there.** Every other one does, from its first touch until it lifts, also over a button or when the game shows other buttons.
- Each finger has a number from 0 to 15, its place in dp like the layout's own numbers, and the time the screen saw it. Several moves since the last frame come as one.
- When the menu, the keyboard or another app comes, every finger ends as *cancelled*. That is no tap. It has to lift before it counts again.
- The first touch after a controller was used counts too, if it lies on no button. Everywhere else that touch only brings the buttons back.
- While a game shows touch buttons or reads the fingers, Android's Back from the edges is off, so that a thumb on a stick near the edge doesn't leave the game. The menu then has its button or its handle.
- With touch buttons switched off in the settings nothing comes, and Android's Back works.
- `pointer` in a layout takes the whole screen for aiming. Use one of the two, not both.
- *To copy from:* `sample-port/demo_game.cpp`, where the player walks to the finger.

## Tips inside the game

"Press X to talk" shows the button the player uses now: the game's own touch button, or the controller's.
It changes the moment the player switches.

1. The game draws an icon from a picture: swap the picture (glyph pack).
2. The game writes text: use a placeholder such as `{grab}`, filled in from the action names.
3. Baked into a video or a photo: can't be changed. Write it down in the game's notes, don't hide it.

## What a game can ask for

Built 2026-12-28 and tried with the sample game (`sample-port/demo_game.cpp`, copy from there). Everything is optional, added at
the end of the table in `native-host/include/aurora_port.h`, and every call returns at once. No released game uses it yet: each needs
a new build that does.

| The game wants | It calls |
|---|---|
| A name or another line of text | `text_begin`, then `text_poll` once per frame. The launcher's own keyboard opens over the game |
| To follow a setting while it runs | `"live": true` on the setting in `port.json`, then `next_setting` once per frame. Without `live` the menu says Needs a game restart |
| To tell that the player changed a setting in the game's own menu | `report_setting`. The launcher shows and keeps it |
| To pause while the Paradox menu is open | reads `menu_open` |
| To know whether to name touch buttons or the controller's | reads the setting `touch_in_use`, live. `touch_player` says whose they are (0: none are shown), to keep health bars clear of them |
| The picture or name of a button | `button_icon`, `button_name`: the same picture the launcher draws, in the art of the game's look and in the set and confirm side the player chose. Ask again when `button_layout` changes |
| Steady speed | `report_work`: how long a frame took to make, so Android raises the clocks in time |
| The fingers on the open screen | `next_touch` (SDK v8), above under "The whole screen" |

A game never draws its own Xbox letters for a PlayStation player, and never builds its own keyboard.
