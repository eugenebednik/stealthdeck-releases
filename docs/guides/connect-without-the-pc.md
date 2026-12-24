---
lang: en
guides: "StealthDeck guides"
unofficial: "StealthDeck is unofficial and independent. It is neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games."
website: https://stealthdeck.app/
title: Connect your phone straight to the game
order: 19
summary: Use the app on a phone or tablet without StealthDeck on your computer, step by step, and see what this way cannot do.
---

The phone and tablet app can connect in two ways:

- **Through StealthDeck on your computer.** Everything works, the connection is encrypted, and all you
  type is a 6-digit code. This is the way we recommend.
- **Straight to the game.** You install nothing on the PC. You change two settings in the game
  and type its passphrase into the app.

This guide is about the second way. You can switch between the two at any time.

## Before you start

Sit at your gaming PC with the phone in your hand, and start Star Citizen. The phone and the PC
must be on the same home network.

**The game's own warning.** This connection is not encrypted. Another device on your network
could read the passphrase and your telemetry, and, with Game Telemetry Actions on, press controls
in your game. Use it only on a network you trust, such as your home Wi-Fi, and never on public
Wi-Fi.

**One point is open.** The game's terms for apps like this one keep your telemetry on your own
device and on "connected local peripherals". No document says whether a phone or tablet on your
home network counts as one. Through StealthDeck on your computer, the game talks only to that computer.

## Set it up

The app goes through these steps one at a time.

1. In the app, tap **Connect straight to the game**. Read the warning, then tap **I understand,
   continue**.
2. In the game, open **Options › Comms, FOIP, VR & Head Tracking** and scroll to the end of the
   list. Set **Game Telemetry** to **Yes**. To press controls from the phone too, also set **Game
   Telemetry Actions** to **Yes**.
3. In the same list, set **Local Services Access** to **External**. When Windows asks, let Star
   Citizen through the firewall on **private** networks.
4. Type the gaming PC's address. To find it on the PC, open Windows Settings › Network &
   internet, click Properties below the name of your network, and look for IPv4 address: four
   numbers with dots, such as `192.168.1.20`. Tap **Look for the game**. If the phone asks
   whether StealthDeck may find devices on your network, allow it.
5. In the game, click **Game Telemetry Passphrase**. That copies it. Paste it into Notepad on the
   PC to read it, and type it into the app. The eye button hides what you typed. Tap **Connect**.
6. Tap **Show my screens**.

From now on the app connects by itself whenever the game runs. Load into the game world and take a
seat in your ship: your readings show then. In the game's menu there is nothing to show yet.

## Switch the buttons on

At first, the app only shows your ship's state, and its buttons have a small lock. To press
controls too, tap the menu at the top left. That opens the app's Settings. Then tap **Switch
buttons on**. In the game, **Game Telemetry Actions** must be set to **Yes** too. One tap then
presses the control once in your game. StealthDeck never presses anything by itself.

## What only StealthDeck on your computer can do

The three decks work straight to the game too: **Glass panel**, **MFDs** and **Custom**. For these
things you need StealthDeck on your computer:

- Themes. Straight to the game, the app always has the Matte metal look. Your own looks and
  backgrounds need StealthDeck on your computer too.
- New screens, and buttons with your own words and icons. Straight to the game, you can still add
  tiles to the app's own screens, move them and change their size.
- Screens shared between your devices. Straight to the game, each device keeps its own.
- The XENEON EDGE and USB MFD frames.

## If it does not connect

| The app says | What to do |
|---|---|
| Nothing answers at the address | Check that the game runs, that Game Telemetry is Yes and Local Services Access is External, and that the PC still has this address: it can change from day to day. The phone must not be on a guest Wi-Fi. Windows must let Star Citizen through its firewall on private networks. |
| Something answers, but it isn't the game | Another program uses that address. Check the four numbers. If you changed the port in the game, add it, as in `192.168.1.20:3000`. |
| The game didn't accept the passphrase | The game may have made a new one. Click **Game Telemetry Passphrase** in the game again and type the new one. The app never tries a refused one twice. |
| StealthDeck isn't allowed on your local network | Tap **Open Settings**, allow it for StealthDeck, then come back to the app. |

## Change it, or stop

Open Settings in the app and go to **How this device connects**:

- **Change the address**, when the PC has a new one.
- **Type a new passphrase**, after you made a new one in the game.
- **Use my computer's StealthDeck instead**. The device then forgets the game's passphrase.
- **Disconnect from the game**. The device forgets the address and the passphrase. Your screens
  stay. You see this only on a device that is not paired with a computer.

StealthDeck keeps the passphrase in the device's secure store and sends it only to the game. A
backup of the phone never carries it to another device.
