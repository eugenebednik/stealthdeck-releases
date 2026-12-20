# Nightdeck

Nightdeck shows your ship's readings from Star Citizen on your phone or tablet, live, and
turns them into buttons you can press: landing gear, lights, doors, shields and more. You
choose what each screen shows and how it looks: liquid glass, a chunky 80s console, or a look
you make yourself.

Nightdeck is free. It is unofficial and independent. It is neither endorsed nor supported by
Roberts Space Industries or Cloud Imperium Games.

**How-to guides:** <https://eugenebednik.github.io/nightdeck-releases/>

## Before you install: what Nightdeck does

- **A program for your gaming PC (Windows).** It reads the game's telemetry through Star
  Citizen's own Game Telemetry service, on the same PC, and passes it to your phones and
  tablets.
- **Apps for iPhone, iPad and Android.** They show the readings and the buttons. They are on
  their way to the App Store and Google Play.
- **Buttons press only what you press.** One press on your phone sends one action to the
  game, once. Nothing is ever sent on its own: not on a timer, not in a loop, not because a
  reading changed. A phone's buttons stay off until you switch them on for that phone.

## What Nightdeck cannot do

- It works only inside your home network. It cannot reach your game over the internet.
- It needs Game Telemetry switched on in Star Citizen. To press controls, Game Telemetry
  Actions must be on too.
- It does not read the game's memory or change the game's files. It reads one setting, the
  telemetry passphrase in your game profile, so that it can connect.
- The game decides. When the game refuses a press, Nightdeck tells you, and does not try again.

## Your data

- **Telemetry stays at home.** Your readings go only from the game to the Nightdeck program on
  your PC, and from there to the phones and tablets you paired, over your home network,
  encrypted. Nothing is uploaded. There is no account, no tracking and no advertising.
- **On your PC,** Nightdeck keeps your layouts, themes, pictures and the keys of the devices you
  paired, in its own folder (`%APPDATA%\com.eugenebednik.nightdeck`). If you type the telemetry
  passphrase into Nightdeck, Windows keeps it in its Credential Manager. It stays until you
  delete it: remove a device in Nightdeck, or uninstall Nightdeck and delete that folder.
- **Updates:** the PC program asks this page whether there is a newer version. That request
  carries no readings and nothing about you beyond what any visit to GitHub carries.
- **Themes you share** are files you send yourself. Nightdeck removes hidden details from
  pictures, such as where a photo was taken.
- **The AI connection** is off until you switch it on. An AI assistant you connect can read and
  change your themes, and nothing else: no readings, no devices, no buttons. What it reads may
  be sent to that AI's service, under that service's own terms.

## Download

Download the newest `Nightdeck_…_x64-setup.exe` from
[Releases](https://github.com/eugenebednik/nightdeck-releases/releases/latest) and run it.
Windows shows the publisher as Eugene Bednik. Nightdeck then updates itself when a new version
comes out.

## Help and contact

- **Questions and problems:** [open an issue](https://github.com/eugenebednik/nightdeck-releases/issues)
  on this page. Never post your telemetry passphrase.
- **Privacy:** contact through [eugenebednik.com](https://eugenebednik.com).
