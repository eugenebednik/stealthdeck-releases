---
lang: en
guides: "StealthDeck guides"
unofficial: "StealthDeck is unofficial and independent. It is neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games."
website: https://stealthdeck.app/
title: Design a button
order: 8
summary: Give one button its own name, words, icon and colours, a second reading, and choose what it sends.
---

Every button of your own tiles, under **Custom**, can have a design of its own. The landing gear
button can say DOWN and UP, show a little landing gear picture, glow red, and show your height
above the ground as well.

A button's design belongs to a **layout**, not to a theme. That is why you design buttons on
the Layouts page.

## Open a button's design

1. Click **Layouts** on the left (on the Deck: **Custom**, then **Add or remove tiles**, then **All layouts**).
2. Click a layout.
   If it comes with StealthDeck, your first change goes into your own copy of it, and StealthDeck
   opens the copy.
3. Click the button you want to design, on the screen in the middle of the page.
   A panel called **Design this button** opens.

![The Design this button panel, with the landing gear button chosen](images/design-this-button.png)

## What you can change

Change only what you want. Everything you leave alone stays as it was.

### Name

**Name** is the button's own name, such as "Gear". It can be up to 24 letters long. Leave it
empty to use StealthDeck's name.

### Words

**Words** are what the button says in each state:

- **On**, such as DOWN for the landing gear.
- **Off**, such as UP.
- **Moving**, while it is changing, such as WAIT.

Each word can be up to 12 letters long. Leave one empty to keep StealthDeck's own word.

### Icon

An icon is a small picture on the button.

- Click **Choose icon** and click one of StealthDeck's icons, such as the landing gear.
- Or click **Use my own picture…** and choose a small picture of your own. A simple shape on a
  see-through background works best, such as a PNG or SVG file.

### Second reading

**Second reading** adds a second, smaller reading to the button. For example, the landing gear
button can also show your radar altitude: how high you are above the ground. Click it and
choose a reading from the list.

### Style

**Style** gives the button a named look from the phone's theme, such as the round "big-red"
button in the Arcade 84 theme. If the phone's theme has no style with that name, the button
simply looks like the others.

### Own colours

**Own colours** gives this one button colours of its own, for example yellow when the lights
are on. These colours win over the theme.

### Colours by level

For a reading that is a number, such as speed, fuel or hull, **Colours by level** says when the
tile turns amber and when it turns red. Type the levels in the reading's own unit, such as m/s
or %:

- **Too low**: amber at or below one number, red at or below a lower one. For fuel or hull.
- **Too high**: amber at or above one number, red at or above a higher one. For speed or
  temperature.

Leave a box empty for no level there. The tile also says **LOW** or **HIGH** beside its name,
so you can tell without the colour.

Some readings come with levels already: CIG's for fuel, health and oxygen, and StealthDeck's own
for hull and shields. The boxes show them. Change them for this one tile, or click **Use
StealthDeck's own levels** to go back. Speed and altitude have none: they stay white until you
type some, because ships differ too much for one number to fit.

StealthDeck checks each box as you type. It tells you if something is not a number, or if red
would come before amber.

### What it sends

**What it sends** is what happens in the game when you press the button.

- **Its own action** is the usual choice. The button does what it shows: the landing gear
  button moves the landing gear.
- You can also choose any other game action from the list, by its name. This works even for
  actions that have no reading in StealthDeck.
- **Nothing (only shows)** makes the button show its reading without sending anything.

The list of game actions comes from the game. If the list is empty, start Star Citizen and let
StealthDeck connect to it.

## Your buttons stay safe

- **One press sends one action, once.** StealthDeck never presses anything by itself: not on a
  timer, and not because a reading changed.
- **Buttons are off until you switch them on.** Every new phone or tablet can only show
  readings. To let it press buttons, click **Devices**, click the phone, and switch on
  **Press controls in the game**.
- **The game must allow it too.** In Star Citizen, open Options › Comms, FOIP, VR & Head
  Tracking, and set Game Telemetry Actions to Yes.
- **StealthDeck warns you when a button sends something different from what it shows.** For
  example: "shows Landing Gear, sends Exterior Lights". You see this on the button in the
  editor, and before a layout from a file is added. That is fine if you meant it. If you did
  not, set **What it sends** back to **Its own action**.
- **A theme can never change what a button sends.** Only you can, here.
- **For buttons you do not want to press by mistake,** switch on **Hold to send**. Then the
  phone sends the action only after you hold the button down for 1.5 seconds. It is on from the
  start for a new button that ejects you, leaves the ship in an emergency, blows it up or throws
  its cargo out.

## If something goes wrong

- **My change went into a copy.** The layout comes with StealthDeck, so it stays as it is. Your
  change is in your own copy, which StealthDeck opened.
- **My words are cut off.** Use shorter words, or make the tile two columns wide.
- **The button shows a small lock on my phone and does nothing.** Buttons are off for that phone. Click
  **Devices**, click the phone, and switch on **Press controls in the game**.
- **I press, but nothing happens in the game.** Check the game's setting: Options › Comms,
  FOIP, VR & Head Tracking › Game Telemetry Actions: Yes.
- **The style does not show.** The phone's theme has no style with that name. Choose another
  theme for the phone, or add the style to its theme.
- **The list in What it sends is empty.** StealthDeck is not connected to the game. Start Star
  Citizen and wait a moment.
- **A button shows a warning.** It sends something different from what it shows. Set **What
  it sends** to **Its own action** if that was not your plan.
