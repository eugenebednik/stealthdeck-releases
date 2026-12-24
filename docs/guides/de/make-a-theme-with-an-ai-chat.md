---
lang: de
guides: "StealthDeck-Anleitungen"
unofficial: "StealthDeck ist inoffiziell und unabhängig. Es wird weder von Roberts Space Industries noch von Cloud Imperium Games befürwortet oder unterstützt."
website: https://stealthdeck.app/de/
title: Ein Design mit einem KI-Chat erstellen
order: 12
summary: Sag einem KI-Chat wie Claude, ChatGPT oder Gemini, welches Aussehen du willst, und füg sein Design zu StealthDeck hinzu.
translated-from: 22dd6f1acd59eb22292c12f1e3805e359a752667
---

Ein KI-Chat ist eine Website oder App, in der du einer KI schreibst und sie dir antwortet, etwa Claude, ChatGPT oder Gemini. Er kann aus einem Wunsch wie „Buttons wie am Spielautomaten der 80er“ oder „ein grünes Computerterminal“ ein ganzes StealthDeck-Design für dich machen. Sogar das Hintergrundbild kann er zeichnen.

Es geht mit jedem KI-Chat. Du kopierst eine Anfrage aus dieser Anleitung, schreibst deinen Wunsch dazu und fügst die Antwort der KI in StealthDeck ein.

## Schritt 1: Die Anfrage kopieren

Die Anfrage unten sagt der KI genau, wie ein StealthDeck-Design funktioniert. Ohne sie müsste die KI raten.

1. Klick in StealthDeck links auf **Hilfe** (im Deck unter **Menü**) und öffne diese Anleitung.
2. Klick auf **Anfrage kopieren**. Die ganze Anfrage ist jetzt kopiert. (Liest du das hier im Web? Markier den ganzen Text im Kasten unten und kopiere ihn.)

![Die KI-Anleitung in der Hilfe von StealthDeck, mit dem Button Anfrage kopieren](../images/help-ai.png)

## Schritt 2: Den KI-Chat fragen

1. Öffne deinen KI-Chat und fang einen neuen Chat an.
2. Füg die Anfrage in das Nachrichtenfeld ein.
3. Geh ganz an ihr Ende, hinter „My wish:“ (mein Wunsch), und schreib, was du willst. Zum Beispiel:
   - `Buttons wie am Spielautomaten der 80er in Pink und Gelb, dahinter ein Sonnenuntergang`
   - `ein grünes Computerterminal, wie in alten Filmen`
   - `sanfte Pastellfarben und große Schrift, für mein Tablet`
   - `passend zu meinem Foto vom Meer, das ich selbst hinzufüge` (das Foto fügst du in Schritt 4 hinzu)
4. Schick die Nachricht ab. Die KI antwortet mit dem Design in einem Kasten mit Code. Vielleicht schreibt sie auch ein Bild als zweiten Kasten, mit einer Zeile wie „File: pictures/sunset.svg“ darüber.

## Schritt 3: Die Antwort in StealthDeck einfügen

1. Kopiere im KI-Chat die ganze Antwort. Die meisten Chats haben unter jeder Antwort einen Kopier-Button.
2. Klick in StealthDeck links auf **Designs** (im Deck unter **Menü**).
3. Klick auf **Neues Design**, dann auf **Design einfügen**.
4. Füg die Antwort in das Feld ein, dann klick auf **Weiter: Prüfen**. StealthDeck findet das Design in der Antwort, auch wenn andere Wörter der KI darum herum stehen. Es zeigt den Namen des Designs und alles, was nicht stimmt.

![Design einfügen, mit der eingefügten Antwort eines KI-Chats](../images/paste-theme.png)

Wenn StealthDeck sagt, dass etwas nicht stimmt, lies unten „Die KI um Verbesserung bitten“.

## Schritt 4: Die Bilder hinzufügen

- **Bilder, die die KI als Code geschrieben hat** (ein Kasten, der mit `<svg` anfängt), kommen von selbst mit, weil du die ganze Antwort eingefügt hast. Du musst nichts tun.
- **Jedes andere Bild**, das das Design nutzt, etwa ein Foto von dir oder ein Bild, das die KI dir zum Herunterladen gegeben hat, steht im Schritt **Prüfen** in der Liste. Lade es zuerst herunter, falls nötig. Klick dann daneben auf **Wählen …** und wähle die Datei.

Wenn nichts mehr fehlt, klick auf **Zu StealthDeck hinzufügen**.

Dein neues Design steht jetzt in der Liste. Um es aufs Handy zu bringen, klick auf **Geräte**, dann auf dein Handy, und wähle das Design unter **Design**. Wähle auf dem Handy oben **Individuell**.

## Die KI um Verbesserung bitten

Wenn etwas nicht stimmt, sagt StealthDeck in einem Satz, was und wo. Zum Beispiel:

`In „Neon Arcade“, buttons → on → glow: 60. Möglich ist 0 bis 40.`

1. Kopiere den Satz von StealthDeck.
2. Schreib ihn der KI, im selben Chat: „StealthDeck sagt: … Bitte behebe das.“
3. Füg die neue Antwort noch einmal in StealthDeck ein, mit **Neues Design** › **Design einfügen**.

Genauso kannst du um Änderungen bitten: „Mach die Buttons runder“, „Nimm weniger Pink“. Jedes eingefügte Design kommt als neues Design dazu; StealthDeck hängt „ 2“, „ 3“ und so weiter an den Namen. Lösch die, die du nicht willst, mit **Design löschen**.

## Gut zu wissen

- **Die KI kann in deinem Spiel nichts drücken.** Ein Design beschreibt nur, wie etwas aussieht. StealthDeck prüft jedes Design und lehnt alles andere ab.
- **Die KI kommt nicht an deinen Computer.** Ein Design bringt StealthDeck nie dazu, etwas herunterzuladen. Hinein kommt nur, was du einfügst und wählst.
- **Das Bild muss die eigene Arbeit der KI sein.** Die Anfrage bittet die KI, keine Grafiken aus einem Spiel zu kopieren. Bevor du ein KI-Bild teilst, prüf die Regeln deines KI-Chats: Lies [Bilder, Videos und Schriften, die du nutzen und teilen darfst](pictures-videos-and-fonts.md).
- **Hast du einen KI-Assistenten auf deinem Computer?** Claude Desktop, Claude Code und andere können ein Design direkt in StealthDeck ablegen und sich eine Vorschau anschauen, ganz ohne Kopieren und Einfügen: Lies [Einen KI-Assistenten Designs machen lassen](connect-an-ai-assistant.md). Auch sie können nur Designs ändern, nie das, was ein Button sendet.

## Die Anfrage

Kopiere alles. Sie ist auf Englisch, damit jede KI dasselbe liest. Schreib deinen Wunsch ganz ans Ende, hinter „My wish:“.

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

## Wenn etwas nicht klappt

- **StealthDeck sagt, dass es kein Design gefunden hat.** Vielleicht hast du nur einen Teil der Antwort kopiert. Kopiere noch einmal die ganze Antwort, samt dem Kasten mit dem Code.
- **Die KI stellt Fragen, statt zu antworten.** Beantworte sie, oder schreib „Bitte mach das Design jetzt einfach“.
- **Die KI hat „colors“ statt „colours“ geschrieben.** StealthDeck sagt es. Schreib zurück: „Bitte schreib colours und colour, wie es in der Anfrage steht.“
- **StealthDeck fragt nach einem Bild, das ich nicht habe.** Die KI hat ein Bild genannt, aber nicht gezeichnet. Bitte die KI: „Bitte zeichne das Bild als SVG, wie es in der Anfrage steht.“ Oder wähle ein eigenes Bild.
- **Die Wörter sind schwer zu lesen.** Bitte die KI: „Bitte mach den Text besser lesbar.“ Oder schieb **Abdunkeln** unter **Hintergrund** selbst nach rechts.
- **Etwas anderes.** Lies [Wenn etwas nicht klappt](if-something-goes-wrong.md).
