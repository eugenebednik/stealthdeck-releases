# StealthDeck

**Your ship's cockpit, on a second screen.** StealthDeck is a free companion app for Star Citizen. It reads the game while you fly and shows your ship live: speed, altitude, shields, hull, fuel, quantum travel and more. Its buttons show whether a control is on or off, and press it in the game when you press them.

### More pictures, and everything it does: [stealthdeck.app](https://stealthdeck.app)

![StealthDeck's Glass panel on a wide touchscreen: speed 179 m/s, 2.2 G, the ship with its shields and hull, fuel, heading, and two rows of switches with their states in green and red.](pictures/glass-panel.jpg)

*The Glass panel on a Corsair XENEON EDGE, on the way down to a planet.*

**StealthDeck is unofficial and independent. It is neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games.**

## What it is

StealthDeck is a program for your computer. It runs beside the game and shows a deck on any screen you have: in a window, on a second monitor, or on a touchscreen. An app for iPhone and iPad is in the App Store, and one for Android is coming.

It gets its readings from Game Telemetry, a setting in Star Citizen that you switch on yourself. It changes no game files, and it knows only what the game tells about you and your own ship.

The deck has three modes, and you can change between them at any time:

- **Glass panel.** A finished panel, ready to use: the picture above. It has a page for flying, one for your ship's systems, and one for when you are on foot.
- **MFDs.** The square displays of a fighter jet, up to eight of them. Each one can also have a window of its own, over the game or on another monitor.
- **Custom.** Tiles that you arrange yourself with drag and drop. It comes with nine looks, and you can make your own.

It comes in 11 languages: English, Français, Español, Deutsch, Nederlands, 한국어, 日本語, Русский, Українська, 简体中文 and 繁體中文.

### MFDs

![StealthDeck's window in the mode MFDs: heart rate, ten caution lights and gravity at the top, and three square displays below for flight, quantum travel and shields.](pictures/mfds.jpg)

### Custom, in four of its looks

<p>
<img src="pictures/look-arcade-84.jpg" width="49%" alt="The same tiles in the look Arcade 84: pink buttons on a purple sunset.">
<img src="pictures/look-aurora.jpg" width="49%" alt="The same tiles in the look Aurora: dark blue glass with green lights.">
<img src="pictures/look-hangar-switch.jpg" width="49%" alt="The same tiles in the look Hangar Switch: olive green metal.">
<img src="pictures/look-green-screen.jpg" width="49%" alt="The same tiles in the look Green Screen: bright green on black.">
</p>

### It counts down your quantum travel

Over the game, or on another screen. The words at the end are yours to change.

<p>
<img src="pictures/travel-countdown.png" width="49%" alt="The travel window: 6 minutes and 31 seconds to QV Breaker Station BRK-425, 13 percent done, you arrive at 9:42 AM.">
<img src="pictures/travel-arrived.png" width="49%" alt="The travel window after the trip: Arrived at QV Breaker Station BRK-425.">
</p>

### It warns you

A warning flashes on every screen: low altitude, pull up, collision, missile and more. StealthDeck can also say it out loud, in your language and with voices of its own, from a fighter jet's cockpit to a friendly copilot. The voice stays off until you switch it on.

<p>
<img src="pictures/warning-low-altitude.png" width="49%" alt="An MFD that warns: Low altitude, ground in 48 seconds.">
<img src="pictures/warning-pull-up.png" width="49%" alt="An MFD that warns: Pull up, with a red cross over the whole display.">
</p>

More from a real flight is on the website: [stealthdeck.app/gallery](https://stealthdeck.app/gallery/#real-flight).

### On your phone and tablet

<p>
<img src="pictures/phone-glass-panel.jpg" width="32%" alt="The Glass panel on an iPhone.">
<img src="pictures/phone-mfds.jpg" width="32%" alt="An MFD on an iPhone.">
<img src="pictures/phone-travel.jpg" width="32%" alt="Quantum travel on an iPhone, with the way done, the time left and the fuel.">
</p>

## Download

Open the [newest release](https://github.com/eugenebednik/stealthdeck-releases/releases/latest). Under **Assets**, pick the file for your computer:

| Your computer | File |
|---|---|
| Windows | the one that ends in `x64-setup.exe` |
| Mac (macOS 13 or later) | the one that ends in `universal.dmg` |
| Ubuntu, Debian and others that use `.deb` files, with an Intel or AMD processor | the one that ends in `.deb` |

The game itself runs on Windows. StealthDeck can run on the same PC, or on another computer in your home that reads the game over your home network.

On Windows, you can also get StealthDeck from the [Microsoft Store](https://apps.microsoft.com/detail/XP9CMNN86V5CMD), free.

The app for iPhone and iPad is in the [App Store](https://apps.apple.com/app/id6851238557), free (not in France yet). The app for Android is still being tested. [stealthdeck.app](https://stealthdeck.app/get/) shows what is out.

## Before you install it

- **What it does.** It reads the telemetry that the game offers, and shows it. When you press a button, it asks the game to press that one control. It never presses anything by itself.
- **What it needs.** Game Telemetry switched on in the game's options. StealthDeck shows you where, step by step, the first time you open it.
- **What it can't do.** It shows only what the game tells. It knows nothing about other players, and it does not change the game or its files.
- **Where your data goes.** Your readings stay on your own devices, on your home network: from the game to StealthDeck, and from there to the phones and tablets you paired. StealthDeck never sends them to the internet, to me or to other players, and there is no account. Between StealthDeck and your paired phones and tablets the connection is encrypted. When StealthDeck runs on another computer than the game, or a phone connects straight to the game, that connection is the game's own, and it is not encrypted: use it only on a home network you trust.
- **What it uses the internet for.** To look for a new version of StealthDeck and get it, and to send a report you wrote about a problem, only when you press Send. A report never holds your game's readings. On Windows, Microsoft's WebView2 draws StealthDeck's window, and it sends Microsoft data about itself. You can read all of it in the [privacy policy](https://stealthdeck.app/privacy).
- **The terms.** By installing or using StealthDeck, you agree to its [terms of use](https://stealthdeck.app/terms/). Please read them before you install it.

## Help

- [How-to guides](https://eugenebednik.github.io/stealthdeck-releases/), in 11 languages.
- Something doesn't work, or you have an idea: tell me on the [Feedback page](https://stealthdeck.app/feedback/). Only I can read it. Please don't open an issue here for it: everyone can read those.
- Questions, also about your data, licences and source code: write to me on the [Contact page](https://stealthdeck.app/contact/).

---

Star Citizen is a trademark of Cloud Imperium Rights LLC. All other names belong to their owners. StealthDeck is not made or endorsed by Corsair.
