---
lang: en
guides: "StealthDeck guides"
unofficial: "StealthDeck is unofficial and independent. It is neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games."
website: https://stealthdeck.app/
title: Change the colours
order: 4
summary: Pick your own colours for buttons that are on, for words, and for the screen behind them.
---

A theme has nine colours. Each one has its own job, such as "buttons that are on" or "the
words". This guide shows you how to change them.

A theme changes your own tiles: choose **Custom** at the top of the Deck, or of the app, to see them.
The Glass panel and the MFDs keep their own look.

## Change a colour

1. Click **Themes** on the left (on the Deck, under **Menu**).
2. Click your theme in the list.
   If it says **Comes with StealthDeck**, your first change goes into your own copy of it, and StealthDeck opens the copy.
3. Find **Colours**. It is the first part of the theme editor.
   You see the nine colours. Each one says what it is for.
4. Click the colour you want to change.
   A colour picker opens.
5. Pick a new colour. Or, without the picker, type a colour code such as `#FF3EA5` in the box
   beside the colour.
   The phone preview on the page changes straight away.
6. Change any other colour the same way.
   StealthDeck saves each change as you make it.

![The Colours part of the theme editor, with nine colours and what each one is for](images/theme-editor-colours.png)

## The nine colours

| In StealthDeck | What it colours | In a theme file | In Deep Space |
|---|---|---|---|
| **Highlights** | The chosen tab, the hologram, and the bar of a reading without levels | `accent` | `#62E3FF` cyan |
| **Things that are on** | Buttons that are on, and readings within their levels (on metal, those have the colour **Text**) | `on` | `#5BD98F` green |
| **Things that are off** | The word and the light of something that is off | `off` | `#EE7480` soft red |
| **Things that are changing** | Something under way, such as landing gear going down, or quantum travel | `moving` | `#7CC4FF` light blue |
| **Readings to watch** | A reading past its warning level, such as fuel below half | `caution` | `#FFC15A` amber |
| **Problems and danger** | A reading past its danger level, and problems such as "no connection" | `warning` | `#FF5C6C` red |
| **Text** | The main words, and readings without levels | `text` | `#EEF3FF` white |
| **Names and units** | Tile names, units and hints | `dim` | `#9AA6C0` grey-blue |
| **Behind everything** | The colour behind everything | `ground` | `#03050C` almost black |

You only need the names in the third column if you write a theme as text. When you click,
StealthDeck shows plain words instead.

## What the colours tell you

In Deep Space, and in every theme that keeps these colours:

- **Green**: on, or fine.
- **Red**: off, or in danger. Act now.
- **Amber**: worth watching, such as fuel below half.
- **Light blue**: something is under way, such as the landing gear going down or a quantum jump.
- **White**: a plain reading, such as your speed. On metal, also a number within its levels.

A reading turns amber at its warning level and red at its danger level. The word **LOW** or
**HIGH** then appears beside its name, so you can tell even without the colour. The levels come
from CIG's game (fuel: amber at 50%, red at 20%), from StealthDeck for hull and shields (amber at
50%, red at 25%), or from you: see [Design a button](design-a-button.md) to set levels for one
tile, such as a speed you don't want to pass.

While your ship's power is off, StealthDeck doesn't warn about 0% fuel or shields, and it doesn't
warn about shields you switched off in NAV mode.

## What is a colour code?

A colour code is a `#` and six numbers and letters, such as `#FF3EA5` (hot pink).

- The first two say how much red, the next two how much green, the last two how much blue.
- `00` means none and `FF` means the most. So `#000000` is black and `#FFFFFF` is white.

You do not have to work them out. Pick a colour in StealthDeck's colour picker, or search the web
for "colour picker" and copy the code it shows.

## Tips for colours that work

- **Words must be easy to read.** Use light words on a dark screen, or dark words on a light
  screen. Hold your phone at arm's length: can you still read the smallest words?
- **"On", "off" and "changing" must look different, and so must "watch" and "danger".** If
  two of them are close, you cannot tell them apart at a glance. StealthDeck tells you when two
  look too alike.
- **Check in the dark, too.** Many people play in a dark room. Very bright colours can dazzle.
- **Got a picture?** StealthDeck can pick colours from your background picture for you. It keeps
  green, red, amber and light blue as they are, so they still mean the same. See
  [Use your own picture or video as the background](background-picture-or-video.md).

## Colours for one button only

A single button can have colours of its own, such as a big red button for the landing gear.
See [Design a button](design-a-button.md).

## If something goes wrong

- **My change went into a copy.** The theme comes with StealthDeck, so it stays as it is. Your
  change is in your own copy, which StealthDeck opened. To give it a name, click the pencil next
  to its name.
- **StealthDeck does not take my colour code.** Write `#` and then six numbers or letters from A
  to F, such as `#62E3FF`. No spaces.
- **The words are hard to read.** Make the `text` colour lighter on a dark screen, or darker
  on a light screen. If you have a picture behind the tiles, move **Darken** to the right.
- **My phone still shows the old colours.** Open **Devices**, click your phone, and check that
  this theme is chosen under **Theme**. On the phone, choose **Custom** at the top.
