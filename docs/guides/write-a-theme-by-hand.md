---
lang: en
guides: "StealthDeck guides"
unofficial: "StealthDeck is unofficial and independent. It is neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games."
website: https://stealthdeck.app/
title: Write a theme by hand
order: 14
summary: Write a theme as a short text file with your pictures next to it, and add it to StealthDeck.
---

A theme is a short text file. If you like to type, you can write one yourself in a simple text
editor, such as Notepad on Windows. This guide shows you how.

## Words you will meet

- **File:** one thing saved on your computer, such as a photo or a text. It has a name, such as
  `theme.json`.
- **Folder:** a place on your computer that holds files, like a drawer.
- **JSON:** a way of writing settings as text. Names and words go in "quotes", a `:` comes
  after each name, a `,` comes between two settings, and `{ }` curly brackets hold a group of
  settings together.

## Step 1: Make a folder

1. On your computer, make a new folder, for example on your desktop. Call it `My Theme`.
2. Inside it, make another folder called `pictures`.
3. Put your background picture into the `pictures` folder, for example `sunset.png`.

Your folder now looks like this:

```
My Theme
├── theme.json        (you write this in Step 2)
└── pictures
    └── sunset.png
```

## Step 2: Write the theme

These steps are for Windows. On another computer, only the text editor is different:

- **Mac**: open **TextEdit**, and first click **Format** › **Make Plain Text**. Type the
  theme you see below, then save it as `theme.json` in your `My Theme` folder. If TextEdit asks
  which ending to use, click **Use .json**.
- **Linux**: use any text editor, and save the file as `theme.json` in your `My Theme` folder.

On Windows:

1. Open **Notepad**.
2. Type or copy the smallest theme:

   ```json
   {
     "stealthdeck": "theme",
     "name": "Hot Pink",
     "colours": { "accent": "#FF3EA5" }
   }
   ```

   The first two lines are the only ones a theme needs. Everything you leave out stays as in
   Deep Space, one of the themes in StealthDeck. This theme only makes the highlights hot pink.
3. Click **File** › **Save as**.
4. Open your `My Theme` folder.
5. Next to "Save as type", choose **All files**.
6. Type `theme.json` as the file name.
7. Next to "Encoding", choose **UTF-8**, and click **Save**.

## Step 3: Add it to StealthDeck

1. In StealthDeck, click **Themes** on the left (on the Deck, under **Menu**).
2. Click **New theme**, then **Add from file**.
3. Open your `My Theme` folder, click `theme.json`, and click **Open**.
   StealthDeck shows the step **Check**: the theme's name, and anything that is wrong.
   Or, instead of steps 2 and 3, drag `theme.json` onto the StealthDeck window and let go.
4. Click **Add to StealthDeck**.
   Your theme is now in the list.

StealthDeck finds the pictures in the folder next to `theme.json` by itself.

**StealthDeck from the Mac App Store** can't do that: Apple lets an app from there open only the
files you choose. In the step **Check**, click **Choose…** beside each picture, and choose it.

## A full theme, with a picture

Here is a theme with almost everything. Change the values to your liking.

```json
{
  "stealthdeck": "theme",
  "version": 1,
  "name": "Sunset Console",
  "author": "Your name",
  "about": "Raised buttons that glow pink, on my own sunset photo.",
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
  "background": { "kind": "picture", "file": "pictures/sunset.png", "fit": "fill", "darken": 30 },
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

What the parts mean:

- **`colours`**: the nine colours. See [Change the colours](change-the-colours.md).
- **`background`**: what is behind the tiles. `"file"` is the picture's name inside your theme
  folder: `pictures/sunset.png`. `"darken": 30` makes it 30% darker.
- **`fonts`**: the letters. Write a font's name exactly as in [Choose fonts](choose-fonts.md).
- **`tiles`**: how every tile looks. `"surface": "solid"` takes the glass away. `"raised": 6`
  makes the tiles stand up like real buttons.
- **`buttons`**: changes for the tiles you can press. What is inside `"on"` applies only
  while a button is on.
- **`readings`**: changes for the tiles that only show a value.
- **`styles`**: looks with a name, which you can give to single buttons under **Style**.

Every key, every value and every range is in
[The theme file, in full](../themes.md).

## Rules that are easy to miss

- Write `colours` and `colour`, not `colors` and `color`.
- Put a `,` between two settings, but not after the last one in a group.
- Use straight quotes `"`, not curly ones `“ ”`. Notepad uses straight quotes; some word
  processors do not, so do not write a theme in Word.
- Write pictures with `/` between folders: `pictures/sunset.png`. Never a web address, and never
  a path that starts with `C:` or `/`.
- Numbers have no quotes: `"darken": 30`, not `"darken": "30"`.

## Make changes

To change your theme, change `theme.json` in your text editor, save it, and add it again with
**Add from file**. StealthDeck adds it as a new theme and puts " 2" after the name. Delete the old
one with **Delete theme**.

Or change the rest by clicking in StealthDeck: it is a normal theme now.

## A helper for people who like tools

Free editors such as Visual Studio Code can check a theme while you type. They use the file
[theme.schema.json](../theme.schema.json) in StealthDeck's documentation. In Visual Studio Code, open the settings,
search for "json schemas", and connect `theme.json` to that file. The editor then underlines
mistakes and explains every setting when you point at it.

## If something goes wrong

- **StealthDeck says something is wrong.** It names the theme, the place and what to do, such as
  `In "Sunset Console", buttons → on → glow is 60. It can be 0 to 40.` Fix that place in
  the file, save, and add the file again.
- **StealthDeck says the file is not a theme, or cannot read it.** Check the commas, the
  quotes and the curly brackets. A missing `,` or an extra `,` before `}` is the most common
  mistake.
- **StealthDeck says a picture is still missing, or that it could not read it.** Check that the
  picture is in the `pictures` folder, and that its name in `theme.json` is exactly the same, with
  capital letters too. Or click **Choose…** beside the picture, and choose it: in StealthDeck from the
  Mac App Store, that is the only way.
- **I cannot find theme.json in the file window.** Notepad may have saved it as
  `theme.json.txt`. Save it again with "Save as type" set to **All files**. On a Mac, its name may
  end in `.txt`: save it again, and click **Use .json**.
- **Something else.** See [If something goes wrong](if-something-goes-wrong.md).
