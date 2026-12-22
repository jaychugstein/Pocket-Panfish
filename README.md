# Pocket Panfish

![Pocket Panfish](images/banner.png)

It's derby night on Lake Huron. Loony Larry, a loon in a fishing hat who lifts lunkers
for a living, needs **one of each of the 7 kinds of fish** in the lake to win the big derby.
Row along the lake, drop your line, and hook each fish by the head, while dodging sunken
logs, snapping turtles and line-cutting gar.

By **Jay Chugstein** (jaychugstein) · MIT License · Arduboy FX / FX-C (uses the FX flash chip).

## Get it

- **In your browser:** [play it now](https://jaychugstein.github.io/Pocket-Panfish/) (works on phones too)
- **On your Arduboy, the easy way:** [open this page and click once](https://jaychugstein.github.io/Arduboy-Collection/). It puts all 15 of my games on an FX or FX-C, this one included, and replaces what's on there now
- **Just this game, on an Arduboy FX-C** (USB-C socket): [download PocketPanfish-FX-C.arduboy](https://github.com/jaychugstein/Pocket-Panfish/raw/main/release/PocketPanfish-FX-C.arduboy)
- **Just this game, on an Arduboy FX** (micro USB socket): get PocketPanfish.arduboy from [Releases](https://github.com/jaychugstein/Pocket-Panfish/releases/latest)
- To put a download on, open the [Arduboy Web Flasher](https://bateske.github.io/ArduboyWebFlasher/) in Chrome or Edge and pick the file
- **On your POOM:** [install it from this page](https://jaychugstein.github.io/POOM-Apps/#arduboy)
- **All 15 of my games together:** [The Jay Chugstein Collection](https://github.com/jaychugstein/Arduboy-Collection)

<table>
<tr><td><img src="images/screenshot1.png" width="384"></td><td><img src="images/screenshot-larry.png" width="384"></td></tr>
<tr><td><img src="images/screenshot3.png" width="384"></td><td><img src="images/screenshot4.png" width="384"></td></tr>
<tr><td><img src="images/screenshot5.png" width="384"></td><td><img src="images/screenshot6.png" width="384"></td></tr>
</table>

## Controls

| Button | What it does |
|---|---|
| Left / Right | Row along the lake |
| B or A (hold) | Let your line down. It stays down while you hold |
| Let go | Reel in |
| B or A (again, while reeling) | Drop it back down, to bob the lure |
| Up / Down | Sound on or off (sound screen) |
| B or A | Next screen · finish Larry's sentence |
| Right / Left | Fish again / back to the title (score screen) |

B (the outer button) is the main button, and the game shows B wherever it names one. A does the same thing.

## How to fish

- A fish only bites if your lure touches its **head**. You can hook one on the way down
  or while you reel in.
- Hooked fish come up hanging by the mouth. Bigger ones reel in slower and tug Larry around.
- The **top corner** shows a species you still need, cycling through all the ones left.
- Land a species you already have and it costs you 100 points, your streak and a line.

### The fish

| Fish | Where | What gets it to bite |
|---|---|---|
| Pumpkinseed | Shallow | A lure sinking or rising slowly; dragging it sideways spooks them |
| Perch | Shallow, in small schools | Same as pumpkinseed |
| Largemouth bass | Mid water | A lure being dragged |
| Walleye | Deep | A lure going slowly up or down |
| Lake trout | Near the bottom | A lure left still nearby; fast and skittish |
| Catfish | On the bottom | A lure resting on the bottom |
| Northern pike | Hiding in the weeds | A lure dragged past; it lunges from a long way off |

### Watch out for

- **Sunken logs:** touch one and your line snags and snaps.
- **Snapping turtles:** they come for a lure left on the bottom and bite through the line.
- **Longnose gar:** shows up once you've landed 3 species. It steals fish you're reeling in,
  and if it takes your lure, its teeth cut right through your line.
- **Pike and bass:** they'll grab a little pumpkinseed or perch you're reeling in.
- **Old boots:** -100 points.

You start with 3 lines (up to 5). Spools of line sink down now and then: hook one for a
line back. Lose all your line and the derby's over. Crawfish are worth 50 points, and a
treasure chest is worth 2,000.

## Scoring

- Each new species: its points (bigger fish are worth more), times your streak (up to x5),
  plus a bonus that grows with each one in a row.
- Win the derby: +500 for every line you have left, plus a speed bonus if you finish in
  under 5 minutes.
- Every catch shows its weight. The score screen shows your time, the weight of each fish,
  and your best score. Your **best score** and the **heaviest fish of each species** you've
  ever landed are saved on the FX chip. Beat one and it says RECORD!

## Installing

The ready-made files are in [`release/`](release/):

- `PocketPanfish.arduboy` (FX) and `PocketPanfish-FX-C.arduboy` (FX-C): the package for the Arduboy FX cart builders and tools
  (includes the game, its FX data, its 4 KB save block and the cart image).
- `PocketPanfish.hex`, `PocketPanfish-fxdata.bin`, `PocketPanfish-fxsave.bin`, `title.png`:
  the FX files on their own.

## Building it yourself

- **Arduino IDE:** open `PocketPanfish/PocketPanfish.ino` with the Arduboy2, ArduboyTones
  and ArduboyFX libraries installed, and upload. Then write
  `PocketPanfish/fxdata/fxdata.bin` to the FX chip (for example with the Arduboy FX
  upload tools) for development.
- **Command line:** `build.sh` builds `build/PocketPanfish.hex` with avr-gcc
  (set the library paths at the top).
- **Art:** the pictures are drawn by the Python scripts in `art/`. Run `titlea.py`,
  `art.py`, `gord.py`, `gordtitle.py` and `title2.py` (the underwater title and sound screens), then `fxpack.py`,
  which writes `fxdata.h` and the FX data.

The web player in `docs/` uses [Ardens](https://github.com/tiberiusbrown/Ardens)
by tiberiusbrown (see `docs/ARDENS_LICENSE.txt`).

## Credits

Made by Jay Chugstein (jaychugstein). I didn't make the parts below. These people did, and I'm grateful to every one of them.

| What | Who | Licence |
| --- | --- | --- |
| [Arduboy2](https://github.com/MLXXXp/Arduboy2) | Scott Allen, from the [Arduboy library](https://github.com/Arduboy/Arduboy) by Kevin Bates and others | BSD-3-Clause |
| [ArduboyFX](https://github.com/MrBlinky/ArduboyFX) | Mr.Blinky | CC0 |
| [ArduboyTones](https://github.com/MLXXXp/ArduboyTones) | Scott Allen | MIT |
| [Arduino AVR core](https://github.com/arduino/ArduinoCore-avr) | Arduino and its contributors | LGPL-2.1 |
| [Ardens](https://github.com/tiberiusbrown/Ardens), the emulator that runs the browser version | Peter Brown | [MIT](docs/ARDENS_LICENSE.txt) |
| [Noto](https://github.com/notofonts) lettering | Google, with Adobe for the CJK fonts | SIL Open Font License |
| [DejaVu](https://github.com/dejavu-fonts/dejavu-fonts) lettering | The DejaVu team, based on Bitstream Vera | Bitstream Vera licence |

The [Arduboy](https://www.arduboy.com) was created by Kevin Bates. This is a fan-made game. It isn't made, approved or supported by Arduboy.

## License

MIT. See [LICENSE](LICENSE).
