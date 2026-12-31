# Dressing a game

The launcher shows one game at a time, on the whole screen, in the look of that game. A look is a folder with a `skin.json`, pictures, letters and sounds. Everything in it is optional: what is missing comes from the launcher's own look.

**Only art you may hand on belongs into a pack.** A look for your own devices can be packed by itself and lie beside the game.

```powershell
python tools\skin\new.py mygame                 # a folder to begin with
python tools\skin\check.py mygame               # what is wrong or missing
python tools\skin\pack.py mygame mygame.paradox # a pack of its own, to try it
```

`tools/skin/samples/lighthouse` is a finished one, all of it ours. Take it apart.

## 1. `skin.json`

This is a whole one, from our own sample game. Only most of its signs are left out:

```json
{
  "format": 1,
  "word": "challenges",
  "colours": {"ink": "#fff0d6", "dim": "#c2cfdd", "mark": "#ffce8a", "floor": "#070c14", "next": "#ffce8a"},
  "letters": {"text": "letters.woff", "size": 21, "big": 26},
  "home": {"back": "back.webp", "logo": "logo.webp", "music": "music.mp3"},
  "button": {
    "plain": {"file": "plate.webp", "cut": 26, "edge": 26, "out": 1},
    "on": {"file": "plate_on.webp", "cut": 26, "edge": 26, "ink": "#ffffff", "out": 1}},
  "row": {
    "plain": {"fill": "#0a1422d9", "under": "#6082a866"},
    "on": {"file": "plate_on.webp", "cut": 26, "edge": 26, "ink": "#ffffff"}},
  "tab": {"on": {"under": "#ffce8a"}},
  "panel": {"file": "plate.webp", "cut": 26, "edge": 26},
  "cell": {"on": {"outline": "#ffce8a"}},
  "photo": {"line": "#6082a8"},
  "slider": {
    "track": {"fill": "#6082a866", "high": 4},
    "fill": {"fill": "#ffce8a"},
    "knob": {"fill": "#fff0d6", "size": [6, 22]}},
  "popup": {"file": "plate.webp", "cut": 26, "edge": 26, "note": "#ffce8a", "pad": [18, 30]},
  "loading": {"shade": "#05080ed9", "turn": {"file": "lens.webp", "size": 260, "steps": 24, "seconds": 3.2}},
  "goals": {"file": "goals.webp", "columns": 5, "rows": 3, "states": 3},
  "signs": {"file": "signs.webp", "high": 96, "at": {"x_BOTTOM": [0, 0, 96], "k_Enter": [602, 294, 171]}},
  "sounds": {"move": "move.wav", "ok": "ok.wav", "back": "back.wav", "tab": "tab.wav", "no": "no.wav", "start": "start.mp3", "popup": "popup.mp3"}
}
```

**Numbers are units:** 720 to the screen's height, and down to 600 on a small phone. A skin never has to know which. Colours are `#rrggbb` or `#rrggbbaa`.

| Part | What it can say |
|---|---|
| `format` | 1. A launcher that doesn't know the number uses the house look |
| `word` | `achievements`, `trophies`, `advancements` or `challenges`. A skin never brings a sentence of its own |
| `pixel` | `true` for pixel art: see "A piece" |
| `colours` | `ink` letters, `dim` quieter ones, `mark` what stands out (progress, loading), `floor` the dark colour things fade into, `next` the line with the next goal |
| `letters` | Files `text` and `title` (without it the same). `size` of text (24 if nothing is said), `big` on buttons (a quarter more), `line` height (1.24). `shadow` a hard shadow, `glow` a dark one behind button letters, `down` for letters that sit too high |
| `home` | `back` the picture, `keep` which side stays on a narrow screen (`left`, `center`, `right`), `shade` 0 to 1 how dark it gets behind the menu. `figure`: `file` and `at` [x, y, wide, high] on 1280 x 720. `logo`. `logo_in_back` [x, y, wide, high]: the picture shows the logo there already. `music` |
| `pages` | Pictures `achievements` and `settings`, `shade` a colour over them, `blur` for out of focus, `line` a picture under the tabs. Without them: the title picture, dark and soft |
| `button`, `row`, `tab` | `plain` and `on`, each a piece, see "A piece". `button.align: "left"`. Without a plain button only the chosen one is drawn, and it grows in from the middle |
| `panel` | A piece. The text on the right, lists, windows, messages and news from people |
| `cell` | `plain` colours only, `on` the frame of the chosen achievement, picture or cover. Its middle always stays free |
| `photo` | A frame around pictures: `hole` in % [top, right, bottom, left], `shape` wide divided by high, `columns`, `words` {`at` in % like `hole`, `fill`, `ink`} for a name on the frame |
| `slider` | `track`, `fill`, `knob`, each a piece, `high` for the first two. The end of a fill picture stands at the value |
| `popup` | What the game shows for an achievement. A piece, and `at` [from the right, from the top], `high`, `wide`, `gap`, `picture` its size. `note` colours the small line |
| `counter` | `left` or `right`: the upper corner for the FPS counter, when the game itself shows something in the middle of the top edge (a compass). Normally it stands there |
| `loading` | `back`, `shade`. One of: `strip` {`file`, `pictures` beside each other, `seconds`, `size`}, `turn` {`file`, `size`, `steps`, `seconds`}, `bar` a piece. `flash` a colour for the last moment |
| `goals` | One sheet: `file`, `columns`, `rows`, in the order of the list. `states`: 3 when the sheet has three parts below each other (not yet, earned, in the pop-up). Without it what is missing gets grey. `room` in % around a picture, `full` the numbers of those that need none. Where another picture lies right beside one, its outermost dots aren't drawn: they would show a thin line of the neighbour (`piece` in `parts/Pictures.kt`) |
| `sounds` | `move`, `ok`, `back`, `tab`, `no`, `start`, `popup`, `popup_gone`: see "Sounds, music, letters" |
| `signs` | See "The signs of the controllers" |
| `partial` | `true`: only some parts, all of them made for this port. It is worn when nothing fuller of the game is there (section 7). `pixel` then speaks only of the signs |

## 2. A piece

Most parts are made of pieces. A piece is a picture, or only colours, or both.

| Field | |
|---|---|
| `file` | The picture. Alone it fills its part. With `size` [wide, high] it stands in the middle in exactly this size |
| `cut`, `edge` | Makes a frame that keeps its corners: `cut` [top, right, bottom, left] or one number, in **dots of the picture**, where the corners end. `edge` in units: how wide the widest cut is drawn |
| `fill`, `across` | A colour, or a list from top to bottom, with `across` from left to right. `"ink"` is the colour of the letters. With a frame it shines behind it. On the chosen button `inside` [top, right, bottom, left] keeps it off the frame |
| `line`, `outline`, `under` | A thin line inside, a strong one outside, a line along the lower edge (colour or picture) |
| `corner` | Cut corners [top left, top right, bottom right, bottom left] |
| `out` | How far it sticks out of its part, to all sides or [top, right, bottom, left]. Below 0: smaller |
| `ink`, `note` | Letters, small letters beside them |
| `pad` | Room to the left and right of the letters |
| `dot` | Pixel art: how many units one dot gets |

**Pixel art** (`"pixel": true`): all lengths of a piece are dots, and one dot is always a whole number of screen dots, letters too. Nothing is smoothed. A dot of 3 units is normal.

**A frame, step by step:** cut the piece out with its transparency. Measure where the corner ornament ends: that is `cut`. Choose `edge` so that the line looks as strong as in the game.
Then look at a wide button, a small one and a tall panel. If a pattern along the edge looks stretched, cut closer to the corner.

## 3. The signs of the controllers

The small button pictures in the bottom line, in lists, in the menu over the game, on the keyboard, **and in the game's own texts** ("Press A", tips, lists of moves). Every game has them in its own art, **for all controllers**.

1. The game's own signs, wherever it has them, unchanged.
2. What it lacks is made from its own blank button and its own letters.
3. A game without any gets them from its button's colours or dots.
4. **A set is whole, or the whole set is the house look.** Never two styles beside each other. That is 52 signs, 45 for the launcher and 7 for what a game writes itself:

| Names | |
|---|---|
| `x_`, `p_`, `n_` with BOTTOM, RIGHT, LEFT, TOP, L1, R1, L2, R2, SELECT, START, L3, R3 | Xbox, PlayStation, Nintendo. Named by the place on the controller, as in `PadButton`, never by the letter |
| `SIDE`, `UPDOWN` | The two directions |
| `k_Enter`, `k_Back`, `k_G`, `k_E`, `k_Q`, `k_X`, `k_SIDE` | Keyboard |
| `UP`, `DOWN`, `LEFT`, `RIGHT` | One direction, for a move or a tip: its arrow bright and bigger, the other three dark. At 38 dots high one glance has to be enough |
| `CROSS` | The whole cross |
| `START_SHAPE`, `SELECT_SHAPE` | The triangle and the square that some handhelds print instead of Start and Select |

One sheet, all signs equally `high`, `at` gives x, y and width of each.

- **Yes stands out** in every set: filled, brighter or in the game's colour. On Nintendo that is the right button.
- They follow the hands. The player can fix a set, and sees the whole of it in the list. Touch shows words.
- **What a game asks for with `button_icon` are the signs of its look** (`skin/SignPicture.kt`, since 2026-12-31). The game does nothing for it: it gets a picture as high as it asks for, with a little air above and below. Pixel looks grow by whole dots. If one of the 7 is missing, the game gets the whole set of the house. `check.py` says so.
- A game asks early, often before its look is read. It waits for the look then, up to three seconds, or its texts would keep the buttons of the house until it is started again.
- Handhelds that print a triangle and a square for Start and Select keep them, in the material of the look.
- `make_signs.py` makes all 52. A look that is older gets the new ones with `--add`: pictures in a folder, named like the signs, go onto the sheet that is there.

**The cloud**: under the menu stands whether the save is in the cloud. Six more signs on the same sheet: `cloud_NOTHING`, `cloud_HERE`, `cloud_SAVED`, `cloud_MOVING`, `cloud_WAITS`, `cloud_ASKS`. They may be missing, then the thin
cloud of the house stands there, which looks like a stranger beside a dressed page. So make them. No game brings a cloud of its own, so it is built out of what the signs are made of:

1. Enlarge the blank button of the signs and note its rings from outside to inside with colour and width, its middle, its glow and shine, the edge of its letters. A pixel game: its few colours, darkest first.
2. `python tools/skin/make_clouds.py <look folder> --rings ... --yes ... --no ... --call ...` cuts a cloud with the same rings, draws tick, arrow, dots or exclamation mark with the letters' edge, and puts all six into the sheet and `skin.json`. `--dots` is for pixel games.
   `--yes` is the ground when it is in the cloud, `--no` when it isn't yet, `--call` when the player has to choose.
3. Look at them beside the signs of the bottom line, in their real size. The states have to be told apart without colours, too: every one has another mark.
4. `square` in `skin.json` is the small plate that appears behind the cloud when it is chosen: `plain` and `on`, like a button. Take a small button the game has. Without it a small copy of `button` is used.

## 4. Sounds, music, letters

**Sounds**

- The game's own, unchanged but for two things: silence before them is cut, or a press feels late, and all are brought to one loudness.
- Loudest 50 ms, as the ear hears it (A weighted): move, tab, no, start -21 dB, ok and back -20, pop-up -19, the pop-up leaving -23. Peaks stay below -1 dB.
- A sound the game lacks stays silent. Ours never stands in for one. Only a game without any sounds gets the voice of the launcher, and then for everything.
- At most 5 s each. Up to 1.5 s as `wav`, so that nothing is added in front of them.
- Turning the row is always our own sound.

**Title music:** up to 3 minutes, -23 LUFS **with one plain gain** (an automatic levelling missed it by 3 dB and pumps). It plays quietly, with a switch, and begins again at its end as long as somebody stays on that game.
So a piece has to end in a way that lets it begin again: it fades away. Much game music goes round without an end, often after a beginning of its own. Then take both parts from the game: `make_sounds.py games/ID music=BEGINNING round=PART_THAT_GOES_ROUND` plays the round twice and
lets it fade away. A piece that just breaks off sounds like a fault.

**Letters:** the game's own. A sheet of letters is made into a font once: `letters.png` with `letters.json`, the box of every letter in it.  The launcher needs A to Z, a to z, 0 to 9 and `. , : ; ! ? ' % / @ + - _ ( ) &`, other languages more.
**A word with a missing letter is drawn in house letters as a whole**, never half of it.
A `woff` from a web page is fine too, the launcher unpacks it. How big letters are is judged by how tall they look, not by their number: a skin whose small letters look smaller than the house's 24 gets a bigger size by itself.
The name on a game without a cover is always in house letters: it belongs to another game than the one in front.

## 5. When the art isn't yours

Every player can see the look all the same: your port makes it on the player's own device, out of the player's own disc or folder.

1. Say `"makes_skin": true` in `port.json`.
2. Export `int32_t paradox_port_skin(const char* folder, void (*percent)(int32_t))`. It writes a finished look into the empty folder, `skin.json` last, and returns 0.
3. Put your own colours and signs into the pack as a small look with `"partial": true`. The page wears them until yours is ready, and the signs always come from there.

The launcher asks for it by itself: after the disc was read, and once for each new version of the game. It does so in a process of its own, without a window and with an empty folder for saves. It has 60 seconds, and a game that starts goes first. The music may be a `wav`, the launcher packs it. The header in `native-host/include` says the rest.
