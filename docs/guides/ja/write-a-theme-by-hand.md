---
lang: ja
guides: "StealthDeck ガイド"
unofficial: "StealthDeck は非公式の独立したアプリです。Roberts Space Industries および Cloud Imperium Games による承認や支援は受けていません。"
website: https://stealthdeck.app/ja/
title: テーマを手で書く
order: 14
summary: 短いテキストファイルにテーマを書き、画像を横に置いて、StealthDeck に追加します。
translated-from: b354943a215e7c2bb87cd81846decd193467c262
---

テーマは短いテキストファイルです。文字を打つのが好きなら、Windows のメモ帳のような簡単なテキストエディターで、自分で書けます。このガイドでは、その方法を説明します。

## 出てくる言葉

- **ファイル：** コンピューターに保存された 1 つのもの。写真や文章などです。`theme.json` のような名前があります。
- **フォルダー：** コンピューターの中の、ファイルを入れる場所。引き出しのようなものです。
- **JSON：** 設定をテキストで書く方法。名前や言葉は "引用符" で囲み、名前の後には `:`、設定と設定の間には `,` を書き、かっこ `{ }` で設定をグループにまとめます。

## ステップ 1：フォルダーを作る

1. デスクトップなど、コンピューターに新しいフォルダーを作ります。名前は `My Theme` にします。
2. その中に、`pictures` という名前のフォルダーをもう 1 つ作ります。
3. `pictures` フォルダーに、`sunset.png` などの背景の画像を入れます。

フォルダーは次のようになります（`theme.json` はステップ 2 で書きます）。

```
My Theme
├── theme.json        (you write this in Step 2)
└── pictures
    └── sunset.png
```

## ステップ 2：テーマを書く

この手順は Windows 用です。ほかのコンピューターでは、使うテキストエディターだけが違います。

- **Mac**：**テキストエディット** を開き、最初に **フォーマット** › **標準テキストにする** をクリックします。下に出てくるテーマを書き、`My Theme` フォルダーに `theme.json` という名前で保存します。拡張子について聞かれたら、**“.json”を使用** をクリックします。
- **Linux**：好きなテキストエディターを使い、`My Theme` フォルダーに `theme.json` という名前で保存します。

Windows の場合：

1. **メモ帳** を開きます。
2. いちばん小さなテーマを、入力するかコピーします。

   ```json
   {
     "stealthdeck": "theme",
     "name": "Hot Pink",
     "colours": { "accent": "#FF3EA5" }
   }
   ```

   テーマに必要なのは、最初の 2 行だけです。書かなかったものは、StealthDeck に入っているテーマ Deep Space のままになります。このテーマは、強調の色を明るいピンクにするだけです。
3. **ファイル** › **名前を付けて保存** をクリックします。
4. `My Theme` フォルダーを開きます。
5. 「ファイルの種類」の横で **すべてのファイル** を選びます。
6. ファイル名に `theme.json` と入力します。
7. 「エンコード」の横で **UTF-8** を選び、**保存** をクリックします。

## ステップ 3：StealthDeck に追加する

1. StealthDeck で左の **テーマ**（デッキでは **メニュー** の中）をクリックします。
2. **新しいテーマ**、次に **ファイルから追加** をクリックします。
3. `My Theme` フォルダーを開き、`theme.json` をクリックして、**開く** をクリックします。**確認** の画面に、テーマの名前と、直すところがあればそれも表示されます。手順 2 と 3 の代わりに、`theme.json` を StealthDeck のウィンドウにドラッグして放してもかまいません。
4. **StealthDeck に追加** をクリックします。テーマが一覧に入りました。

`theme.json` の横のフォルダーにある画像は、StealthDeck が自分で見つけます。

**Mac App Store の StealthDeck** では、これはできません。Mac App Store のアプリが開けるのは、あなたが選んだファイルだけだからです（Apple の決まりです）。**確認** の画面で、それぞれの画像の横の **選ぶ…** をクリックして画像を選びます。

## 画像の入った、一通りそろったテーマ

ほとんどすべてが入ったテーマです。値を自分の好みに変えてください。

```json
{
  "stealthdeck": "theme",
  "version": 1,
  "name": "Sunset Console",
  "author": "Your name",
  "about": "Raised buttons that glow pink, on my own sunset photo.",
  "colours": {
    "accent": "#FF3EA5",
    "on": "#3DF2A0",
    "off": "#FF7A93",
    "moving": "#5CD3FF",
    "caution": "#FFD23F",
    "warning": "#FF5A4E",
    "text": "#FFF4E0",
    "dim": "#B8A6D9",
    "ground": "#140A24"
  },
  "background": { "kind": "picture", "file": "pictures/sunset.png", "fit": "fill", "darken": 30 },
  "fonts": { "text": "Press Start 2P", "numbers": "DSEG7", "capitals": true },
  "tiles": {
    "surface": "solid",
    "colour": "#2A1E3F",
    "corners": 4,
    "edge": 2,
    "edgeColour": "#000000",
    "raised": 6,
    "shadow": 0,
    "light": "fill",
    "press": "sink",
    "textSize": "small"
  },
  "buttons": {
    "on": { "colour": "#FF3EA5", "textColour": "#140A24", "glow": 18 },
    "moving": { "colour": "#5CD3FF", "textColour": "#140A24" }
  },
  "readings": { "raised": 0, "surface": "outline", "edgeColour": "#B8A6D9" },
  "styles": {
    "big-red": { "colour": "#C8102E", "on": { "colour": "#FF2A44" }, "corners": 40 }
  }
}
```

それぞれの部分の意味：

- **`colours`**：9 つの色。[色を変える](change-the-colours.md) をご覧ください。
- **`background`**：タイルの後ろにあるもの。`"file"` は、テーマのフォルダーの中にある画像の名前です：`pictures/sunset.png`。`"darken": 30` で 30% 暗くなります。
- **`fonts`**：文字。フォントの名前は、[フォントを選ぶ](choose-fonts.md) にあるとおり正確に書きます。
- **`tiles`**：すべてのタイルの見た目。`"surface": "solid"` でガラスがなくなります。`"raised": 6` で、本物のボタンのように浮き上がります。
- **`buttons`**：押せるタイルだけの変更。`"on"` の中に書いたことは、ボタンがオンの間だけ使われます。
- **`readings`**：値を表示するだけのタイルの変更。
- **`styles`**：名前の付いた見た目。好きなボタンに、**スタイル** で付けられます。

すべてのキー、値、上限は [テーマファイルのすべて](../../themes.md) にあります。

## 忘れやすい決まり

- `colors` や `color` ではなく、`colours` と `colour` と書きます。
- 設定と設定の間には `,` を入れます。グループの最後の設定の後には入れません。
- 引用符は、曲がった `“ ”` ではなく、まっすぐな `"` を使います。メモ帳ならまっすぐになりますが、ワープロソフトでは変わることがあるので、テーマを Word で書かないでください。
- 画像の名前では、フォルダーの間に `/` を使います：`pictures/sunset.png`。ウェブのアドレスや、`C:` や `/` で始まる場所は決して書きません。
- 数字には引用符を付けません：`"darken": "30"` ではなく `"darken": 30` です。

## 変更する

テーマを変えるには、`theme.json` をテキストエディターで直して保存し、もう一度 **ファイルから追加** で追加します。StealthDeck は新しいテーマとして追加し、名前の後ろに「 2」を付けます。古いほうは **テーマを削除** で消します。

残りを StealthDeck の中でクリックして変えてもかまいません。もう、ほかのテーマと同じように扱えます。

## 道具が好きな人のために

Visual Studio Code などの無料のエディターなら、入力しながらテーマを確認できます。それには、StealthDeck のドキュメントにあるファイル [theme.schema.json](../../theme.schema.json) が必要です。Visual Studio Code の設定を開き、「json schemas」を検索して、`theme.json` とそのファイルを結び付けます。すると、間違いに下線が付き、マウスを合わせた設定の説明が出ます。

## うまくいかないとき

- **問題があると表示される。** テーマの名前、場所、どうすればよいかが書かれています。たとえば `「Sunset Console」の buttons → on → glow の値：60。使えるのは 0〜40 です。` です。ファイルのその場所を直して保存し、もう一度ファイルを追加します。
- **テーマではない、または読めないと表示される。** コンマ、引用符、かっこを確かめます。`,` が足りないか、`}` の前に余分な `,` があることがほとんどです。
- **画像がまだ足りない、または読み取れなかったと表示される。** 画像が `pictures` フォルダーにあり、`theme.json` に書いた名前と、大文字と小文字も含めて完全に同じか確かめます。または、画像の横の **選ぶ…** をクリックして画像を選びます。Mac App Store の StealthDeck では、この方法しか使えません。
- **ファイルを選ぶ画面に theme.json が出ない。** メモ帳が `theme.json.txt` という名前で保存したのかもしれません。もう一度、「ファイルの種類」を **すべてのファイル** にして保存します。Mac では、名前の最後が `.txt` になっているのかもしれません。もう一度保存し、**“.json”を使用** をクリックします。
- **そのほか。** [うまくいかないとき](if-something-goes-wrong.md) をご覧ください。
