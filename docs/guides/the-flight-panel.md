---
lang: en
guides: "StealthDeck guides"
unofficial: "StealthDeck is unofficial and independent. It is neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games."
website: https://stealthdeck.app/
title: The flight panel
order: 10
summary: Your speed, Mach in a planet's air, the G-force on a dial, and your climb, altitude, heading and boost, on one tile.
---

The flight panel is a tile for flying. It shows your speed large, with the readings that go
with it around it. The Flight, Command deck, Full deck and Wide deck layouts already have one.
You can add it to any layout of your own.

It only shows. Pressing it never sends anything to the game.

This tile is for your own screens, under **Custom**. The Glass panel shows the same on its **Flight**
page already.

## What it shows

- **Speed**, large, in metres per second (m/s), as the game shows it. To see it in km/h or
  mph instead, see **Show speed in km/h or mph** below. From 100,000 m/s on it changes to km/s,
  or to miles per second (mi/s) if you chose mph, so that the number stays short: 59,958 km/s.
- **≈ Mach** under the speed, only in a planet's air. In space there is no air, so there is no
  Mach. The game does not send the speed of sound, so StealthDeck uses the speed of sound in
  Earth's air at sea level (343 m/s). That is why it says **≈**: it is close, not exact.
- **0.20 c** in place of Mach, at a very high speed, in space too. It is your speed as a part of
  the speed of light (c): 0.20 c is a fifth of it. It shows from 0.01 c on.
- **The dial** is the G-force on your body now. The white mark on the dial is the highest
  G-force since the game last reset it (**Peak**). The dial has no fixed end: it goes to 10 G,
  and further as soon as you pull more. When you fly gently again it goes back, so that small
  G-forces stay easy to read. The mark of a higher peak then waits at the end of the dial, and
  its number stays written below.
- **The row at the bottom**, on a tile two cells tall:
  - **Vertical Speed**, with **▲** when you climb and **▼** when you descend.
  - **Altitude** above sea level, near a planet.
  - **Boost**: what is left of your boost. The bar turns red when the game says it is critical.
  - **Heading**, near a planet.

Each reading shows only while the game sends it. In deep space you mostly see the speed and
the dial.

## Sizes

- **Two cells wide, two tall**: everything above.
- **Two cells wide, one tall**: the speed, Mach and the dial.
- **One cell**: the speed and Mach.

## Add it to a layout

1. Click **Layouts** on the left (on the Deck: **Custom**, then **Add or remove tiles**, then **All layouts**).
   Click a layout of your own.
2. Under **Add a tile**, click **Readings**, then find **Flight panel** under **Flight**.
   Click **+**, or drag it onto the screen.

## Show speed in km/h or mph

1. Click **Settings** on the left (on the Deck, under **Menu**).
2. Under **Units**, choose **Kilometres per hour (km/h)** or **Miles per hour (mph)**.

Speed changes everywhere at once: in this window and on your phones and tablets. If you set
**Colours by level** on a speed tile, its numbers are changed to the new unit for you, so
amber at 250 m/s becomes amber at 900 km/h.

A phone or tablet that connects straight to the game has its own choice: open Settings in the app,
and look under **Units**.
