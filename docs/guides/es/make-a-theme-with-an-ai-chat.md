---
lang: es
guides: "Guías de StealthDeck"
unofficial: "StealthDeck es no oficial e independiente. No está respaldado ni apoyado por Roberts Space Industries ni por Cloud Imperium Games."
website: https://stealthdeck.app/es/
title: Crear un tema con un chat de IA
order: 12
summary: Dile a un chat de IA como Claude, ChatGPT o Gemini qué aspecto quieres y añade su tema a StealthDeck.
translated-from: 22dd6f1acd59eb22292c12f1e3805e359a752667
---

Un chat de IA es una página web o una app donde le escribes a una IA y ella te contesta, como Claude, ChatGPT o Gemini. Puede hacerte un tema de StealthDeck completo a partir de un deseo como «botones de máquina arcade de los 80» o «una terminal de ordenador verde». Hasta puede dibujar la imagen de fondo.

Funciona con cualquier chat de IA. Copias una petición de esta guía, añades tu deseo y pegas la respuesta de la IA en StealthDeck.

## Paso 1: Copiar la petición

La petición de más abajo le explica a la IA exactamente cómo funciona un tema de StealthDeck. Sin ella, la IA tendría que adivinarlo.

1. En StealthDeck, haz clic en **Ayuda**, a la izquierda (en el panel, en **Menú**), y abre esta guía.
2. Haz clic en **Copiar la petición**. Ya está copiada la petición entera. (¿Lees esto en la web? Selecciona todo el texto del recuadro de más abajo y cópialo.)

![La guía de IA en la página Ayuda de StealthDeck, con el botón Copiar la petición](../images/help-ai.png)

## Paso 2: Preguntar al chat de IA

1. Abre tu chat de IA y empieza un chat nuevo.
2. Pega la petición en el cuadro de mensaje.
3. Ve al final del todo, después de «My wish:» (mi deseo), y escribe lo que quieres. Por ejemplo:
   - `botones de máquina arcade de los 80 en rosa y amarillo, con una puesta de sol detrás`
   - `una terminal de ordenador verde, como en las películas antiguas`
   - `colores pastel suaves y texto grande, para mi tableta`
   - `que combine con mi foto del mar, que añadiré yo` (añades la foto en el paso 4)
4. Envía el mensaje. La IA contesta con el tema en un recuadro de código. Puede que también escriba una imagen en un segundo recuadro, con una línea como «File: pictures/sunset.svg» encima.

## Paso 3: Pegar la respuesta en StealthDeck

1. En el chat de IA, copia la respuesta entera. La mayoría de los chats tienen un botón de copiar bajo cada respuesta.
2. En StealthDeck, haz clic en **Temas**, a la izquierda (en el panel, en **Menú**).
3. Haz clic en **Tema nuevo** y luego en **Pegar un tema**.
4. Pega la respuesta en el recuadro y haz clic en **Siguiente: Comprobar**. StealthDeck encuentra el tema en la respuesta, aunque esté rodeado de otras palabras de la IA. Muestra el nombre del tema y todo lo que esté mal.

![Pegar un tema, con la respuesta de un chat de IA pegada](../images/paste-theme.png)

Si StealthDeck dice que algo está mal, consulta «Pedirle a la IA que lo arregle» más abajo.

## Paso 4: Añadir las imágenes

- **Las imágenes que la IA escribió como código** (un recuadro que empieza por `<svg`) vienen solas, porque pegaste la respuesta entera. No tienes que hacer nada.
- **Cualquier otra imagen** que use el tema, como una foto tuya o una imagen que la IA te dio para descargar, aparece en el paso **Comprobar**. Descárgala antes si hace falta. Luego haz clic en **Elegir…** a su lado y elige el archivo.

Cuando no falte nada, haz clic en **Añadir a StealthDeck**.

Tu nuevo tema ya está en la lista. Para ponerlo en tu teléfono, haz clic en **Dispositivos**, luego en tu teléfono, y elige el tema en **Tema**. En el teléfono, elige **A medida** arriba.

## Pedirle a la IA que lo arregle

Si StealthDeck dice que algo está mal, dice qué y dónde, en una frase. Por ejemplo:

`En «Neon Arcade», buttons → on → glow: 60. Puede ser de 0 a 40.`

1. Copia la frase de StealthDeck.
2. Escríbesela al chat de IA, en el mismo chat: «StealthDeck dice: … Corrígelo, por favor.»
3. Vuelve a pegar la nueva respuesta en StealthDeck, con **Tema nuevo** › **Pegar un tema**.

Puedes pedir cambios de la misma manera: «Haz los botones más redondos», «Usa menos rosa». Cada tema que pegas se añade como un tema nuevo; StealthDeck le pone al nombre « 2», « 3» y así sucesivamente. Elimina los que no quieras con **Eliminar tema**.

## Conviene saber

- **La IA no puede pulsar nada en tu juego.** Un tema solo describe el aspecto de las cosas. StealthDeck comprueba cada tema y rechaza todo lo demás.
- **La IA no puede acceder a tu ordenador.** Un tema nunca hace que StealthDeck descargue nada. Solo entra lo que tú pegas y eliges.
- **La imagen tiene que ser obra de la propia IA.** La petición le pide a la IA que no copie ilustraciones de ningún juego. Antes de compartir una imagen hecha por una IA, mira las reglas de tu chat de IA: consulta [Imágenes, vídeos y fuentes que puedes usar y compartir](pictures-videos-and-fonts.md).
- **¿Tienes un asistente de IA en tu ordenador?** Claude Desktop, Claude Code y otros pueden poner un tema directamente en StealthDeck y mirar una vista previa, sin copiar ni pegar: consulta [Dejar que un asistente de IA cree temas](connect-an-ai-assistant.md). Ellos también pueden cambiar solo los temas, nunca lo que envía un botón.

## La petición

Cópiala entera. Escribe tu deseo al final del todo, después de «My wish:».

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

## Si algo va mal

- **StealthDeck dice que no encontró ningún tema.** Puede que copiaras solo una parte de la respuesta. Copia otra vez la respuesta entera, incluido el recuadro de código.
- **La IA hace preguntas en lugar de contestar.** Respóndelas, o escribe «Haz ya el tema, por favor».
- **La IA escribió «colors» en lugar de «colours».** StealthDeck te lo dice. Contéstale: «Usa colours y colour, por favor, como dice la petición.»
- **StealthDeck pide una imagen que no tengo.** La IA nombró una imagen, pero no la dibujó. Pídele a la IA: «Dibuja la imagen como SVG, por favor, como dice la petición.» O elige una imagen tuya.
- **Cuesta leer las palabras.** Pídele a la IA: «Haz que el texto se lea mejor, por favor.» O mueve tú **Oscurecer**, en **Fondo**, hacia la derecha.
- **Otra cosa.** Consulta [Si algo va mal](if-something-goes-wrong.md).
