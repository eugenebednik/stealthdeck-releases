---
lang: fr
guides: "Guides de StealthDeck"
unofficial: "StealthDeck est non officiel et indépendant. Il n'est ni approuvé ni soutenu par Roberts Space Industries ou Cloud Imperium Games."
website: https://stealthdeck.app/fr/
title: Créer un thème avec un chat d'IA
order: 12
summary: Dites à un chat d'IA comme Claude, ChatGPT ou Gemini quel look vous voulez, et ajoutez son thème à StealthDeck.
translated-from: 22dd6f1acd59eb22292c12f1e3805e359a752667
---

Un chat d'IA est un site web ou une app où vous écrivez à une IA et où elle vous répond, comme Claude, ChatGPT ou Gemini. Il peut faire pour vous un thème StealthDeck entier à partir d'un souhait comme « boutons d'arcade des années 80 » ou « un terminal informatique vert ». Il peut même dessiner l'image d'arrière-plan.

Cela marche avec n'importe quel chat d'IA. Vous copiez une demande dans ce guide, vous ajoutez votre souhait, et vous collez la réponse de l'IA dans StealthDeck.

## Étape 1 : Copier la demande

La demande ci-dessous explique à l'IA exactement comment fonctionne un thème StealthDeck. Sans elle, l'IA devrait deviner.

1. Dans StealthDeck, cliquez sur **Aide**, à gauche (sur le tableau de bord, sous **Menu**), et ouvrez ce guide.
2. Cliquez sur **Copier la demande**. Toute la demande est maintenant copiée. (Vous lisez ceci sur le web ? Sélectionnez tout le texte de l'encadré plus bas, et copiez-le.)

![Le guide IA dans la page Aide de StealthDeck, avec le bouton Copier la demande](../images/help-ai.png)

## Étape 2 : Demander au chat d'IA

1. Ouvrez votre chat d'IA, et commencez une nouvelle conversation.
2. Collez la demande dans la zone de message.
3. Allez tout à la fin, après « My wish: » (mon souhait), et écrivez ce que vous voulez. Par exemple :
   - `boutons d'arcade des années 80 en rose et jaune, avec un coucher de soleil derrière`
   - `un terminal informatique vert, comme dans les vieux films`
   - `des couleurs pastel douces et du grand texte, pour ma tablette`
   - `assorti à ma photo de la mer, que j'ajouterai moi-même` (vous ajoutez la photo à l'étape 4)
4. Envoyez le message. L'IA répond avec le thème dans un bloc de code. Elle peut aussi écrire une image dans un deuxième bloc, avec au-dessus une ligne comme « File: pictures/sunset.svg ».

## Étape 3 : Coller la réponse dans StealthDeck

1. Dans le chat d'IA, copiez toute la réponse. La plupart des chats ont un bouton de copie sous chaque réponse.
2. Dans StealthDeck, cliquez sur **Thèmes**, à gauche (sur le tableau de bord, sous **Menu**).
3. Cliquez sur **Nouveau thème**, puis sur **Coller un thème**.
4. Collez la réponse dans la case, puis cliquez sur **Suivant : Vérifier**. StealthDeck trouve le thème dans la réponse, même entouré d'autres mots de l'IA. Il montre le nom du thème, et tout ce qui ne va pas.

![Coller un thème, avec la réponse d'un chat d'IA collée](../images/paste-theme.png)

Si StealthDeck dit que quelque chose ne va pas, lisez « Demander à l'IA de corriger » plus bas.

## Étape 4 : Ajouter les images

- **Les images que l'IA a écrites sous forme de code** (un bloc qui commence par `<svg`) viennent toutes seules, puisque vous avez collé toute la réponse. Vous n'avez rien à faire.
- **Toute autre image** qu'utilise le thème, comme une photo à vous ou une image que l'IA vous a donnée à télécharger, est indiquée à l'étape **Vérifier**. Téléchargez-la d'abord s'il le faut. Cliquez ensuite sur **Choisir…** à côté, et choisissez le fichier.

Quand il ne manque plus rien, cliquez sur **Ajouter à StealthDeck**.

Votre nouveau thème est maintenant dans la liste. Pour le mettre sur votre téléphone, cliquez sur **Appareils**, puis sur votre téléphone, et choisissez le thème sous **Thème**. Sur le téléphone, choisissez **Sur mesure** en haut.

## Demander à l'IA de corriger

Si StealthDeck dit que quelque chose ne va pas, il dit quoi et où, en une phrase. Par exemple :

`Dans « Neon Arcade », buttons → on → glow : 60. Valeurs possibles : de 0 à 40.`

1. Copiez la phrase de StealthDeck.
2. Écrivez-la au chat d'IA, dans la même conversation : « StealthDeck indique : … Merci de corriger. »
3. Collez à nouveau la réponse dans StealthDeck, avec **Nouveau thème** › **Coller un thème**.

Vous pouvez demander des modifications de la même façon : « Rends les boutons plus ronds », « Mets moins de rose ». Chaque thème collé est ajouté comme un nouveau thème ; StealthDeck ajoute « 2 », « 3 » et ainsi de suite à son nom. Supprimez ceux dont vous ne voulez pas avec **Supprimer le thème**.

## Bon à savoir

- **L'IA ne peut appuyer sur rien dans votre jeu.** Un thème ne décrit que l'apparence. StealthDeck vérifie chaque thème et refuse tout le reste.
- **L'IA ne peut pas atteindre votre ordinateur.** Un thème ne fait jamais rien télécharger à StealthDeck. Seul entre ce que vous collez et choisissez.
- **L'image doit être l'œuvre de l'IA elle-même.** La demande dit à l'IA de ne copier les illustrations d'aucun jeu. Avant de partager une image faite par une IA, vérifiez les règles de votre chat d'IA : lisez [Images, vidéos et polices que vous pouvez utiliser et partager](pictures-videos-and-fonts.md).
- **Vous avez un assistant IA sur votre ordinateur ?** Claude Desktop, Claude Code et d'autres peuvent mettre un thème directement dans StealthDeck et regarder un aperçu, sans copier ni coller : lisez [Laisser un assistant IA créer des thèmes](connect-an-ai-assistant.md). Eux aussi ne peuvent changer que les thèmes, jamais ce qu'envoie un bouton.

## La demande

Copiez-la en entier. Écrivez votre souhait tout à la fin, après « My wish: ».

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

## En cas de problème

- **StealthDeck dit qu'il n'a trouvé aucun thème.** Vous n'avez peut-être copié qu'une partie de la réponse. Copiez à nouveau toute la réponse, y compris le bloc de code.
- **L'IA pose des questions au lieu de répondre.** Répondez-y, ou écrivez « Fais simplement le thème maintenant, s'il te plaît ».
- **L'IA a écrit « colors » au lieu de « colours ».** StealthDeck le dit. Répondez-lui : « Utilise colours et colour, comme le dit la demande. »
- **StealthDeck demande une image que je n'ai pas.** L'IA a nommé une image mais ne l'a pas dessinée. Demandez à l'IA : « Dessine l'image en SVG, comme le dit la demande. » Ou choisissez une image à vous.
- **Les mots sont difficiles à lire.** Demandez à l'IA : « Rends le texte plus facile à lire, s'il te plaît. » Ou poussez vous-même **Assombrir**, dans **Arrière-plan**, vers la droite.
- **Autre chose.** Lisez [En cas de problème](if-something-goes-wrong.md).
