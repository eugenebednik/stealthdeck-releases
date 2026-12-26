---
lang: en
guides: "StealthDeck guides"
unofficial: "StealthDeck is unofficial and independent. It is neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games."
website: https://stealthdeck.app/
title: The MFDs
order: 3
summary: What the square screens of a fighter jet show, how to arrange them, give one a window of its own, or press them with a USB frame.
---

MFDs are the square screens with buttons around them that you know from fighter jets. To see them,
choose **MFDs** at the top of the Deck, on your computer, phone or tablet. To go back, choose **Glass
panel** or **Custom**. MFDs can also lie over those two: see
[Change the Glass panel](change-the-glass-panel.md).

## How an MFD works

Each MFD is a square screen with five buttons on each side.

- **The bottom row picks the page.** The last button is **MENU**, which lists every page.
- **The buttons on the other sides press controls.** Beside each button is its name, such as
  **GEAR**, and under it the control's state in the game, such as **DOWN**. Green means on,
  red means off, light blue means it is moving. **---** in grey means your ship does not have
  that control, or the game is not sending it.
- **A box around a name** means that control is on, or that page is shown.
- **The two rockers in the corners** make the screen darker or brighter (**BRT**) and the
  labels dimmer or brighter (**SYM**).

The buttons press controls only while buttons are on: click **Switch buttons on** at the top of the
Deck.

The pages:

| Page | What it shows | Its buttons |
|---|---|---|
| **FLT** | Heading, speed, altitude, radar altitude, vertical speed, G-force, the climb angle and the turn rate. | GEAR, VTOL, CPLD (coupled flight), CRZ (cruise), LIM (speed limiter) |
| **SYS** | Power: power plants, coolers, life support, sensors, gravity, shield emitters. Hydrogen fuel, quantum fuel and boost. | ENG, WPN, SHLD (power to each), SHIP (ship power), LITE, DOOR, LOCK, LAMP (light amplification) |
| **SHLD** | Each shield face and the hull. | PWR (shield power) |
| **WPN** | Weapon preset, master mode, weapons ready, decoys and noise. | GMBL (gimbal lock), STAG (staggered fire), PREC (precision lines), PIP (single pip), PWR (weapon power) |
| **QT** | Quantum travel: its state, spool, calibration, destination, time left, distance and fuel. | none |
| **IFCS** | Every flight assist, on or off. | CPLD, ESP, GSAFE, GCMP (gravity compensation), CRZ, LIM, PROX, STAB, CORE, WIND |
| **BIO** | Your health, oxygen, hunger, thirst, heart rate, temperatures, gravity, air pressure, and whether you can breathe the air. | none |
| **CHK** | StealthDeck's setup checks. Only on the computer: a phone or tablet has no such page. | none |

The game sends no pitch or roll. So the FLT page shows the **climb angle** (FPA), worked out
from your speed and vertical speed, and the **turn rate**, worked out from how fast your
heading changes.

Speed shows in the unit you chose in **Settings › Units**: m/s unless you chose km/h or mph.
From 100,000 m/s on it is in km/s, or in miles per second (mi/s) if you chose mph.

**Two looks**: open **Themes** and find **MFDs on this computer**, below the list. **Stealth** is grey
and calm, **Green** is like the screens of an older jet.

## The caution lights

Above the MFDs are ten caution lights, the game's own warnings: power, weapons, thrusters, shields,
cooling, quantum drive, radar, proximity, hit and missile. A light is dark
while all is well. It turns amber for a minor problem and red for a major one. StealthDeck can
also say these out loud: see [Voice warnings](voice-warnings.md).

## Arrange the MFDs

- **Move one**: drag the strip above it. An outline shows where it lands. Let go on another MFD, and
  the two change places. Or click the strip and use the arrow keys.
- **Change its size**: click **−** or **+** in its strip, or drag its bottom-right corner. The MFDs
  beside it make room.
- **Add one**: click **Add an MFD**, at the top right. The Deck holds up to 8.
- **Remove one**: click the **×** in its strip. It asks once more.
- **Start over**: click **Put the MFDs back**, at the bottom. All of them stand as they did at first.
  Those in windows of their own come back too. Their pages stay. You see the button once you have moved
  an MFD, changed its size or given it a window of its own.

The MFDs always line up, and none covers another. An MFD in a window of its own leaves an empty
place on the Deck: it moves the same way. Hold **Shift** with the arrow keys to move or resize four
times as far. StealthDeck keeps the MFDs where you left them.

## An MFD in its own window

Click the **arrow** in an MFD's strip to move the MFD into a window of its own.
Put that window anywhere: on another monitor, or beside the game. StealthDeck keeps it where you
left it, and opens it there again next time.

To put the MFD back where it came from, click **Put it back** at the top of its window. You can also
drag the window back:

- It came from the Deck on your computer: drag it over the empty place it left there.
- It came from a second screen, such as the XENEON EDGE: drag it anywhere onto that screen.

The place lights up. Let go, and the MFD is back. On Linux, only the button does it.

Click **MFD windows and USB frames**, at the bottom of the Deck. **MFDs in windows of their own** lists
each one:

- **Always on top** keeps the window over the others, the game too. It is on at first.
- With **Always on top** on, choose what a click on it does:
  - **Buttons work, game keeps focus**: its buttons work while you play. The game keeps your keys
    and mouse. With the mouse: hold the game's key for its mouse pointer, click a button, let go of
    the key. Then it happens. On a touchscreen, just tap.
  - **Display only**: clicks go through it, to the game behind. To move the window again,
    switch back to **Buttons work**.
- **Bring it back** puts the MFD back where it came from. Closing its window does the same.

The game shows windows over itself only when it runs **Borderless** or **Windowed** (in its
Graphics settings). In **Fullscreen**, the game covers every window. On a Mac, such a window
stays over your other programs, on every desktop and over full-screen ones too, and clicking its
buttons never takes the keyboard from the program you are in.

On Linux, windows stay on top on most desktops. If yours does not allow it, StealthDeck says so
above the list, with what to install. A few desktops that place all windows themselves, such as
Sway, may still decide differently.

## A USB MFD frame

A USB MFD frame, such as the Thrustmaster MFD Cougar, can press the buttons of an MFD on the
Deck: its twenty buttons around the edge press the twenty around the MFD.

1. Plug the frame in. On the Deck, choose **MFDs**, click **MFD windows and USB frames** at the bottom, then
   **Set up an MFD frame**.
2. Press any button on the frame. StealthDeck finds which frame it is.
3. Pick the MFD it presses.
4. Press the frame's top left button, then its bottom right one, as the drawing shows. Most
   frames number their buttons the usual way, and StealthDeck then knows all twenty. If yours
   does not, StealthDeck lights each button in turn: press it, or choose **No button here**.

A button beside an MFD changes its page or presses its control, as a click on it would. It
presses controls only while buttons are on for the Deck. The game keeps its keys and mouse: you
can press while you fly. If the frame's buttons also do something in the game's own controls,
clear them there, or one press does two things. (If the frame is plugged into another computer
than the game's, such as a Mac, there is nothing to clear: the game doesn't see it.)

**On Linux**, a few systems don't let programs read game controllers. The .deb of StealthDeck
takes care of that. If that is not enough, the wizard shows one command: copy it,
paste it into a terminal, press Enter and type your password. From then on, whoever is signed
in at this computer may read its game controllers. The wizard goes on by itself.

Beside each frame, **Presses** picks another MFD, **Teach again** learns its buttons again,
and **Remove** forgets it.

## On your phone or tablet

1. In the StealthDeck app, tap **MFDs** at the top.
2. Pick which MFD to show. A phone shows one at a time; a tablet shows all three side by side
   when they fit, or two.
3. Tap the buttons along the bottom of an MFD to change its pages. **MENU** lists them all.

The buttons beside each MFD show the state of the control they press. They press it in the
game only when buttons are on for that phone or tablet: switch them on under **Devices** in
StealthDeck on your computer. (If the phone is connected
[straight to the game](connect-without-the-pc.md), switch them on in the app's own Settings.)
One tap, one press. If the buttons show a small lock, tap one: it says why.

**MFDs on this device**, on the same screen, changes their look there. Which MFDs show, their pages and their
look stay on that phone or tablet, apart from the Deck on your computer.
