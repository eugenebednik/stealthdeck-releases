---
lang: ja
guides: "StealthDeck ガイド"
unofficial: "StealthDeck は非公式の独立したアプリです。Roberts Space Industries および Cloud Imperium Games による承認や支援は受けていません。"
website: https://stealthdeck.app/ja/
title: AI チャットでテーマを作る
order: 12
summary: 欲しい見た目を Claude、ChatGPT、Gemini などの AI チャットに伝え、できたテーマを StealthDeck に追加します。
translated-from: 22dd6f1acd59eb22292c12f1e3805e359a752667
---

AI チャットとは、AI に文章を送ると返事が来るウェブサイトやアプリのことです。Claude、ChatGPT、Gemini などがあります。「80 年代のゲーム機のボタン」や「緑色のコンピューター端末」のような希望から、StealthDeck のテーマを丸ごと作ってくれます。背景の画像も描けます。

どの AI チャットでもかまいません。このガイドの依頼文をコピーし、希望を書き足して送り、AI の回答を StealthDeck に貼り付けます。

## ステップ 1：依頼文をコピーする

下の依頼文には、StealthDeck のテーマの仕組みが AI 向けに詳しく書かれています。これがないと、AI は想像で作るしかありません。

1. StealthDeck で左の **ヘルプ**（デッキでは **メニュー** の中）をクリックし、このガイドを開きます。
2. **依頼文をコピー** をクリックします。依頼文が丸ごとコピーされます。（ウェブで読んでいるときは、下の枠の中の文章をすべて選んでコピーしてください。）

![StealthDeck の「ヘルプ」にある AI のガイドと、「依頼文をコピー」ボタン](../images/help-ai.png)

## ステップ 2：AI チャットに頼む

1. AI チャットを開き、新しい会話を始めます。
2. 依頼文を入力欄に貼り付けます。
3. いちばん最後の「My wish:」（私の希望）の後に、欲しいものを書きます。たとえば：
   - `80 年代のゲーム機のボタン、ピンクと黄色、後ろに夕日`
   - `古い映画に出てくるような、緑色のコンピューター端末`
   - `やわらかいパステルカラーと大きな文字、タブレット用`
   - `自分で追加する海の写真に合う見た目`（写真はステップ 4 で追加します）
4. メッセージを送ります。AI は、コードブロックに入ったテーマを返します。2 つ目のブロックに画像を書くこともあります。その上には「File: pictures/sunset.svg」のような行があります。

## ステップ 3：回答を StealthDeck に貼り付ける

1. AI チャットで、回答全体をコピーします。たいていのチャットでは、各回答の下にコピーボタンがあります。
2. StealthDeck で、左の **テーマ**（デッキでは **メニュー** の中）をクリックします。
3. **新しいテーマ**、次に **テーマを貼り付け** をクリックします。
4. 欄に回答を貼り付け、**次へ：確認** をクリックします。AI のほかの文章が混ざっていても、StealthDeck が回答の中からテーマを見つけます。テーマの名前と、直すところがあればそれも表示されます。

![「テーマを貼り付け」の画面。AI チャットの回答が貼り付けられている](../images/paste-theme.png)

問題があると表示されたら、下の「AI に直してもらう」をご覧ください。

## ステップ 4：画像を追加する

- **AI がコードで書いた画像**（`<svg` で始まるブロック）は、回答全体を貼り付けたので自動で入ります。何もしなくてかまいません。
- **そのほかの画像** は、自分の写真や、AI がダウンロード用に渡した画像などです。**確認** の画面に一覧で出ます。必要なら先にダウンロードしておきます。それから、画像の横の **選ぶ…** をクリックしてファイルを選びます。

足りないものがなくなったら、**StealthDeck に追加** をクリックします。

新しいテーマが一覧に入りました。スマートフォンに表示するには、**デバイス** をクリックし、スマートフォンをクリックして、**テーマ** でこのテーマを選びます。スマートフォンでは、上の **カスタム** を選びます。

## AI に直してもらう

問題があると、何がどこで問題なのかを StealthDeck が 1 つの文で知らせます。たとえば：

`「Neon Arcade」の buttons → on → glow の値：60。使えるのは 0〜40 です。`

1. StealthDeck の文をコピーします。
2. AI チャットの同じ会話で、こう送ります：「StealthDeck のメッセージ：… 直してください。」
3. 新しい回答を、もう一度 **新しいテーマ** › **テーマを貼り付け** で StealthDeck に貼り付けます。

「ボタンをもっと丸くして」「ピンクを減らして」のように、変更も同じように頼めます。貼り付けたテーマは毎回新しいテーマとして追加され、名前に「 2」「 3」のように番号が付きます。要らないものは **テーマを削除** で消します。

## 知っておくとよいこと

- **AI がゲームで何かを押すことはできません。** テーマは見た目を説明するだけのものです。StealthDeck はすべてのテーマを確認し、それ以外のものは受け付けません。
- **AI はあなたのコンピューターに触れられません。** テーマのために、StealthDeck が何かをダウンロードすることはありません。入ってくるのは、あなたが貼り付けたものと選んだものだけです。
- **画像は AI が自分で描いたものを。** 依頼文では、ゲームのアートワークをまねしないように AI に頼んでいます。AI の画像を共有する前に、使っているチャットの決まりを確かめてください。[使える画像・動画・フォントと、共有してよいもの](pictures-videos-and-fonts.md) をご覧ください。
- **コンピューターに AI アシスタントがあるなら：** Claude Desktop や Claude Code などは、コピーや貼り付けなしで、テーマを直接 StealthDeck に入れてプレビューを確認できます。[AI アシスタントにテーマを作ってもらう](connect-an-ai-assistant.md) をご覧ください。変えられるのはテーマだけで、ボタンの送る操作は変えられません。

## 依頼文

全部コピーしてください。あなたの希望は、いちばん最後の「My wish:」の後に書きます。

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

## うまくいかないとき

- **テーマが見つからないと表示される。** 回答の一部だけをコピーしたのかもしれません。コードブロックも含めて、回答全体をもう一度コピーします。
- **AI が答えずに質問してくる。** 質問に答えるか、「とにかく今、テーマを作ってください」と送ります。
- **AI が「colours」ではなく「colors」と書いた。** StealthDeck がそう知らせます。「依頼文のとおり、colours と colour を使ってください」と返信します。
- **持っていない画像を求められる。** AI が画像の名前だけを書いて、描いていません。「依頼文のとおり、画像を SVG で描いてください」と頼みます。または、自分の画像を選びます。
- **文字が読みにくい。** AI に「文字をもっと読みやすくしてください」と頼みます。または、自分で **背景** の **暗くする** を右へ動かします。
- **そのほか。** [うまくいかないとき](if-something-goes-wrong.md) をご覧ください。
