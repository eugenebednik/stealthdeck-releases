---
lang: en
guides: "StealthDeck guides"
unofficial: "StealthDeck is unofficial and independent. It is neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games."
website: https://stealthdeck.app/
title: General ship info
order: 9
summary: Your ship at a glance, with scales for shields and hull and its basic data below. On foot, it shows you.
---

General ship info is the main tile about your ship. It draws the ship as a glowing wireframe,
with a scale for its shields, a scale for its hull and its basic data below. On foot, it draws
you. The Flight, Command deck, Full deck and Wide deck layouts already have it. You can add it
to any layout of your own.

It only shows. Pressing it never sends anything to the game.

This tile is for your own screens, under **Custom**. The Glass panel shows the same on its **Flight**
page already.

## What it shows in a ship

- **The outer scale** is your shields, in light blue. **The inner scale** is the hull, in
  yellow. Both fill from left to right, and turn red at 25% or less.
- **Hull** is the ship's overall health, as the game sends it: all its parts together. The game
  does not send armor on its own, so there is no scale for it.
- **The ring around the ship** shows each side of your shields, brighter when that side is
  full. A side flashes red when it is hit.
- **The ship** leans into its turns and tips its nose up as you climb or down as you dive. The
  words under it say so, such as **Turning left 18°/s**. It turns redder as its health drops.
- **Hit** and **Missile** blink in the corner when the game warns of incoming fire or a missile.
- **The basic data** is speed, altitude, heading, hydrogen fuel, quantum fuel and master mode.
  It shows when the tile is three rows tall.

In quantum travel, stars stream past the ship. The two numbers make room for your destination
and the time left, and then for **Arrived**.

The ship is the same simple shape for every ship in the game: StealthDeck may not use the
game's own ship models. A ground vehicle shows as a rover, and a hover bike or boat as a
low hull.

## What it shows on foot

- **Your body** turns slowly. It fills with red from the feet up as your health drops. The
  game does not say where you were hit, so the red shows how hurt you are, not where.
- **Your heart rate** is at the bottom, and a light on the chest beats with it.
- When you are **downed**, the body lies down. When you are **dead**, it dims and says
  **Dead** until you respawn.

## Add it to a layout

1. Click **Layouts** on the left (on the Deck: **Custom**, then **Add or remove tiles**, then **All layouts**).
   Click a layout of your own.
2. Under **Add a tile**, **General ship info** has its own place at the top, with its picture.
   Click **+**, or drag it onto the screen.

It starts two cells wide and three tall. Make it smaller, and it leaves out the basic data but
keeps the ship and the two scales.

## If it shows "Waiting for the game"

StealthDeck is not getting readings from the game. Check the bar at the top of the window: it
says what is wrong, such as the game not running or Game Telemetry being off. If it stays that
way, see [If something goes wrong](if-something-goes-wrong.md).

If you asked your phone or computer for less motion, the ship holds still: it still turns
red and shows the words, but it does not lean or spin. **Hit** and **Missile** then show without
blinking.
