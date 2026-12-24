---
lang: en
guides: "StealthDeck guides"
unofficial: "StealthDeck is unofficial and independent. It is neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games."
website: https://stealthdeck.app/
title: Set up the game
order: 1
summary: Switch on the game settings StealthDeck needs, whether it runs on your gaming PC or on another computer.
---

StealthDeck reads what Star Citizen tells it about your ship and your character, and presses
game controls when you press a button. The game does that only when you switch it on. These
settings are all in one place in the game.

The first time StealthDeck starts, a setup wizard goes through these steps one at a time and
checks each one. It also asks whether StealthDeck may warn you out loud: see
[Voice warnings](voice-warnings.md). In the wizard, and later in Settings, **Try it without the game**
shows StealthDeck with made-up readings; nothing is sent to a game. To go through the wizard again:
**Settings › Setup checks › Go through the setup again**.

## The game's settings

On the gaming PC, start Star Citizen and open **Options › Comms, FOIP, VR & Head Tracking**.
Scroll to the end of the list.

1. **Game Telemetry: Yes.** StealthDeck needs this for everything. The game then makes a
   passphrase, which StealthDeck finds by itself on the same PC.
2. **Game Telemetry Actions: Yes.** Needed for buttons that press controls, such as the
   landing gear or the lights. It is off at first. Without it, StealthDeck still shows your
   readings, but its buttons can't press anything.
3. **Local Services Access: External.** Only when StealthDeck runs on another computer, such
   as a Mac or a laptop, or when you
   [connect your phone straight to the game](connect-without-the-pc.md). Otherwise, leave it
   at Local Only.

Then load into the game world and take a seat in your ship: your readings show then. In the
game's menu and on its loading screens there is nothing to show yet.

## StealthDeck checks them all the time

Settings › Setup checks shows each check, and a bar at the top of the window says when one
fails, with the one thing to do. When StealthDeck is in the background, it tells you once with
a system notification (Settings › Notifications switches that off). A closed game is no reason
for one: only the bar shows it.

Your phones and tablets show the same warning at the top of their screen. It goes away by
itself once the check works. A small lock on their buttons means that they press nothing yet:
tap one, and it says why.

While a check fails, its title says so, such as "The game does not answer".

| Check | When it fails |
|---|---|
| The game answers | The game is not running, Game Telemetry is off, or (from another computer) Local Services Access is Local Only or the firewall blocks it. |
| The game accepts the passphrase | The passphrase changed, for example after Regenerate in the game. On the gaming PC, StealthDeck picks up the new one by itself; on another computer, type it again. |
| Buttons can press game controls | Shows "Not confirmed yet" until you first press a button: the game doesn't say whether Game Telemetry Actions is on. It works once the game carries out a press. |
| Phones and tablets can connect | Sharing is off while phones or tablets are paired: switch it on under Devices. Or this computer has no home network, or another program uses StealthDeck's port: see [If the phone cannot connect](phone-cannot-connect.md). |

StealthDeck never presses anything to find out: it only looks at what the game already says.

## StealthDeck on another computer

StealthDeck can run on another computer of your home network, such as a Mac, a Linux PC or a
laptop, and read the game on the gaming PC.

1. On the gaming PC, set the three settings above, with **Local Services Access: External**.
2. When Windows asks, let Star Citizen through the firewall on **private** networks. If you
   missed the question: Windows Security › Firewall & network protection › Allow an app
   through firewall › Star Citizen › Private.
3. In StealthDeck on the other computer, open **Settings › Where the game runs**. If it asks,
   choose **On another computer on my home network** (a Mac doesn't ask: the game can't run
   there). Type the gaming PC's name or address (such as `GAMING-PC` or `192.168.1.20`) and
   click **Use this address**. To find the address on the gaming PC, open Windows Settings ›
   Network & internet, click Properties below the name of your network, and look for IPv4
   address: four numbers with dots. The port is 2942 unless you changed it in the game; then add
   it, as in `192.168.1.20:3000`. StealthDeck checks at once whether the gaming PC answers
   there.
4. Type the game's passphrase once: in the game, the **Game Telemetry Passphrase** button
   copies it, but only on the gaming PC. To read it, paste it into Notepad there (no need to
   save), then type it into StealthDeck. The eye button beside the field shows what you typed.
   StealthDeck keeps it in that computer's key store (on a Mac, the Keychain).

**On a Mac**, macOS asks once whether StealthDeck may find devices on local networks. Click
**Allow**: that is how it reaches the gaming PC, and your phones and tablets. If you clicked
Don't Allow, open **System Settings › Privacy & Security › Local Network** and switch StealthDeck
on.

StealthDeck reads only a game on your own network: an address on the internet is refused.

**The game's own warning.** The connection between the two computers is not encrypted.
Another device on your network could read the passphrase and your telemetry, and, with Game
Telemetry Actions on, press controls in your game. Use this only on a network you trust, such
as your home Wi-Fi, and never on public Wi-Fi.

## On Linux

Star Citizen is made for Windows. Some players run it on Linux with Wine or Proton. The maker
of the game says nothing about either, so a new version of the game can change how well this
works.

**The game runs on this Linux computer.** Choose **On this computer**, and leave **Local
Services Access** at Local Only. Start the game: StealthDeck finds it while it runs, and reads the
passphrase from the game's own settings.

**The game runs on another computer.** Follow "StealthDeck on another computer" above. If that
computer runs Linux too and has a firewall, open TCP port 2942 on it for your home network.

**Where the passphrase is kept.** When you type the passphrase, StealthDeck keeps it in your
system's keyring, such as GNOME Keyring or KWallet. If there is none, or it stays locked,
StealthDeck says so and asks for the passphrase each time it starts. It never writes it to a file.
