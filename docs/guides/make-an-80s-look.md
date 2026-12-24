---
lang: en
guides: "StealthDeck guides"
unofficial: "StealthDeck is unofficial and independent. It is neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games."
website: https://stealthdeck.app/
title: Make an 80s look, step by step
order: 11
summary: Make a chunky 80s arcade console with pixel letters and buttons that light up, only by clicking.
---

In this guide you make a theme like "Arcade 84": chunky raised buttons that light up pink,
pixel letters, LCD-clock numbers, and a neon sunset behind it all. You only click and type
colour codes. It takes about 15 minutes.

**In a hurry?** The finished Arcade 84 theme comes with StealthDeck. Click **Themes**, click
**Arcade 84**, and put it on your phone straight away. To change it, click **Make a copy**
and change the copy.

You need nothing else: the neon sunset picture comes with StealthDeck too.

## Part 1: Start a new theme

1. Click **Themes** on the left (on the Deck, under **Menu**).
2. Click **New theme**, then **Start from Deep Space**.
   A theme called "New theme" appears. It looks like Deep Space.
3. Click the pencil next to the name "New theme".
4. Type `My Arcade` and press Enter.

![The Themes page with the new theme open](images/themes-page.png)

## Part 2: Colours

Find **Colours**. Type each code below in the box beside its colour.

| Colour | Type this |
|---|---|
| **Highlights** | `#FF3EA5` (hot pink) |
| **Things that are on** | `#3DF2A0` (neon mint) |
| **Things that are off** | `#FF7A93` (soft pink-red) |
| **Things that are changing** | `#5CD3FF` (neon sky blue) |
| **Readings to watch** | `#FFD23F` (sunny yellow) |
| **Problems and danger** | `#FF5A4E` (red) |
| **Text** | `#FFF4E0` (warm white) |
| **Names and units** | `#B8A6D9` (lilac) |
| **Behind everything** | `#140A24` (night purple) |

The preview is already looking warmer.

## Part 3: The background

1. Find **Background**.
2. Click **Picture**.
   You see the pictures that are already in StealthDeck.
3. Under **Pictures in StealthDeck**, click `sunset-grid.png`.
   The neon sunset appears behind the tiles. (To use a picture of your own instead, click
   **From this PC…**, on a Mac **From this Mac…**, and choose it.)
4. Click **Fill the screen**.
5. Move **Darken** to 30.
   The sunset gets a little darker, so the words stay easy to read.

## Part 4: Fonts

1. Find **Fonts**.
2. Next to **Words**, choose **Press Start 2P**.
   The letters turn into square pixels.
3. Next to **Numbers**, choose **DSEG7**.
   The readings look like an LCD clock.
4. Switch on **Write names in CAPITALS**.

## Part 5: Chunky tiles

This is where the glass goes away. Find **Tiles**, and set:

1. **Surface**: click **Solid**.
   The tiles are no longer see-through.
2. **Colour**: type `#2A1E3F` (deep purple).
3. **Corners**: 4. Almost square, like a real arcade button.
4. **Edge**: 2.
5. **Edge colour**: type `#000000` (black).
6. **Raised**: 6.
   The tiles now stand up like real buttons, with light from the top left.
7. **Shadow**: 0.
8. **State light**: click **Whole tile**.
   A button that is on will light up completely.
9. **When pressed**: click **Sink**.
   A press pushes the button in.
10. **Text size**: choose small. Pixel letters are wide.

## Part 6: Buttons that light up

Find **Buttons**. It has tabs for each state.

1. Click the tab **On**.
2. **Colour**: type `#FF3EA5` (hot pink).
3. **Text colour**: type `#140A24` (night purple), so the words read well on the pink.
4. **Glow**: 18.
   A button that is on now glows like a neon sign.
5. Click the tab **Moving**.
6. **Colour**: type `#5CD3FF` (neon sky blue).
7. **Text colour**: type `#140A24`.

![The Buttons part of the theme editor, with the On tab open](images/theme-editor-buttons.png)

## Part 7: Readings

Readings are the tiles you cannot press, such as speed. Make them look like a screen instead
of a button. Find **Readings**, and set:

1. **Surface**: click **Outline**.
   Only the edge of the tile is drawn, over a dark pane that lets the sunset through.
2. **Raised**: 0.
3. **Edge colour**: type `#B8A6D9` (lilac).

## Part 8: A big red button (if you like)

A style is a look with a name that you can give to single buttons.

1. Click **More: named styles**.
2. Click **Add a style**, type `big-red` and press Enter.
3. **Colour**: type `#C8102E` (red).
4. **Corners**: 40. The button turns round.
5. Click the tab **On**, and set **Colour** to `#FF2A44` (bright red).

## Part 9: Design the landing gear button

1. Click **Layouts** on the left (on the Deck: **Custom**, then **Add or remove tiles**, then **All layouts**).
2. Click the layout **Flight**, then click **Make a copy**.
3. Click the landing gear button.
   The panel **Design this button** opens.
4. Under **Words**, type `DOWN` for **On**, `UP` for **Off** and `WAIT` for **Moving**.
5. Under **Icon**, click **Choose icon**, and click the landing gear.
6. Under **Second reading**, choose the radar altitude.
   The button now also shows how high you are above the ground.
7. Under **Style**, choose `big-red`.

## Part 10: Put it on your phone

1. Click **Devices** on the left (on the Deck, under **Menu**).
2. Click your phone.
3. Under **Theme**, click **My Arcade**.
4. Add your copy of the Flight layout to the phone's layouts on the same page.
   On the phone, choose **Custom** at the top: it now looks like an 80s arcade console.

## What you made

Your theme now matches the Arcade 84 example. If you are curious, this is the theme as text:
everything you clicked, written down. You never need to type it.

```json
{
  "stealthdeck": "theme",
  "name": "My Arcade",
  "colours": {
    "accent": "#FF3EA5", "on": "#3DF2A0", "off": "#FF7A93", "moving": "#5CD3FF",
    "caution": "#FFD23F", "warning": "#FF5A4E", "text": "#FFF4E0", "dim": "#B8A6D9",
    "ground": "#140A24"
  },
  "background": { "kind": "picture", "file": "pictures/sunset-grid.png", "fit": "fill", "darken": 30 },
  "fonts": { "text": "Press Start 2P", "numbers": "DSEG7", "capitals": true },
  "tiles": {
    "surface": "solid", "colour": "#2A1E3F", "corners": 4, "edge": 2, "edgeColour": "#000000",
    "raised": 6, "shadow": 0, "light": "fill", "press": "sink", "textSize": "small"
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

To learn what each line means, see [Write a theme by hand](write-a-theme-by-hand.md).

## More looks to try

The same steps make very different looks. StealthDeck's examples include:

- **Green Screen**: an old computer terminal. VT323 letters, phosphor green on black, tiles
  that are only an outline, and fine scanlines behind.
- **Hangar Switch**: chunky army hardware. Big Shoulders Stencil letters, olive and amber,
  raised switches with a light bar.
- **Flat Night**: flat and quiet. Plain cards on one dark colour, no glass and no picture.

## If something goes wrong

- **My change is not in My Arcade.** You opened a theme that comes with StealthDeck, so your
  change went into a copy of that one. Click **Themes**, then click **My Arcade** in the list.
- **The numbers show strange shapes.** DSEG7 is for **Numbers** only. Check that **Words** is
  set to Press Start 2P.
- **The words are cut off.** Set **Text size** in **Tiles** to small, or use shorter words for
  your buttons.
- **The buttons do not light up when on.** Check that **State light** in **Tiles** is set to
  **Whole tile**.
- **The sunset is hard to see, or the words are hard to read.** Move **Darken**: to the left
  shows more sunset, to the right makes the words clearer.
- **The landing gear button is not round and red.** Check that the phone uses **My Arcade**
  and that the button's **Style** is `big-red`.
