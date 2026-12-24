---
lang: zh-Hans
guides: "StealthDeck 指南"
unofficial: "StealthDeck 是非官方的独立应用，未获得 Roberts Space Industries 或 Cloud Imperium Games 的认可或支持。"
website: https://stealthdeck.app/zh-Hans/
title: 用 AI 聊天制作主题
order: 12
summary: 告诉 AI 聊天（例如 Claude、ChatGPT 或 Gemini）你想要什么样子，再把它做的主题添加到 StealthDeck。
translated-from: 22dd6f1acd59eb22292c12f1e3805e359a752667
---

AI 聊天是一种网站或应用，你给 AI 写字，它会回答，例如 Claude、ChatGPT 或 Gemini。你只要说一个愿望，例如“80 年代的街机按钮”或“绿色的电脑终端”，它就能为你做出一整个 StealthDeck 主题。它甚至能画背景图片。

任何 AI 聊天都可以。复制这份指南里的请求，加上你的愿望，再把 AI 的回答粘贴到 StealthDeck。

## 第 1 步：复制请求

下面的请求会准确地告诉 AI，StealthDeck 的主题是怎样工作的。没有它，AI 就只能猜。

1. 在 StealthDeck 里点击左边的**帮助**（在控制台上，它在**菜单**里），打开这份指南。
2. 点击**复制请求**。整个请求就复制好了。（在网上阅读？请选中下面框里的全部文字，然后复制。）

![StealthDeck“帮助”里的 AI 指南，以及“复制请求”按钮](../images/help-ai.png)

## 第 2 步：请 AI 聊天制作

1. 打开你的 AI 聊天，开始一个新对话。
2. 把请求粘贴到消息框里。
3. 移到最末尾，在“My wish:”（我的愿望）后面写上你想要的。例如：
   - `80 年代的街机按钮，粉色和黄色，后面是日落`
   - `绿色的电脑终端，像老电影里那样`
   - `柔和的粉彩色和大号文字，给我的平板电脑用`
   - `配合我自己会加上的海边照片`（照片在第 4 步添加）
4. 发送消息。AI 会用一个装着主题的代码块来回答。它也可能在第二个代码块里写出一张图片，上面有类似“File: pictures/sunset.svg”的一行。

## 第 3 步：把回答粘贴到 StealthDeck

1. 在 AI 聊天里，复制整个回答。大多数聊天在每个回答下面都有复制按钮。
2. 在 StealthDeck 里，点击左边的**主题**（在控制台上，它在**菜单**里）。
3. 点击**新建主题**，然后点击**粘贴主题**。
4. 把回答粘贴到框里，然后点击**下一步：检查**。即使前后还有 AI 说的其他话，StealthDeck 也能在回答里找到主题。它会显示主题的名称，以及所有不对的地方。

![“粘贴主题”窗口，里面粘贴了 AI 聊天的回答](../images/paste-theme.png)

如果 StealthDeck 说有什么不对，请看下面的“请 AI 修正”。

## 第 4 步：添加图片

- **AI 用代码写出的图片**（以 `<svg` 开头的代码块）会自动带进来，因为你粘贴了整个回答。什么都不用做。
- **主题里的其他图片**，例如你自己的照片，或者 AI 让你下载的图片，会列在**检查**这一步。需要的话，先下载它。然后点击它旁边的**选择…**，选择文件。

什么都不缺之后，点击**添加到 StealthDeck**。

你的新主题现在已在列表中。要在手机上使用它，点击**设备**，点击你的手机，然后在**主题**中选择它。在手机上选择顶部的**自定义**。

## 请 AI 修正

如果有什么不对，StealthDeck 会用一句话告诉你哪里出了什么问题。例如：

`“Neon Arcade”中的 buttons → on → glow 的值为 60。它可以是 0 到 40。`

1. 复制 StealthDeck 的这句话。
2. 在同一个对话里发给 AI 聊天：“StealthDeck 提示：… 请修正。”
3. 用**新建主题** › **粘贴主题**，再次把新的回答粘贴到 StealthDeck。

想要更改也可以这样说：“把按钮做得更圆”“少一点粉色”。每次粘贴的主题都会作为新主题添加；StealthDeck 会在名称后面加上“ 2”“ 3”等等。不想要的，用**删除主题**删掉。

## 值得知道

- **AI 不能在你的游戏里按下任何东西。** 主题只描述外观。StealthDeck 会检查每个主题，并拒绝其他任何内容。
- **AI 碰不到你的电脑。** 主题绝不会让 StealthDeck 下载任何东西。只有你粘贴和选择的内容才会进来。
- **图片应该是 AI 自己画的。** 请求里要求 AI 不要照搬游戏的美术作品。分享 AI 画的图片之前，请查看你所用聊天的规定：请看[可以使用和分享的图片、视频和字体](pictures-videos-and-fonts.md)。
- **电脑上有 AI 助手？** Claude Desktop、Claude Code 等助手可以直接把主题放进 StealthDeck 并查看预览，不需要复制和粘贴：请看[让 AI 助手制作主题](connect-an-ai-assistant.md)。它们也只能更改主题，绝不能更改按钮发送的内容。

## 请求

请全部复制。你的愿望写在最末尾，“My wish:”的后面。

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

## 如果出了问题

- **StealthDeck 说找不到主题。** 你可能只复制了回答的一部分。请重新复制整个回答，包括代码块。
- **AI 不回答，反而问我问题。** 回答它的问题，或者写：“请现在就把主题做出来。”
- **AI 写了“colors”，而不是“colours”。** StealthDeck 会告诉你。请回复：“请按请求里说的，使用 colours 和 colour。”
- **StealthDeck 要一张我没有的图片。** AI 写了图片的名称，却没有画出来。请对 AI 说：“请按请求里说的，用 SVG 画出这张图片。”或者选择自己的图片。
- **文字很难看清。** 对 AI 说：“请让文字更容易看清。”或者自己把**背景**里的**调暗**往右移。
- **其他问题。** 请看[出问题时怎么办](if-something-goes-wrong.md)。
