# Lantern Duel

A tiny, original, fully offline card duel for the desktop browser. You are a
travelling lantern-bearer; across the felt table sits **Warden Vex**, keeper
of the Ninth Lantern. Each of you starts with **20 life** and a hand of five
cards. First to snuff out the other's flame wins.

No build step, no network requests, no external assets, fonts, or libraries —
the whole game (art included) is one self-contained HTML file with inline
CSS and JavaScript. All names, rules, and artwork were created for this game.

## How to play

Open `game/index.html` in any desktop browser (double-click works), then
click **"Light the lanterns — Duel!"**.

- **Each round** you and Vex each play **one card** from your hand of five.
  The higher power wins the clash; the loser takes damage equal to the
  **difference**. A tie makes sparks fly — **both take 1**.
- **Suits** form a cycle: **Ember beats Leaf, Leaf beats Tide, Tide beats
  Ember**. A card whose suit beats the opposing suit gains **+2 power**.
  **Stone** beats nothing but is sturdy: always **+1 power**.
- **Lantern oil** is your energy. Every card shows its oil cost in the
  top-right corner (1–4). You start with 4 oil and gain **+2 each round**
  (max 8); unspent oil carries over. If nothing in hand is affordable, rest
  to refuel (+3 oil and a fresh hand).
- **Special cards:** *Aegis Lantern* guards for 4 and raises a 6-point shield
  that absorbs future damage; *Mending Glow* guards for 3 and restores
  5 life.
- After each clash you draw back up to five cards. Reduce Vex to 0 life
  before Vex does the same to you.

### Controls

- **Mouse:** click a card to select it, then click **Play card**.
- **Keyboard:** `1`–`5` select a card, `Enter`/`Space` plays it (or starts /
  restarts from the title and end screens), `R` restarts the duel.

## Screenshots

The game ships with built-in scene shortcuts for capturing screenshots —
append a hash to the URL and it loads straight into that populated state:

- `game/index.html#title` — title screen with rules
- `game/index.html#game` — mid-duel board (both hands, clash, HUD, log)
- `game/index.html#win` — victory screen over the board
- `game/index.html#loss` — defeat screen over the board

Captured screenshots live in `screenshots/` when available.

## File layout

```
card-game/
├── game/
│   └── index.html   # the complete playable game (offline, self-contained)
├── screenshots/     # title / gameplay / win / loss captures
├── main.ts          # Node 22+ entry: prints game info, validates the game file
├── README.md        # this file
└── LICENSE          # MIT
```

## Checking the package

With Node 22 or newer (no dependencies):

```
node main.ts
```

This prints the game summary and verifies that `game/index.html` exists and
contains the title, game, win, and loss scenes.
