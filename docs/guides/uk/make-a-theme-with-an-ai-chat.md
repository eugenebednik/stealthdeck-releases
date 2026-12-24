---
lang: uk
guides: "Посібники StealthDeck"
unofficial: "StealthDeck — неофіційний і незалежний застосунок. Його не схвалюють і не підтримують Roberts Space Industries чи Cloud Imperium Games."
website: https://stealthdeck.app/uk/
title: Створити тему за допомогою ШІ-чату
order: 12
summary: Розкажіть ШІ-чату, наприклад Claude, ChatGPT чи Gemini, який вигляд вам потрібен, і додайте його тему до StealthDeck.
translated-from: 22dd6f1acd59eb22292c12f1e3805e359a752667
---

ШІ-чат — це сайт або застосунок, де ви пишете ШІ, а він відповідає, наприклад Claude, ChatGPT чи Gemini. Він може зробити для вас цілу тему StealthDeck за побажанням на кшталт «кнопки в стилі аркад 80-х» або «зелений комп’ютерний термінал». Він може навіть намалювати фонове зображення.

Підійде будь-який ШІ-чат. Ви копіюєте запит із цього посібника, додаєте своє побажання й вставляєте відповідь ШІ в StealthDeck.

## Крок 1. Скопіювати запит

Запит нижче точно пояснює ШІ, як працює тема StealthDeck. Без нього ШІ довелося б угадувати.

1. У StealthDeck натисніть **Довідка** ліворуч (на панелі — у **Меню**) і відкрийте цей посібник.
2. Натисніть **Скопіювати запит**. Увесь запит скопійовано. (Читаєте це в інтернеті? Виділіть весь текст у рамці нижче й скопіюйте його.)

![Посібник про ШІ в розділі «Довідка» StealthDeck із кнопкою «Скопіювати запит»](../images/help-ai.png)

## Крок 2. Попросити ШІ-чат

1. Відкрийте свій ШІ-чат і почніть нову розмову.
2. Вставте запит у поле повідомлення.
3. Перейдіть у самий кінець, після «My wish:» (моє побажання), і напишіть, чого ви хочете. Наприклад:
   - `кнопки в стилі аркад 80-х, рожеві й жовті, а позаду захід сонця`
   - `зелений комп’ютерний термінал, як у старих фільмах`
   - `м’які пастельні кольори й великий текст, для мого планшета`
   - `у тон моєму фото моря, яке я додам сам` (фото ви додасте на кроці 4)
4. Надішліть повідомлення. ШІ відповість темою в блоці коду. Він може написати й зображення другим блоком, із рядком на кшталт «File: pictures/sunset.svg» над ним.

## Крок 3. Вставити відповідь у StealthDeck

1. У ШІ-чаті скопіюйте всю відповідь. У більшості чатів під кожною відповіддю є кнопка копіювання.
2. У StealthDeck натисніть **Теми** ліворуч (на панелі — у **Меню**).
3. Натисніть **Нова тема**, потім **Вставити тему**.
4. Вставте відповідь у поле й натисніть **Далі: Перевірити**. StealthDeck знайде тему у відповіді, навіть якщо навколо неї інші слова ШІ. Він покаже назву теми й усе, що не так.

![Вікно «Вставити тему» зі вставленою відповіддю ШІ-чату](../images/paste-theme.png)

Якщо StealthDeck каже, що щось не так, прочитайте нижче «Попросити ШІ виправити».

## Крок 4. Додати зображення

- **Зображення, які ШІ написав кодом** (блок, що починається з `<svg`), надійдуть самі, бо ви вставили всю відповідь. Робити нічого не треба.
- **Будь-яке інше зображення** в темі, наприклад ваше фото або зображення, яке ШІ запропонував завантажити, буде у списку на кроці **Перевірити**. Якщо треба, спершу завантажте його. Потім натисніть поруч із ним **Вибрати…** і виберіть файл.

Коли нічого не бракує, натисніть **Додати до StealthDeck**.

Ваша нова тема тепер у списку. Щоб вона з’явилася на телефоні, натисніть **Пристрої**, клацніть по телефону й виберіть тему в полі **Тема**. На телефоні виберіть угорі **Свій набір**.

## Попросити ШІ виправити

Якщо щось не так, StealthDeck каже, що і де, одним реченням. Наприклад:

`У темі «Neon Arcade», buttons → on → glow: 60. Тут може бути від 0 до 40.`

1. Скопіюйте речення StealthDeck.
2. Напишіть його ШІ-чату в тій самій розмові: «StealthDeck каже: … Будь ласка, виправ це.»
3. Знову вставте нову відповідь у StealthDeck через **Нова тема** › **Вставити тему**.

Так само можна просити про зміни: «Зроби кнопки круглішими», «Менше рожевого». Кожна вставлена тема додається як нова; StealthDeck додає до назви « 2», « 3» і так далі. Непотрібні видаліть кнопкою **Видалити тему**.

## Варто знати

- **ШІ нічого не може натиснути у вашій грі.** Тема лише описує вигляд. StealthDeck перевіряє кожну тему й відмовляється від усього іншого.
- **ШІ не може дістатися до вашого комп’ютера.** Через тему StealthDeck ніколи нічого не завантажує з інтернету. До нього потрапляє лише те, що ви вставите й виберете.
- **Зображення має бути власною роботою ШІ.** Запит просить ШІ не копіювати ілюстрацій з ігор. Перш ніж ділитися зображенням від ШІ, перевірте правила свого чату: прочитайте [Які зображення, відео й шрифти можна використовувати й передавати іншим](pictures-videos-and-fonts.md).
- **На вашому комп’ютері є ШІ-помічник?** Claude Desktop, Claude Code та інші можуть покласти тему просто в StealthDeck і подивитися попередній перегляд, без копіювання і вставлення: прочитайте [Доручити теми ШІ-помічнику](connect-an-ai-assistant.md). Вони теж можуть змінювати лише теми, але не те, що надсилає кнопка.

## Запит

Скопіюйте його повністю. Своє побажання напишіть у самому кінці, після «My wish:».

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

## Якщо щось пішло не так

- **StealthDeck каже, що не знайшов теми.** Можливо, ви скопіювали лише частину відповіді. Скопіюйте всю відповідь ще раз, разом із блоком коду.
- **ШІ ставить запитання замість відповіді.** Дайте на них відповідь або напишіть: «Будь ласка, просто зроби тему зараз».
- **ШІ написав «colors» замість «colours».** StealthDeck скаже про це. Напишіть у відповідь: «Будь ласка, використовуй colours і colour, як сказано в запиті».
- **StealthDeck просить зображення, якого в мене немає.** ШІ назвав зображення, але не намалював його. Попросіть ШІ: «Будь ласка, намалюй зображення в SVG, як сказано в запиті». Або виберіть своє.
- **Слова важко читати.** Попросіть ШІ: «Будь ласка, зроби текст читабельнішим». Або самі посуньте праворуч **Затемнення** в частині **Фон**.
- **Інше.** Прочитайте [Якщо щось пішло не так](if-something-goes-wrong.md).
