---
lang: nl
guides: "StealthDeck-handleidingen"
unofficial: "StealthDeck is onofficieel en onafhankelijk. Het wordt niet onderschreven of ondersteund door Roberts Space Industries of Cloud Imperium Games."
website: https://stealthdeck.app/nl/
title: Een thema maken met een AI-chat
order: 12
summary: Vertel een AI-chat zoals Claude, ChatGPT of Gemini welke look je wilt, en voeg het thema toe aan StealthDeck.
translated-from: 22dd6f1acd59eb22292c12f1e3805e359a752667
---

Een AI-chat is een website of app waar je naar een AI schrijft en die terugschrijft, zoals Claude, ChatGPT of Gemini. Zo'n chat kan een heel StealthDeck-thema voor je maken van een wens zoals ‘arcadeknoppen uit de jaren 80’ of ‘een groene computerterminal’. Hij kan zelfs de achtergrondafbeelding tekenen.

Het werkt met elke AI-chat. Je kopieert een verzoek uit deze handleiding, zet je wens erbij en plakt het antwoord van de AI in StealthDeck.

## Stap 1: Het verzoek kopiëren

Het verzoek hieronder vertelt de AI precies hoe een StealthDeck-thema werkt. Zonder dat zou de AI moeten raden.

1. Klik in StealthDeck links op **Help** (op het Deck onder **Menu**) en open deze handleiding.
2. Klik op **Verzoek kopiëren**. Het hele verzoek is nu gekopieerd. (Lees je dit op het web? Selecteer dan alle tekst in het vak hieronder en kopieer die.)

![De AI-handleiding op de pagina Help van StealthDeck, met de knop Verzoek kopiëren](../images/help-ai.png)

## Stap 2: De AI-chat vragen

1. Open je AI-chat en begin een nieuwe chat.
2. Plak het verzoek in het berichtvak.
3. Ga helemaal naar het eind, na ‘My wish:’ (mijn wens), en schrijf wat je wilt. Bijvoorbeeld:
   - `arcadeknoppen uit de jaren 80 in roze en geel, met een zonsondergang erachter`
   - `een groene computerterminal, zoals in oude films`
   - `zachte pastelkleuren en grote tekst, voor mijn tablet`
   - `passend bij mijn foto van de zee, die ik zelf toevoeg` (de foto voeg je toe in stap 4)
4. Verstuur het bericht. De AI antwoordt met het thema in een codevak. Misschien schrijft hij ook een afbeelding als tweede vak, met een regel zoals ‘File: pictures/sunset.svg’ erboven.

## Stap 3: Het antwoord in StealthDeck plakken

1. Kopieer in de AI-chat het hele antwoord. De meeste chats hebben een kopieerknop onder elk antwoord.
2. Klik in StealthDeck links op **Thema's** (op het Deck onder **Menu**).
3. Klik op **Nieuw thema** en dan op **Thema plakken**.
4. Plak het antwoord in het vak en klik op **Volgende: Controleren**. StealthDeck vindt het thema in het antwoord, ook als er andere woorden van de AI omheen staan. Het toont de naam van het thema, en alles wat er mis is.

![Thema plakken, met het antwoord van een AI-chat erin geplakt](../images/paste-theme.png)

Zegt StealthDeck dat er iets mis is, lees dan ‘De AI vragen het te herstellen’ hieronder.

## Stap 4: De afbeeldingen toevoegen

- **Afbeeldingen die de AI als code schreef** (een vak dat begint met `<svg`) komen vanzelf mee, omdat je het hele antwoord hebt geplakt. Je hoeft niets te doen.
- **Elke andere afbeelding** die het thema gebruikt, zoals een eigen foto of een afbeelding die de AI je liet downloaden, staat in de stap **Controleren**. Download hem eerst als dat nodig is. Klik dan ernaast op **Kiezen…** en kies het bestand.

Ontbreekt er niets meer, klik dan op **Toevoegen aan StealthDeck**.

Je nieuwe thema staat nu in de lijst. Wil je het op je telefoon, klik dan op **Apparaten**, klik op je telefoon en kies het thema onder **Thema**. Kies op de telefoon bovenaan **Op maat**.

## De AI vragen het te herstellen

Zegt StealthDeck dat er iets mis is, dan zegt het wat en waar, in één zin. Bijvoorbeeld:

`In ‘Neon Arcade’, buttons → on → glow: 60. Het kan 0 tot 40 zijn.`

1. Kopieer de zin van StealthDeck.
2. Schrijf die terug naar de AI-chat, in dezelfde chat: ‘StealthDeck zegt: … Los dit alsjeblieft op.’
3. Plak het nieuwe antwoord opnieuw in StealthDeck, met **Nieuw thema** › **Thema plakken**.

Zo kun je ook om wijzigingen vragen: ‘Maak de knoppen ronder’, ‘Gebruik minder roze’. Elk geplakt thema wordt als nieuw thema toegevoegd; StealthDeck zet ‘ 2’, ‘ 3’ enzovoort achter de naam. Verwijder de thema's die je niet wilt met **Thema verwijderen**.

## Goed om te weten

- **De AI kan niets in je spel indrukken.** Een thema beschrijft alleen hoe dingen eruitzien. StealthDeck controleert elk thema en weigert al het andere.
- **De AI kan niet bij je computer.** Een thema laat StealthDeck nooit iets downloaden. Alleen wat jij plakt en kiest, komt erin.
- **De afbeelding moet eigen werk van de AI zijn.** Het verzoek vraagt de AI geen artwork van een spel te kopiëren. Lees de regels van je AI-chat voor je een AI-afbeelding deelt: lees [Afbeeldingen, video's en lettertypen die je mag gebruiken en delen](pictures-videos-and-fonts.md).
- **Heb je een AI-assistent op je computer?** Claude Desktop, Claude Code en andere kunnen een thema meteen in StealthDeck zetten en een voorbeeld bekijken, zonder kopiëren en plakken: lees [Laat een AI-assistent thema's maken](connect-an-ai-assistant.md). Ook zij kunnen alleen thema's veranderen, nooit wat een knop verstuurt.

## Het verzoek

Kopieer het helemaal. Schrijf je wens helemaal aan het eind, na ‘My wish:’.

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

## Als er iets misgaat

- **StealthDeck zegt dat het geen thema heeft gevonden.** Misschien heb je maar een deel van het antwoord gekopieerd. Kopieer het hele antwoord opnieuw, met het codevak erbij.
- **De AI stelt vragen in plaats van te antwoorden.** Beantwoord ze, of schrijf ‘Maak het thema nu gewoon, alsjeblieft’.
- **De AI schreef ‘colors’ in plaats van ‘colours’.** StealthDeck zegt dat. Schrijf terug: ‘Gebruik alsjeblieft colours en colour, zoals het verzoek zegt.’
- **StealthDeck vraagt om een afbeelding die ik niet heb.** De AI noemde een afbeelding maar tekende hem niet. Vraag de AI: ‘Teken de afbeelding alsjeblieft als SVG, zoals het verzoek zegt.’ Of kies een eigen afbeelding.
- **De woorden zijn moeilijk te lezen.** Vraag de AI: ‘Maak de tekst alsjeblieft beter leesbaar.’ Of schuif zelf **Verdonkeren** in **Achtergrond** naar rechts.
- **Iets anders.** Lees [Als er iets misgaat](if-something-goes-wrong.md).
