---
lang: en
guides: "StealthDeck guides"
unofficial: "StealthDeck is unofficial and independent. It is neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games."
website: https://stealthdeck.app/
---

# StealthDeck themes: the file, in full

A theme decides how StealthDeck looks on a phone or tablet: the colours, the background, the
fonts and what every button and reading looks like. Liquid glass is one look. A chunky 80s
console, a green computer terminal or flat paper cards are others. The same file works for
all of them.

This page lists everything a theme file can say. It is for people who write a theme by hand
and for AI assistants that write one for a player. Players who would rather click than type
use the theme editor in StealthDeck instead: it writes this same file for them. The other
guides explain each task step by step.

<!-- For developers: this page is the contract. The hub (crates/stealthdeck-core) checks every
file against it, the tiles package (packages/tiles) draws it, and the JSON Schemas
docs/theme.schema.json and docs/layout.schema.json describe it for editors and AI tools. When
they disagree, this page is right and the code is wrong. The guides and the online copy show
this page to players, so keep developer notes inside comments like this one. -->

## A theme is data, never code

A theme file only describes. It cannot run anything, reach the internet or press anything in
the game. StealthDeck reads only the names on this page and refuses the file, in plain words,
when something is wrong. A theme from a stranger is therefore as safe as a picture. Pictures,
videos and fonts are files inside the theme's folder, never web addresses: a theme never makes
StealthDeck download anything.

## The smallest theme

Everything is optional except the first two lines. What a file leaves out comes from Deep
Space, one of the themes in StealthDeck:

```json
{
  "stealthdeck": "theme",
  "name": "Hot Pink",
  "colours": { "accent": "#FF3EA5" }
}
```

## An 80s console, in full

```json
{
  "stealthdeck": "theme",
  "version": 1,
  "name": "Arcade 84",
  "author": "StealthDeck",
  "about": "Chunky raised buttons that light up, on a neon sunset.",
  "colours": {
    "accent": "#FF3EA5",
    "on": "#3DF2A0",
    "off": "#FF7A93",
    "moving": "#5CD3FF",
    "caution": "#FFD23F",
    "warning": "#FF5A4E",
    "text": "#FFF4E0",
    "dim": "#B8A6D9",
    "ground": "#140A24"
  },
  "background": { "kind": "picture", "file": "pictures/sunset-grid.png", "fit": "fill", "darken": 30 },
  "fonts": { "text": "Press Start 2P", "numbers": "DSEG7", "capitals": true },
  "tiles": {
    "surface": "solid",
    "colour": "#2A1E3F",
    "corners": 4,
    "edge": 2,
    "edgeColour": "#000000",
    "raised": 6,
    "shadow": 0,
    "light": "fill",
    "press": "sink",
    "textSize": "small"
  },
  "buttons": {
    "on": { "colour": "#FF3EA5", "textColour": "#140A24", "glow": 18 },
    "moving": { "colour": "#5CD3FF", "textColour": "#140A24" }
  },
  "readings": { "raised": 0, "surface": "outline", "edgeColour": "#B8A6D9" },
  "styles": {
    "big-red": { "colour": "#C8102E", "on": { "colour": "#FF2A44" }, "corners": 40 }
  }
}
```

## Dark metal with small screens

Matte metal, the theme StealthDeck starts with, is made of the same words. This is the part that
makes it look so:

```json
{
  "stealthdeck": "theme",
  "name": "My metal",
  "background": { "kind": "plain" },
  "colours": { "ground": "#030404", "text": "#DCE4E7", "dim": "#7E8B91" },
  "tiles": {
    "surface": "metal",
    "colour": "#1F2021",
    "corners": 6,
    "readout": "screen",
    "screenColour": "#020303",
    "light": "line",
    "lines": "stealth"
  }
}
```

Another `colour` makes other metal, such as `"#3A2E22"` for bronze. Each word also works without
the others: small screens can stand on glass tiles, for example.

## The file

| Key | What it is | Allowed |
|---|---|---|
| `stealthdeck` | Says this is a StealthDeck theme. | Always `"theme"`. Required. |
| `version` | The version of this format. | `1`. Leave it out and StealthDeck reads `1`. |
| `name` | The theme's name, as players see it. | 1 to 40 characters. Required. |
| `author` | Who made it. | Up to 60 characters. |
| `about` | One sentence about it. | Up to 200 characters. |
| `colours` | The colour set. | See [Colours](#colours). |
| `background` | What is behind the tiles. | See [Background](#background). |
| `fonts` | The fonts. | See [Fonts](#fonts). |
| `tiles` | How every tile looks. | A [look](#looks). |
| `buttons` | Changes for tiles that can be pressed. | A [look](#looks). |
| `readings` | Changes for tiles that only show a value. | A [look](#looks). |
| `styles` | Named looks a single button can use, such as `"big-red"`. | Up to 32. Names are 1 to 24 lowercase letters, digits and `-`. Each is a [look](#looks). |

StealthDeck refuses a key it does not know, and says which one, so a misspelt `"colors"` does
not go unnoticed. (`"colors"` and `"color"` are refused with a hint to write `colours` and
`colour`.)

A theme file is about the tiles. The themes under **Player Orgs** change the Glass panel and the MFDs
too, and put the org's logo there: that part is built into StealthDeck, not written in the file. A copy
of such a theme is a theme of your own, with the org's look on your tiles only.

## Colours

A colour is written `#RGB`, `#RRGGBB` or `#RRGGBBAA` (the last two digits make it see-through:
`00` invisible, `FF` solid), or as one of the 148 colour names of the web, such as `"hotpink"`
or `"black"`. StealthDeck stores every colour as `#RRGGBB` or `#RRGGBBAA`.

| Key | Used for | Deep Space |
|---|---|---|
| `accent` | Highlights: the selected tab, the hologram, the bar of a reading without limits. | `#62E3FF` |
| `on` | Things that are on, and readings within their limits. On the surface `"metal"` a number within its limits has the `text` colour; a word the game says, such as NOMINAL, keeps this one. | `#5BD98F` (green) |
| `off` | The word and the light of something that is off. | `#EE7480` (soft red) |
| `moving` | Something under way, such as landing gear on its way down, or quantum travel. | `#7CC4FF` (light blue) |
| `caution` | A reading past its warning level, such as fuel below half. | `#FFC15A` (amber) |
| `warning` | A reading past its danger level, and problems: the game refused a press, no connection. | `#FF5C6C` (red) |
| `text` | Main text, and readings without limits. | `#EEF3FF` |
| `dim` | Tile names, units and hints. | `#9AA6C0` |
| `ground` | The colour behind everything. | `#03050C` |

### What the colours mean

Green is on or fine, red is off or in danger, amber means watch it, light blue means something is
under way, and white is a plain reading. A reading turns amber at its warning level and red at its
danger level, and the words LOW or HIGH appear beside its name, so the colour is never the only
sign. The levels come from CIG (fuel: amber at 50%, red at 20%), from StealthDeck for hull and
shields (amber at 50%, red at 25%), or from the tile itself: set them in the layout editor, for
example for speed. A reading without levels stays white, and on metal so does a number within its
levels. While a ship's power is off, its 0% fuel
and shields are not warned about, and neither are shields switched off in NAV mode.

A colour past a level always shows, even when a look sets its own `textColour`.

## Background

| Key | What it is | Allowed | Deep Space |
|---|---|---|---|
| `kind` | What sort of background. | `"stars"`, `"nebula"`, `"planet"`, `"plain"`, `"gradient"`, `"picture"`, `"video"` | `"stars"` |
| `file` | The picture or video, for `picture` and `video`. | A path in the theme's folder, see [Files](#files). | |
| `fit` | How the picture fills the screen. | `"fill"` (covers the screen, the edges may be cut), `"fit"` (all of it shows, with bars), `"tile"` (repeats), `"centre"` | `"fill"` |
| `darken` | Darkens the background so text stays readable. | 0 to 90 (percent) | `0` |
| `blur` | Blurs the background. | 0 to 40 | `0` |
| `colour`, `colour2` | The two colours of `gradient`; `colour` alone for `plain`. | Colours | the `ground` colour |
| `direction` | Which way the gradient runs. | `"down"`, `"up"`, `"left"`, `"right"`, `"diagonal"` | `"down"` |
| `motion` | Whether stars drift, and videos and moving GIFs play. Off saves battery. | `true`, `false` | `true` |

A `picture` may be a still picture or a moving GIF. A `video` loops without sound.

## Fonts

| Key | What it is | Allowed | Deep Space |
|---|---|---|---|
| `text` | Tile names, state words, everything but numbers. | A [font name](#fonts-that-come-with-stealthdeck) or a font file in the theme's folder | `"Inter"` |
| `numbers` | Readings such as speed and fuel. | The same | `"JetBrains Mono"` |
| `titles` | The layout's name at the top of the screen. | The same | `"Space Grotesk"` |
| `capitals` | Writes tile names in CAPITALS. | `true`, `false` | `false` |

### Fonts that come with StealthDeck

Every one is free to use and to share (SIL Open Font License):

| Name | Looks like |
|---|---|
| `Inter` | Clean and modern. |
| `Space Grotesk` | Modern, with character. |
| `JetBrains Mono` | Even-width numbers, like a code editor. |
| `Nunito` | Soft and rounded. |
| `Orbitron` | Wide science-fiction capitals. |
| `Press Start 2P` | Pixels, like an 80s arcade. |
| `VT323` | An old computer terminal. |
| `DSEG7` | The digits of an LCD clock. Digits and a few letters only: use it for `numbers`. |
| `Big Shoulders Stencil` | Stencilled military markings. |

A font file of the player's own (`.ttf` or `.otf`) works too. When a theme with its own font
is saved to a file for someone else, StealthDeck asks once whether that font may be shared.

## Looks

A look says how a tile is drawn. `tiles`, `buttons`, `readings`, each entry of `styles` and
the `look` of a single tile are all looks, and every key is optional.

| Key | What it is | Allowed | Deep Space |
|---|---|---|---|
| `surface` | What the tile is made of. Android phones and tablets tint glass and do not blur it: blurring made them slow. | `"glass"` (see-through, blurred), `"frosted"` (more blur), `"solid"`, `"gradient"`, `"picture"`, `"outline"` (only the edge; over a picture or a video the ground's colour lies thinly behind the words), `"none"`, `"metal"` (dark, blasted metal with cut corners and light on its edges; a button is a key in a slot) | `"frosted"` |
| `colour` | The fill of `solid`, the metal of `metal` (never see-through), the tint of `glass` and `frosted`, the first colour of `gradient`. | A colour | white at 10% |
| `colour2` | The second colour of `gradient`. | A colour | |
| `direction` | Which way the gradient runs. | as in Background | `"down"` |
| `picture` | The picture of `surface: "picture"`, stretched over the tile. | A file | |
| `corners` | How round the corners are. On `metal`: how far they are cut, at most 16. | 0 (square) to 40 (pill) | `22` |
| `edge` | The width of the edge line. | 0 to 8 | `1` |
| `edgeColour` | Its colour. | A colour | white at 13% |
| `raised` | Makes the tile stand up like a real button, lit from the top left. `metal` has no `raised`, `shadow` or `glow`. | 0 (flat) to 10 | `0` |
| `shadow` | A soft shadow under the tile. | 0 to 40 | `14` |
| `glow` | A halo around the tile in its state's colour. | 0 to 40 | `0` (`12` when on or moving) |
| `light` | How a button shows its state. | `"dot"` (a small light), `"bar"` (a strip along the bottom), `"ring"` (the edge lights up), `"fill"` (the whole tile lights up), `"line"` (a line below the word: whole when on, dashes while changing, a short open mark when off, dots with no reading), `"none"` | `"dot"` |
| `press` | What a press looks like. | `"sink"` (pushed in), `"flash"`, `"dim"`, `"none"` | `"sink"` |
| `textColour` | Colour of the tile's words and value. | A colour | the `text` colour |
| `textSize` | Size of the tile's words and value. | `"small"`, `"normal"`, `"large"`, `"huge"` | `"normal"` |
| `align` | Where the words sit. | `"left"`, `"centre"` | `"left"` |
| `font` | A font for this look's words, instead of `fonts.text`. | A font name or file | |
| `readout` | Where readings and state words stand. | `"plain"` (on the tile), `"screen"` (on a small screen set into the tile; the name stays on the tile) | `"plain"` |
| `screenColour` | The colour of the small screens. | A colour (never see-through) | `#020303` |
| `lines` | Saw-tooth lines, as on a stealth aircraft, on `metal`. | `"none"`, `"stealth"` (in the upper edge of wide tiles that show one reading, and, set in `tiles`, above and below all tiles on a computer or tablet) | `"none"` |
| `on`, `off`, `moving`, `none` | Changes while the button is on, off, changing, or has no reading. | A look without `on`, `off`, `moving` and `none` | |

### Which look wins

A tile is drawn from these, each one changing what came before:

1. Deep Space's look.
2. `tiles`.
3. `buttons` for a tile that can be pressed, `readings` for one that cannot.
4. The tile's `style`, from `styles`.
5. The tile's own `look` (set in the layout, see below).

Then the state part (`on`, `off`, `moving` or `none`) of each of the five, in the same order.

A light that is `"fill"`, a `glow` and a `ring` take the state's colour: `on` when on,
`moving` while changing, `off` when off, `dim` with no reading. A look's `colour` in `on`
replaces it.

## Buttons a player designs

A theme says how tiles look in general. A layout says what each tile is. A tile in a layout
can carry its own design:

| Key | What it is | Allowed |
|---|---|---|
| `id` | Unique in its layout. | 1 to 40 characters. |
| `field` | The reading it shows, from the catalog. | Already there. May be left out when `sends` is set. |
| `sends` | The game action a press sends. | A name from the game's list of actions (the window offers them), or `"nothing"` for a tile that only shows. Leave it out to send the reading's own action. |
| `also` | A second, smaller reading, such as radar altitude on the landing gear button. | A field id. |
| `words` | The player's own words for the state. | `{ "on": "DOWN", "off": "UP", "moving": "WAIT", "none": "—" }`, each up to 12 characters, every key optional. |
| `icon` | A small picture on the tile. | A [built-in icon](#built-in-icons) name, or a picture file. |
| `style` | A named look from the device's theme. | A name in `styles`. A theme without it draws the tile as usual. |
| `look` | This tile's own look. | A [look](#looks). |
| `limits` | Where the reading turns amber (`warning`) and red (`danger`), instead of at its own levels. | `{ "low": { "warning": 30, "danger": 10 }, "high": { "warning": 80, "danger": 95 } }`, in the unit the reading shows, every key optional. For speed the layout file says the unit, see below. |
| `w`, `h`, `hold`, `label` | Size, "hold to send" and the tile's own name. | Already there. |

A press still sends one action, once, only when the player presses, and only on a device
whose buttons are switched on. A tile's `sends` is never changed by a theme, and the AI
connection cannot change it.

When a layout from a file has a button that sends something other than its reading's own
action ("shows Landing Gear, sends Exterior Lights"), StealthDeck shows it in plain words before
the layout is added, and again on that tile in the editor. Before it is added, StealthDeck also
lists the buttons whose own name (`label`) does not say what they are, such as "Exterior Lights"
on a button that opens the doors.

### Built-in icons

Drawn for StealthDeck, free to use and share: `landing-gear`, `lights`, `doors`, `lock`,
`unlock`, `ramp`, `shields`, `power`, `engines`, `weapons`, `missiles`, `quantum`, `radar`,
`fuel`, `heat`, `fan`, `speed`, `cruise`, `vtol`, `coupled`, `eye`, `star`, `warning`, `bolt`.

## Files

Pictures, videos and fonts sit in the theme's folder, and the file names them by their path
inside that folder, with `/` between folders: `"pictures/sunset.png"`. A path may not start
with `/`, contain `..`, or be a web address.

| Kind | Formats | Largest |
|---|---|---|
| Picture | PNG, JPEG, WebP, GIF (also moving), SVG | 40 MB, 8192 × 8192 |
| Video | MP4 (H.264 or HEVC) | 100 MB, 60 seconds |
| Font | TTF, OTF | 30 MB |

StealthDeck makes its own copy of every picture: it shrinks it to what a phone or tablet can
show (2732 points on the long side), turns SVG into a picture, and leaves out hidden details
such as where a photo was taken. Videos keep their pictures and lose those details. The
original file is not changed.

An iPhone photo saved as HEIC cannot be read yet; StealthDeck says so and how to save it as JPEG.

## A theme with its files: the `.stealthdeck` file

To give a theme to someone, StealthDeck saves it as one file ending in `.stealthdeck`. It is a
zip archive:

```
Arcade 84.stealthdeck
├── stealthdeck.json        { "stealthdeck": "pack", "version": 1, "name": "Arcade 84" }
├── themes/arcade-84.json
├── layouts/arcade-flight.json      (optional: layouts with designed buttons)
├── pictures/sunset-grid.png
└── fonts/MyFont.ttf
```

Paths in `themes/*.json` and `layouts/*.json` are counted from the top of the archive, as in
a folder. A pack holds up to 16 themes, 16 layouts and 100 files, 200 MB in all.

StealthDeck adds, with New theme › "Add from file":

- a `.stealthdeck` file;
- a theme `.json` file, with its pictures in the same folder (for people who make a theme by
  hand: put `theme.json` and a `pictures` folder side by side and choose `theme.json`). StealthDeck
  from the Mac App Store may open only the files the player chooses, so there the player also
  chooses each picture;
- text pasted from an AI chat ("Paste a theme"): StealthDeck finds the theme in the text even
  when the AI wrapped it in other words or in ``` marks. Pictures the AI drew as SVG come
  with it (a line `File: pictures/NAME.svg`, then the SVG in its own code block); StealthDeck
  lists any other pictures the theme names and lets the player choose each one.

A layout file looks like a layout in `docs/desktop-api.md`, with `"stealthdeck": "layout"`,
`name`, `size` and `tiles`, and may carry `"version": 1` as a theme does. It may also carry
`moments`, a list of the moments in which a device shows it by itself: `"combat"`, `"quantum"`,
`"landing"` and `"onFoot"`. StealthDeck passes over a word it does not know. When a tile that
shows speed has `limits`, `speedUnit` says their unit: `"m/s"` (also when it is left out),
`"km/h"` or `"mph"`. StealthDeck turns them into the unit the player chose in Settings. Each
tile needs `id`, and `field` or `sends`; `w` and `h` are 1, `hold` is false and `label` is
none unless the tile says otherwise. When `sends` is an action that is hard to undo (`v_eject`,
`v_emergency_exit`, `v_self_destruct` or `v_jettison_volatile_cargo`), `hold` is true unless the
tile says otherwise.

A theme or layout added from a file gets a new id. If its name is taken, StealthDeck adds
" 2", " 3" and so on.

## What StealthDeck says when a file is wrong

Every problem names the theme, where in the file it is and what to do, in one sentence:

- `In "Arcade 84", buttons → on → glow is 60. It can be 0 to 40.`
- `In "Arcade 84", colours → accent is "neon pink", which is not a colour StealthDeck knows. Write it like #FF3EA5.`
- `In "Arcade 84", background → file is "https://…". StealthDeck never downloads anything: put the picture in the theme's folder and write its name, such as "pictures/sunset.png".`
- `pictures/sunset-grid.png is still missing. Without it, the theme shows StealthDeck's own starfield or glass instead.`

## For AI assistants

When a player asks you for a StealthDeck theme:

1. Write one JSON object that follows this page, starting with `"stealthdeck": "theme"`.
2. Use only the keys on this page, and the built-in fonts and icons by their exact names.
3. If you make a background, write it as an SVG file of your own and tell the player to save
   it next to the theme as the `file` you named. Draw it yourself: no game screenshots,
   logos or artwork of Star Citizen, which StealthDeck must not ship or share.
4. Keep text readable: enough contrast between `text` and the tiles, and `darken` a busy
   picture by 20 to 40.

With the StealthDeck AI connection, an assistant can also save the theme straight into
StealthDeck and look at a preview of it. It can change only themes, never layouts, what a
button sends, or anything in the game.
