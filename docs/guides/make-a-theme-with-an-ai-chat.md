---
lang: en
guides: "StealthDeck guides"
unofficial: "StealthDeck is unofficial and independent. It is neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games."
website: https://stealthdeck.app/
title: Make a theme with an AI chat
order: 12
summary: Tell an AI chat such as Claude, ChatGPT or Gemini what look you want, and add its theme to StealthDeck.
---

An AI chat is a website or app where you write to an AI and it writes back, such as Claude,
ChatGPT or Gemini. It can make a whole StealthDeck theme for you from a wish such as "80s arcade
buttons" or "a green computer terminal". It can even draw the background picture.

It works with any AI chat. You copy a request from this guide, add your wish, and paste the
AI's answer into StealthDeck.

## Step 1: Copy the request

The request below tells the AI exactly how a StealthDeck theme works. Without it, the AI would
have to guess.

1. In StealthDeck, click **Help** on the left (on the Deck, under **Menu**), and open this guide.
2. Click **Copy the request**.
   The whole request is now copied. (Reading this on the web? Select all the text in the box
   below, and copy it.)

![The AI guide in StealthDeck's Help page, with the Copy the request button](images/help-ai.png)

## Step 2: Ask the AI chat

1. Open your AI chat, and start a new chat.
2. Paste the request into the message box.
3. Go to the very end of it, after "My wish:", and write what you want. For example:
   - `80s arcade buttons in pink and yellow, with a sunset behind`
   - `a green computer terminal, like in old films`
   - `soft pastel colours and big text, for my tablet`
   - `match my photo of the sea, which I will add myself` (you add the photo in Step 4)
4. Send the message.
   The AI answers with the theme in a box of code. It may also write a picture as a second box,
   with a line such as "File: pictures/sunset.svg" above it.

## Step 3: Paste the answer into StealthDeck

1. In the AI chat, copy the whole answer. Most chats have a copy button under each answer.
2. In StealthDeck, click **Themes** on the left (on the Deck, under **Menu**).
3. Click **New theme**, then **Paste a theme**.
4. Paste the answer into the box, then click **Next: Check**.
   StealthDeck finds the theme in the answer, even with the AI's other words around it. It shows
   the theme's name, and anything that is wrong.

![Paste a theme, with an AI chat's answer pasted in](images/paste-theme.png)

If StealthDeck says something is wrong, see "Ask the AI to fix it" below.

## Step 4: Add the pictures

- **Pictures the AI wrote as code** (a box that starts with `<svg`) come along by themselves,
  because you pasted the whole answer. You do nothing.
- **Any other picture** the theme uses, such as a photo of yours or a picture the AI gave you to
  download, is listed in the step **Check**. Download it first if you need to. Then click
  **Choose…** next to it, and choose the file.

When nothing is missing, click **Add to StealthDeck**.

Your new theme is now in the list. To put it on your phone, click **Devices**, click your phone,
and choose the theme under **Theme**. On the phone, choose **Custom** at the top.

## Ask the AI to fix it

If StealthDeck says something is wrong, it says what and where, in one sentence. For example:

`In "Neon Arcade", buttons → on → glow is 60. It can be 0 to 40.`

1. Copy StealthDeck's sentence.
2. Write it back to the AI chat, in the same chat: "StealthDeck says: … Please fix it."
3. Paste the new answer into StealthDeck again, with **New theme** › **Paste a theme**.

You can ask for changes in the same way: "Make the buttons rounder", "Use less pink". Each
pasted theme is added as a new theme; StealthDeck adds " 2", " 3" and so on to the name. Delete
the ones you do not want with **Delete theme**.

## Good to know

- **The AI cannot press anything in your game.** A theme only describes how things look.
  StealthDeck checks every theme and refuses anything else.
- **The AI cannot reach your computer.** A theme never makes StealthDeck download anything. Only
  what you paste and choose goes in.
- **The picture must be the AI's own work.** The request asks the AI not to copy any game's
  artwork. Before you share an AI-made picture, check the rules of your AI chat:
  see [Pictures, videos and fonts you may use and share](pictures-videos-and-fonts.md).
- **Have an AI assistant on your computer?** Claude Desktop, Claude Code and others can put a
  theme straight into StealthDeck and look at a preview, with no copying and pasting: see
  [Let an AI assistant make themes](connect-an-ai-assistant.md). They too can change only
  themes, never what a button sends.

## The request

Copy all of it. Write your wish at the very end, after "My wish:".

```request
Please make me a theme for StealthDeck. StealthDeck is a free app that shows my Star Citizen ship's readings and buttons as tiles on my phone or tablet. A theme changes only how it looks. My wish is on the last line.

HOW TO ANSWER
1. Give exactly one theme: one JSON object in one code block marked json. Only JSON in that block: no comments, no trailing commas.
2. Use only the keys below, spelt exactly. Write "colours" and "colour", never "colors" or "color". Leave out what you do not need: anything left out comes from Deep Space, StealthDeck's dark blue frosted-glass theme with stars behind.
3. Numbers are whole numbers inside their range.
4. A colour is "#RRGGBB", or "#RRGGBBAA" to make it see-through (AA: 00 invisible, FF solid).
5. A file is named by its path in the theme's folder, such as "pictures/sky.svg": no web address, no "/" at the start, no "..". StealthDeck never downloads anything.
6. If my wish needs a background picture, draw it yourself as an SVG. After the theme block, write a line "File: pictures/NAME.svg", then the whole SVG in its own code block marked svg, and use that same path as "file" in the theme. The SVG: width="1290" height="2796" with viewBox="0 0 1290 2796" (a phone standing up), no text, no scripts, no links, no outside pictures or fonts. Tiles cover the middle of the screen and the words sit on them, so keep the busy parts near the top and the bottom, or keep the whole picture calm. If you can also give files to download, offer the SVG as a file with that name. If I say I have my own picture or video, write "pictures/" and its file name instead, such as "pictures/beach.jpg" or "pictures/flight.mp4" (use kind "video" only for that); StealthDeck asks me for the file. Do not name any other file.
7. Everything must be your own work: no screenshots, logos, ship shapes, fonts or artwork from Star Citizen or any other game, film or brand.
8. Keep words readable: "text" and "off" need strong contrast (4.5 to 1 or more) with the tiles and with "ground", "dim" at least 3 to 1. With a busy picture set "darken" to 20 to 40. Make "on", "off", "moving" and "caution" clearly different from each other, and "caution" from "warning". For buttons that light up completely, use light "fill" on surface "solid" or "gradient" (on glass and outline it is only a see-through tint), and give "on" and "moving" a "textColour" that reads well on those colours.
9. After the blocks, say in one or two plain sentences what you made. If I asked for icons, name the built-in icons that would suit; I pick them in StealthDeck for each button.

THE THEME
"stealthdeck": "theme" (required). "version": 1. "name": 1 to 40 characters (required). "author": up to 60. "about": one sentence, up to 200.

"colours": an object with any of:
accent (highlights: the chosen tab, the hologram; Deep Space #62E3FF), on (things that are on, and readings within their limits; green #5BD98F), off (the word and the light of something off; soft red #EE7480), moving (something under way, such as landing gear going down; light blue #7CC4FF), caution (a reading past its warning level, such as low fuel; amber #FFC15A), warning (a reading past its danger level, and problems; red #FF5C6C), text (main text and plain values; #EEF3FF), dim (tile names, units, hints; #9AA6C0), ground (the colour behind everything; #03050C).
I read my ship by these colours. Unless my wish says otherwise, keep "on" green, "off" and "warning" red, "caution" amber or yellow and "moving" light blue, in shades that suit the theme.

"background": an object with any of:
kind: "stars", "nebula", "planet", "plain", "gradient", "picture" or "video" (Deep Space "stars"). file: the picture for "picture" or the video for "video" (needed then); a picture is PNG, JPEG, WebP, GIF or SVG, a video MP4. fit: "fill" (covers the screen), "fit" (all of it shows), "tile" (repeats) or "centre". darken: 0 to 90 (percent). blur: 0 to 40. colour: the colour of "plain", the first colour of "gradient". colour2: the second colour of "gradient". direction: "down", "up", "left", "right" or "diagonal". motion: true or false (stars drift; false saves battery).

"fonts": an object with any of:
text (words), numbers (readings), titles (the layout's name at the top): each one of the fonts that come with StealthDeck, written exactly: "Inter" (clean, modern; Deep Space text), "Space Grotesk" (modern, with character; Deep Space titles), "JetBrains Mono" (even-width numbers; Deep Space numbers), "Nunito" (soft, rounded), "Orbitron" (wide science-fiction capitals), "Press Start 2P" (80s arcade pixels), "VT323" (old computer terminal), "DSEG7" (LCD clock digits; numbers only), "Big Shoulders Stencil" (stencilled military markings). capitals: true or false (tile names in CAPITALS).

"tiles" (every tile), "buttons" (changes for tiles that can be pressed) and "readings" (changes for tiles that only show a value): each a LOOK.
"styles": up to 32 named LOOKs that I can give to one button, such as "big-red". A name is 1 to 24 small letters, digits and "-".

A LOOK is an object with any of:
surface: "glass" (see-through, blurred), "frosted" (more blur; Deep Space), "solid", "gradient", "picture", "outline" (only the edge), "none" or "metal" (dark, blasted metal with cut corners and light on its edges; a button is a key in a slot).
colour: the fill of solid, the metal of metal (never see-through), the tint of glass and frosted, the first colour of gradient. colour2: the second colour of gradient. direction: as for the background.
picture: a picture file for surface "picture" (only if you also deliver it as in rule 6).
corners: 0 (square) to 40 (pill); Deep Space 22; on metal how far they are cut, at most 16. edge: the edge line's width, 0 to 8; Deep Space 1. edgeColour: the edge line's colour.
raised: 0 (flat) to 10; makes the tile stand up like a real button, lit from the top left. shadow: 0 to 40; Deep Space 14. glow: a halo in the state's colour, 0 to 40; Deep Space 0, and 12 when on. Metal has none of the three.
light, how a button shows its state: "dot" (small light; Deep Space), "bar" (strip along the bottom), "ring" (the edge lights up), "fill" (the whole tile lights up), "line" (a line below the word: whole when on, dashes while changing, an open mark when off) or "none".
press, what a press looks like: "sink" (Deep Space), "flash", "dim" or "none".
textColour: the colour of the words and value. textSize: "small", "normal", "large" or "huge". align: "left" or "centre". font: one of the fonts above, for this look's words.
readout: "plain" (readings and state words on the tile; Deep Space) or "screen" (on a small screen set into the tile). screenColour: the colour of the small screens; #020303. lines: "none" (Deep Space) or "stealth" (saw-tooth lines on metal).
StealthDeck's own metal look, for a start: surface "metal", colour "#1F2021", corners 6, readout "screen", light "line", lines "stealth", with background kind "plain" and ground "#030404".
on, off, moving, none: a LOOK without on, off, moving and none inside, with changes while the button is on, off, changing, or has no reading.
A "fill" light, a glow and a "ring" take the state's colour from "colours": on when on, moving while changing, off when off, dim with no reading. A "colour" inside "on", "off", "moving" or "none" replaces that state's colour.

Built-in icons, for buttons: landing-gear, lights, doors, lock, unlock, ramp, shields, power, engines, weapons, missiles, quantum, radar, fuel, heat, fan, speed, cruise, vtol, coupled, eye, star, warning, bolt.

My wish:
```

## If something goes wrong

- **StealthDeck says it found no theme.** You may have copied only part of the answer. Copy the
  whole answer again, including the box of code.
- **The AI asks questions instead of answering.** Answer them, or write "Please just make the
  theme now".
- **The AI wrote "colors" instead of "colours".** StealthDeck says so. Write back: "Please use
  colours and colour, as the request says."
- **StealthDeck asks for a picture I do not have.** The AI named a picture but did not draw it.
  Ask the AI: "Please draw the picture as an SVG, as the request says." Or choose a picture of
  your own.
- **The words are hard to read.** Ask the AI: "Please make the text easier to read." Or move
  **Darken** in **Background** to the right yourself.
- **Something else.** See [If something goes wrong](if-something-goes-wrong.md).
