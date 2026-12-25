---
lang: en
guides: "StealthDeck guides"
unofficial: "StealthDeck is unofficial and independent. It is neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games."
website: https://stealthdeck.app/
title: If something goes wrong
order: 3
summary: What to do when StealthDeck shows no readings, when a button does nothing, or when a message says that something is wrong.
---

Find what you see below, and what to do about it. The most common problems come first.

## StealthDeck shows nothing from the game

- **A bar at the top says something is wrong.** It names the one thing to do, and goes away by
  itself once that works. Your phones and tablets show the same bar. See
  [Set up the game](set-up-the-game.md).
- **It says "Connected", but shows no readings.** Load into the game world and take a seat in
  your ship: your readings show then. In the game's menu and on its loading screens there is
  nothing to show yet.
- **It worked until the game was updated.** This version of StealthDeck may not be able to read the
  new version of the game. Look for a new version of StealthDeck: in **Settings**, click **Check for
  updates**. If there is none yet, look again in a few days.
- **My own tiles are not there.** They are under **Custom**. Choose it at the top of the Deck, or of
  the app on your phone or tablet.

## A button does nothing

- **In the Deck on your computer.** Its buttons are off at first. Click **Switch buttons on** at
  the top of the Deck. See [The Deck on your computer](the-deck.md).
- **On a phone or tablet, the buttons show a small lock.** Tap one: it says why. The buttons of a
  new phone or tablet are off at first. In StealthDeck on your computer, open **Devices**, click the
  phone or tablet, and switch on **Press controls in the game**. If it connects straight to the
  game, the switch is in the app's own Settings: see
  [Connect your phone straight to the game](connect-without-the-pc.md).
- **The buttons are on, but nothing happens in the game.** In Star Citizen, open Options › Comms,
  FOIP, VR & Head Tracking, and set Game Telemetry Actions to Yes. Until a press works, Settings ›
  Setup checks says "Not confirmed yet" for buttons, and so do the phone's own Settings.
- **The button says HOLD.** Hold it down for a second and a half. A short press does nothing there, on
  purpose.

## Messages about a theme file

These come up when you add a theme with **New theme** › **Add from file** or **Paste a theme**. Each one names
the theme first, then the place in the file. The arrows `→` show the way to that place: for
example, `buttons → on → glow` means "inside buttons, inside on, the glow".

### A number is too big or too small

`In "Arcade 84", buttons → on → glow is 60. It can be 0 to 40.`

**What it means:** the number is outside what StealthDeck can draw.
**What to do:** change it to a number inside the range the message gives. Numbers are whole
numbers, without quotes.

| Setting | From | To |
|---|---|---|
| `corners` | 0 (square) | 40 (pill) |
| `edge` | 0 | 8 |
| `raised` | 0 (flat) | 10 |
| `shadow` | 0 | 40 |
| `glow` | 0 | 40 |
| `darken` | 0 | 90 |
| `blur` | 0 | 40 |

### A colour StealthDeck does not know

`In "Arcade 84", colours → accent is "neon pink", which is not a colour StealthDeck knows. Write it like #FF3EA5.`

**What it means:** colours are written as a code, or as one of the colour names of the web.
**What to do:** write a `#` and six numbers or letters from A to F, such as `#FF3EA5`. Colour
names such as `"hotpink"` or `"black"` work too. See
[Change the colours](change-the-colours.md).

### A web address

`In "Arcade 84", background → file is "https://…". StealthDeck never downloads anything: put the picture in the theme's folder and write its name, such as "pictures/sunset.png".`

**What it means:** a theme never makes StealthDeck fetch anything from the internet, so a web
address cannot work.
**What to do:** download the picture yourself (if you may use it), put it into the theme's
`pictures` folder, and write its name: `"pictures/sunset.png"`. A name may also not start with
`/` or `C:`, and may not contain `..`.

### A picture that is not there yet

`pictures/sunset-grid.png is still missing. Without it, the theme shows StealthDeck's own starfield or glass instead.`

**What it means:** the theme names a picture, but the picture did not come with it. This is
normal for a theme pasted from an AI chat.
**What to do:** choose the picture when StealthDeck asks. If you do not have it, ask whoever made
the theme for it, or choose a picture of your own.

### A word StealthDeck does not know

**What it means:** the file has a setting that is not part of a theme, often a spelling
mistake. StealthDeck says which word it is.
**What to do:** check the spelling against [The theme file, in full](../themes.md). The most
common one: write `colours` and `colour`, not `colors` and `color`. StealthDeck gives you that
hint itself.

### StealthDeck cannot read the file at all

**What it means:** the text is not written the way a theme must be: often a missing or extra
comma, a missing quote, or a missing curly bracket.
**What to do:** look near the place StealthDeck names. Put a `,` between two settings but not
after the last one in a group. Use straight quotes `"`. See
[Write a theme by hand](write-a-theme-by-hand.md).

### StealthDeck found no theme in pasted text

**What it means:** the pasted text has no theme in it.
**What to do:** copy the AI chat's whole answer again, including the box of code. See
[Make a theme with an AI chat](make-a-theme-with-an-ai-chat.md).

## Pictures, videos and fonts

| Problem | What to do |
|---|---|
| StealthDeck says it cannot read an iPhone photo (HEIC). | Save the photo as JPEG first. See "Photos from an iPhone" in [Use your own picture or video as the background](background-picture-or-video.md). |
| The picture is too big. | Use one of at most 40 MB and at most 8192 × 8192 dots. |
| The video is too big or too long. | Use an MP4 video of at most 100 MB and at most 60 seconds. |
| The video is not taken. | It must be MP4 (H.264 or HEVC). Many video apps can save as MP4. |
| The font is not taken. | It must be a `.ttf` or `.otf` file of at most 30 MB. `.woff` files do not work. |
| StealthDeck will not delete a picture, video or font. | A theme or layout still uses it; StealthDeck says which. Choose something else there first, then delete it. |
| The numbers show strange shapes. | DSEG7 has only digits. Use it for **Numbers**, not **Words**. |

## Limits

StealthDeck keeps things to sizes a phone can show well.

| What | Limit |
|---|---|
| A theme's or layout's name | 1 to 40 characters |
| Who made a theme (`author`) | up to 60 characters |
| A theme's sentence about itself (`about`) | up to 200 characters |
| A button's own name | up to 24 characters |
| A button's own words (On, Off, Moving) | up to 12 characters each |
| Named styles in one theme | up to 32; a name is 1 to 24 small letters, digits and `-` |
| Tiles on one layout | up to 48 |
| Layouts (tabs) on a phone | 1 to 5 |
| Layouts (tabs) on a tablet | 1 to 6 |
| Phones and tablets paired with one computer | up to 8. To pair another, remove one under Devices. |
| One `.stealthdeck` file | up to 16 themes, 16 layouts, 100 pictures, videos and fonts, and 200 MB in all |

## When you close the window

On Windows, and on Linux where StealthDeck has an icon next to the clock, it keeps running for your
phones and tablets after you close its window. To quit it, right-click that icon (on Windows it
may be behind the small arrow there) and choose **Quit StealthDeck**.

On a Mac it keeps running too. To see the window again, click StealthDeck in the Dock. To quit it,
click its icon in the menu bar at the top of the screen and choose **Quit StealthDeck**.

On Linux without that icon, StealthDeck asks each time you close the window: **Keep running** or
**Quit**. To see the window of a StealthDeck that keeps running, start StealthDeck again.

## In the theme editor

- **My change went into a copy.** The theme comes with StealthDeck, so it stays as it is. Your
  change is in your own copy, which StealthDeck opened.
- **StealthDeck says "on" and "changing" look too alike.** Pick a colour for changing that is
  further from the colour for on.
- **The words are hard to read.** Make the words lighter on a dark screen, or darker on a light
  one. With a picture behind, move **Darken** to the right.
- **A theme I added is called "Arcade 84 2".** A theme with that name was already there.
  Nothing was replaced. Rename one of them, or delete the one you do not want.
- **A theme does not do what you want.** Start again from a theme that works. Click a theme that
  comes with StealthDeck, click **Make a copy**, and change one thing at a time. Then you see
  straight away which change causes the problem.

## On the Layouts page

- **A button has a warning on it.** It sends something different from what it shows. If you
  did not mean that, open **Design this button** and set **What it sends** to **Its own
  action**.

## On the phone

This part is for a phone or tablet paired with StealthDeck on your computer. If yours connects
straight to the game, see [Connect your phone straight to the game](connect-without-the-pc.md).

- **The phone still shows the old look.** Open **Devices**, click the phone, and check its
  **Theme**. Check that the phone is connected.
- **The background does not move.** In StealthDeck on your computer, open **Themes**, click the
  theme the phone uses, and switch on **Moving background** under **Background**. If the theme
  comes with StealthDeck, the change goes into your own copy: open **Devices**, click the phone, and
  choose the copy as its **Theme**. A phone that is set to reduce motion keeps the background
  still.
- **The battery runs down fast.** Switch off **Moving background**, in the same place.
- **A button shows a small lock, or does nothing.** See "A button does nothing" at the top of this
  page.
- **The app speaks another language than I want.** It speaks the language of StealthDeck on your
  computer. To choose one for this phone only, tap the menu at the top left. That
  opens its Settings. Then tap **Change the language** under **Language**.
- **A button's style does not show.** The phone's theme has no style with that name. The
  button then looks like the others.
- **The phone cannot connect at all.** See [If the phone cannot connect](phone-cannot-connect.md).

## Voice warnings

- **I hear nothing.** See "You hear nothing?" in [Voice warnings](voice-warnings.md).
- **It speaks the wrong language.** The F/A-18 and F-16 styles always speak English: pick another one
  under **How it talks**. The others speak the language you chose for StealthDeck.
- **I hear every warning twice.** Your computer and a phone both speak. Switch one off, under
  **Settings › Voice warnings** on that device.

## The problem file

When something goes wrong inside StealthDeck, it writes a line about it into a small text file,
`stealthdeck-problems.txt`. To see the file, open this page in StealthDeck, under **Help**, and click
**Show the problem file** at the end. The folder with the file opens.

- **What it says.** When something went wrong, and in which part of StealthDeck. Nothing from the
  game goes in, nothing you typed, and no passphrase, names or addresses.
- **Who sees it.** Only you. The file stays on your computer, and StealthDeck never sends it. When
  someone helps you with a problem, you can show it to them if you like.
- **How big it gets.** It stays small: the oldest lines go by themselves. You can also delete the
  file at any time.
