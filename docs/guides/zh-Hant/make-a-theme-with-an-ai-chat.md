---
lang: zh-Hant
guides: "StealthDeck 指南"
unofficial: "StealthDeck 是非官方的獨立應用程式，未獲 Roberts Space Industries 或 Cloud Imperium Games 認可或支援。"
website: https://stealthdeck.app/zh-Hant/
title: 用 AI 聊天製作主題
order: 12
summary: 告訴 AI 聊天（例如 Claude、ChatGPT 或 Gemini）你想要什麼樣子，再把它做的主題新增到 StealthDeck。
translated-from: 22dd6f1acd59eb22292c12f1e3805e359a752667
---

AI 聊天是一種網站或應用程式，你給 AI 寫字，它會回答，例如 Claude、ChatGPT 或 Gemini。你只要說一個願望，例如「80 年代的街機按鈕」或「綠色的電腦終端機」，它就能為你做出一整個 StealthDeck 主題。它甚至能畫背景圖片。

任何 AI 聊天都可以。複製這份指南裡的請求，加上你的願望，再把 AI 的回答貼到 StealthDeck。

## 第 1 步：複製請求

下面的請求會準確地告訴 AI，StealthDeck 的主題是怎樣工作的。沒有它，AI 就只能猜。

1. 在 StealthDeck 裡按一下左邊的**說明**（在控制台上，它在**選單**裡），開啟這份指南。
2. 按一下**複製請求**。整個請求就複製好了。（在網路上閱讀？請選取下面框裡的全部文字，然後複製。）

![StealthDeck「說明」裡的 AI 指南，以及「複製請求」按鈕](../images/help-ai.png)

## 第 2 步：請 AI 聊天製作

1. 開啟你的 AI 聊天，開始一個新對話。
2. 把請求貼到訊息欄裡。
3. 移到最後面，在「My wish:」（我的願望）後面寫上你想要的。例如：
   - `80 年代的街機按鈕，粉紅色和黃色，後面是日落`
   - `綠色的電腦終端機，像老電影裡那樣`
   - `柔和的粉彩色和大號文字，給我的平板電腦用`
   - `配合我自己會加上的海邊照片`（照片在第 4 步新增）
4. 傳送訊息。AI 會用一個裝著主題的程式碼區塊來回答。它也可能在第二個程式碼區塊裡寫出一張圖片，上面有類似「File: pictures/sunset.svg」的一行。

## 第 3 步：把回答貼到 StealthDeck

1. 在 AI 聊天裡，複製整個回答。大多數聊天在每個回答下面都有複製按鈕。
2. 在 StealthDeck 裡，按一下左邊的**主題**（在控制台上，它在**選單**裡）。
3. 按一下**新增主題**，然後按一下**貼上主題**。
4. 把回答貼到框裡，然後按一下**下一步：檢查**。即使前後還有 AI 說的其他話，StealthDeck 也能在回答裡找到主題。它會顯示主題的名稱，以及所有不對的地方。

![「貼上主題」視窗，裡面貼上了 AI 聊天的回答](../images/paste-theme.png)

如果 StealthDeck 說有什麼不對，請看下面的「請 AI 修正」。

## 第 4 步：新增圖片

- **AI 用程式碼寫出的圖片**（以 `<svg` 開頭的程式碼區塊）會自動帶進來，因為你貼上了整個回答。什麼都不用做。
- **主題裡的其他圖片**，例如你自己的照片，或者 AI 讓你下載的圖片，會列在**檢查**這一步。需要的話，先下載它。然後按一下它旁邊的**選擇…**，選擇檔案。

什麼都不缺之後，按一下**新增到 StealthDeck**。

你的新主題現在已在清單中。要在手機上使用它，按一下**裝置**，按一下你的手機，然後在**主題**中選擇它。在手機上選擇頂部的**自訂**。

## 請 AI 修正

如果有什麼不對，StealthDeck 會用一句話告訴你哪裡出了什麼問題。例如：

`「Neon Arcade」中的 buttons → on → glow 的值是 60。它可以是 0 到 40。`

1. 複製 StealthDeck 的這句話。
2. 在同一個對話裡傳給 AI 聊天：「StealthDeck 說：… 請修正。」
3. 用**新增主題** › **貼上主題**，再次把新的回答貼到 StealthDeck。

想要更改也可以這樣說：「把按鈕做得更圓」「少一點粉紅色」。每次貼上的主題都會作為新主題新增；StealthDeck 會在名稱後面加上「 2」「 3」等等。不想要的，用**刪除主題**刪掉。

## 值得知道

- **AI 不能在你的遊戲裡按下任何東西。** 主題只描述外觀。StealthDeck 會檢查每個主題，並拒絕其他任何內容。
- **AI 碰不到你的電腦。** 主題絕不會讓 StealthDeck 下載任何東西。只有你貼上和選擇的內容才會進來。
- **圖片應該是 AI 自己畫的。** 請求裡要求 AI 不要照抄遊戲的美術作品。分享 AI 畫的圖片之前，請查看你所用聊天的規定：請看[可以使用和分享的圖片、影片和字型](pictures-videos-and-fonts.md)。
- **電腦上有 AI 助理？** Claude Desktop、Claude Code 等助理可以直接把主題放進 StealthDeck 並查看預覽，不需要複製和貼上：請看[讓 AI 助理製作主題](connect-an-ai-assistant.md)。它們也只能更改主題，絕不能更改按鈕傳送的內容。

## 請求

請全部複製。你的願望寫在最後面，「My wish:」的後面。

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

## 如果出了問題

- **StealthDeck 說找不到主題。** 你可能只複製了回答的一部分。請重新複製整個回答，包括程式碼區塊。
- **AI 不回答，反而問我問題。** 回答它的問題，或者寫：「請現在就把主題做出來。」
- **AI 寫了「colors」，而不是「colours」。** StealthDeck 會告訴你。請回覆：「請按請求裡說的，使用 colours 和 colour。」
- **StealthDeck 要一張我沒有的圖片。** AI 寫了圖片的名稱，卻沒有畫出來。請對 AI 說：「請按請求裡說的，用 SVG 畫出這張圖片。」或者選擇自己的圖片。
- **文字很難看清。** 對 AI 說：「請讓文字更容易看清。」或者自己把**背景**裡的**調暗**往右移。
- **其他問題。** 請看[出問題時怎麼辦](if-something-goes-wrong.md)。
