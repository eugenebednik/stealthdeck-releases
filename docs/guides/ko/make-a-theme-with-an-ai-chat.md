---
lang: ko
guides: "StealthDeck 가이드"
unofficial: "StealthDeck은 비공식 독립 앱입니다. Roberts Space Industries나 Cloud Imperium Games가 보증하거나 지원하지 않습니다."
website: https://stealthdeck.app/ko/
title: AI 채팅으로 테마 만들기
order: 12
summary: 원하는 모습을 Claude, ChatGPT, Gemini 같은 AI 채팅에 말하고, 만들어 준 테마를 StealthDeck에 추가합니다.
translated-from: 22dd6f1acd59eb22292c12f1e3805e359a752667
---

AI 채팅은 AI에게 글을 쓰면 AI가 답하는 웹사이트나 앱입니다. Claude, ChatGPT, Gemini 등이 있습니다. “80년대 오락실 버튼”이나 “초록색 컴퓨터 터미널” 같은 희망 사항만으로 StealthDeck 테마 하나를 통째로 만들어 줄 수 있습니다. 배경 그림도 그릴 수 있습니다.

어떤 AI 채팅이든 됩니다. 이 가이드의 요청을 복사하고, 희망 사항을 덧붙이고, AI의 답변을 StealthDeck에 붙여 넣으면 됩니다.

## 1단계. 요청 복사하기

아래 요청은 StealthDeck 테마가 어떻게 작동하는지 AI에게 정확히 알려 줍니다. 이것이 없으면 AI는 짐작할 수밖에 없습니다.

1. StealthDeck에서 왼쪽의 **도움말**(계기판에서는 **메뉴** 안)을 클릭하고 이 가이드를 여세요.
2. **요청 복사**를 클릭하세요. 요청 전체가 복사됩니다. (웹에서 읽고 있나요? 아래 상자 안의 글을 모두 선택해서 복사하세요.)

![StealthDeck 도움말의 AI 가이드와 “요청 복사” 버튼](../images/help-ai.png)

## 2단계. AI 채팅에 부탁하기

1. AI 채팅을 열고 새 대화를 시작하세요.
2. 메시지 칸에 요청을 붙여 넣으세요.
3. 맨 끝의 “My wish:”(내 희망 사항) 뒤로 가서 원하는 것을 적으세요. 예를 들면:
   - `80년대 오락실 버튼, 분홍색과 노란색, 뒤에는 노을`
   - `옛날 영화에 나오는 초록색 컴퓨터 터미널`
   - `부드러운 파스텔 색과 큰 글자, 내 태블릿용`
   - `내가 직접 넣을 바다 사진에 어울리게`(사진은 4단계에서 추가합니다)
4. 메시지를 보내세요. AI가 코드 블록에 든 테마로 답합니다. 두 번째 블록에 그림을 적어 줄 수도 있습니다. 그 위에는 “File: pictures/sunset.svg” 같은 줄이 있습니다.

## 3단계. 답변을 StealthDeck에 붙여 넣기

1. AI 채팅에서 답변 전체를 복사하세요. 대부분의 채팅은 답변마다 아래에 복사 버튼이 있습니다.
2. StealthDeck에서 왼쪽의 **테마**(계기판에서는 **메뉴** 안)를 클릭하세요.
3. **새 테마**를 클릭한 다음 **테마 붙여 넣기**를 클릭하세요.
4. 칸에 답변을 붙여 넣고 **다음: 확인**을 클릭하세요. 앞뒤에 AI의 다른 말이 있어도 StealthDeck이 답변 속에서 테마를 찾습니다. 테마의 이름과, 잘못된 것이 있으면 그것도 보여 줍니다.

![AI 채팅의 답변을 붙여 넣은 “테마 붙여 넣기” 창](../images/paste-theme.png)

잘못된 것이 있다고 나오면 아래의 “AI에게 고쳐 달라고 하기”를 보세요.

## 4단계. 그림 추가하기

- **AI가 코드로 쓴 그림**(`<svg`로 시작하는 블록)은 답변 전체를 붙여 넣었으므로 저절로 들어옵니다. 할 일이 없습니다.
- **그 밖의 그림**, 예를 들어 내 사진이나 AI가 내려받으라고 준 그림은 **확인** 단계의 목록에 나옵니다. 필요하면 먼저 내려받으세요. 그런 다음 그림 옆의 **고르기…** 버튼을 클릭하고 파일을 고르세요.

빠진 것이 없으면 **StealthDeck에 추가**를 클릭하세요.

새 테마가 이제 목록에 있습니다. 휴대폰에 표시하려면 **기기**를 클릭하고 휴대폰을 클릭한 다음, **테마**에서 이 테마를 고르세요. 휴대폰에서는 위쪽의 **커스텀**을 고르세요.

## AI에게 고쳐 달라고 하기

잘못된 것이 있으면 StealthDeck이 무엇이 어디에서 잘못됐는지 한 문장으로 알려 줍니다. 예를 들면:

`“Neon Arcade”의 buttons → on → glow 값: 60. 0부터 40까지 쓸 수 있습니다.`

1. StealthDeck의 문장을 복사하세요.
2. 같은 대화에서 AI 채팅에 이렇게 보내세요: “StealthDeck 메시지: … 고쳐 주세요.”
3. 새 답변을 다시 **새 테마** › **테마 붙여 넣기**로 StealthDeck에 붙여 넣으세요.

바꿔 달라는 부탁도 똑같이 하면 됩니다. “버튼을 더 둥글게 해 주세요”, “분홍색을 줄여 주세요”처럼요. 붙여 넣은 테마는 매번 새 테마로 추가되고, StealthDeck이 이름에 “ 2”, “ 3” 하고 번호를 붙입니다. 필요 없는 것은 **테마 삭제**로 지우세요.

## 알아 두면 좋은 것

- **AI는 게임에서 아무것도 누를 수 없습니다.** 테마는 모습만 설명합니다. StealthDeck은 모든 테마를 확인하고, 그 밖의 것은 받지 않습니다.
- **AI는 내 컴퓨터에 손댈 수 없습니다.** 테마 때문에 StealthDeck이 무언가를 내려받는 일은 없습니다. 직접 붙여 넣고 고른 것만 들어옵니다.
- **그림은 AI가 직접 그린 것이어야 합니다.** 요청에는 게임의 그림을 베끼지 말라고 적혀 있습니다. AI가 그린 그림을 공유하기 전에 내가 쓰는 채팅의 규칙을 확인하세요: [써도 되고 공유해도 되는 그림, 동영상, 글꼴](pictures-videos-and-fonts.md) 가이드를 보세요.
- **컴퓨터에 AI 어시스턴트가 있나요?** Claude Desktop, Claude Code 등은 복사하고 붙여 넣지 않아도 테마를 StealthDeck에 바로 넣고 미리 보기를 볼 수 있습니다. [AI 어시스턴트에게 테마 맡기기](connect-an-ai-assistant.md) 가이드를 보세요. 어시스턴트도 테마만 바꿀 수 있고, 버튼이 보내는 조작은 바꿀 수 없습니다.

## 요청

전체를 복사하세요. 희망 사항은 맨 끝의 “My wish:” 뒤에 적으세요.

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

## 문제가 생기면

- **테마를 찾지 못했다고 나옵니다.** 답변의 일부만 복사했을 수 있습니다. 코드 블록까지 포함해 답변 전체를 다시 복사하세요.
- **AI가 답하지 않고 질문을 합니다.** 질문에 답하거나 “지금 바로 테마를 만들어 주세요”라고 보내세요.
- **AI가 “colours” 대신 “colors”라고 썼습니다.** StealthDeck이 알려 줍니다. “요청에 적힌 대로 colours와 colour를 써 주세요”라고 답하세요.
- **나에게 없는 그림을 달라고 나옵니다.** AI가 그림 이름만 적고 그리지는 않았습니다. “요청에 적힌 대로 그림을 SVG로 그려 주세요”라고 부탁하세요. 또는 내 그림을 고르세요.
- **글자를 읽기 어렵습니다.** AI에게 “글자를 더 읽기 쉽게 해 주세요”라고 부탁하세요. 또는 직접 **배경**의 **어둡게**를 오른쪽으로 옮기세요.
- **다른 문제입니다.** [문제가 생기면](if-something-goes-wrong.md) 가이드를 보세요.
