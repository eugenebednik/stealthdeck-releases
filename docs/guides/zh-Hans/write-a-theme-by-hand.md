---
lang: zh-Hans
guides: "StealthDeck 指南"
unofficial: "StealthDeck 是非官方的独立应用，未获得 Roberts Space Industries 或 Cloud Imperium Games 的认可或支持。"
website: https://stealthdeck.app/zh-Hans/
title: 手写主题
order: 14
summary: 在一个很短的文本文件里写主题，把图片放在旁边，再添加到 StealthDeck。
translated-from: b354943a215e7c2bb87cd81846decd193467c262
---

主题是一个很短的文本文件。如果你喜欢打字，可以自己用简单的文本编辑器来写，例如 Windows 的记事本。这份指南教你怎样做。

## 会遇到的词

- **文件：** 保存在电脑上的一样东西，例如一张照片或一段文字。它有名称，例如 `theme.json`。
- **文件夹：** 电脑上存放文件的地方，就像一个抽屉。
- **JSON：** 用文字写设置的一种方式。名称和文字写在 "引号" 里，每个名称后面写 `:`，两个设置之间写 `,`，用花括号 `{ }` 把一组设置括在一起。

## 第 1 步：创建文件夹

1. 在电脑上新建一个文件夹，例如在桌面上。把它命名为 `My Theme`。
2. 在里面再建一个名为 `pictures` 的文件夹。
3. 把背景图片放进 `pictures` 文件夹，例如 `sunset.png`。

现在文件夹是这样的（`theme.json` 会在第 2 步写）：

```
My Theme
├── theme.json        (you write this in Step 2)
└── pictures
    └── sunset.png
```

## 第 2 步：写主题

这些步骤适用于 Windows。在其他电脑上，只有文本编辑器不同：

- **Mac**：打开**文本编辑**，先点击**格式** › **制作纯文本**。写好下面的主题，然后以 `theme.json` 为名保存到 `My Theme` 文件夹。如果“文本编辑”询问使用哪个扩展名，请点击**使用.json**。
- **Linux**：用任意文本编辑器，把文件以 `theme.json` 为名保存到 `My Theme` 文件夹。

在 Windows 上：

1. 打开**记事本**。
2. 输入或复制这个最小的主题：

   ```json
   {
     "stealthdeck": "theme",
     "name": "Hot Pink",
     "colours": { "accent": "#FF3EA5" }
   }
   ```

   主题只需要前两行。没有写的内容，都会和 StealthDeck 自带的主题 Deep Space 一样。这个主题只是把强调色变成亮粉色。
3. 点击**文件** › **另存为**。
4. 打开你的 `My Theme` 文件夹。
5. 在“保存类型”旁边选择**所有文件**。
6. 文件名输入 `theme.json`。
7. 在“编码”旁边选择 **UTF-8**，然后点击**保存**。

## 第 3 步：添加到 StealthDeck

1. 在 StealthDeck 里点击左边的**主题**（在控制台上，它在**菜单**里）。
2. 点击**新建主题**，然后点击**从文件添加**。
3. 打开你的 `My Theme` 文件夹，点击 `theme.json`，然后点击**打开**。StealthDeck 会显示**检查**这一步：主题的名称，以及所有不对的地方。也可以不做第 2、3 步，直接把 `theme.json` 拖到 StealthDeck 窗口上再松手。
4. 点击**添加到 StealthDeck**。主题现在在你的列表里了。

`theme.json` 旁边文件夹里的图片，StealthDeck 会自己找到。

**Mac App Store 版的 StealthDeck** 做不到这一点：Apple 只允许从那里下载的应用打开你自己选择的文件。在**检查**这一步，点击每张图片旁边的**选择…**，然后选择图片。

## 一个带图片的完整主题

这个主题几乎什么都有。把里面的值改成你喜欢的。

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

各个部分的意思：

- **`colours`**：九种颜色。请看[更改颜色](change-the-colours.md)。
- **`background`**：磁贴后面的内容。`"file"` 是主题文件夹里图片的名称：`pictures/sunset.png`。`"darken": 30` 让它变暗 30%。
- **`fonts`**：字体。字体名称要和[选择字体](choose-fonts.md)里写的完全一样。
- **`tiles`**：每个磁贴的样子。`"surface": "solid"` 会去掉玻璃。`"raised": 6` 让磁贴像真正的按钮一样立起来。
- **`buttons`**：只用于可以按的磁贴。`"on"` 里面的内容只在按钮开启时使用。
- **`readings`**：用于只显示数值的磁贴。
- **`styles`**：有名称的外观，可以在**样式**中用在你选定的按钮上。

每一个键、每一个值和每一个取值范围，都在[主题文件详解](../../themes.md)里。

## 容易忘记的规则

- 要写 `colours` 和 `colour`，不要写 `colors` 和 `color`。
- 两个设置之间写 `,`，但一组中最后一个设置后面不写。
- 使用直引号 `"`，不要用弯引号 `“ ”`。记事本用的是直引号；有些文字处理软件不是，所以不要用 Word 写主题。
- 在图片名称里，文件夹之间用 `/`：`pictures/sunset.png`。绝不要写网址，也不要写以 `C:` 或 `/` 开头的位置。
- 数字不加引号：写 `"darken": 30`，不要写 `"darken": "30"`。

## 做更改

想更改主题，就在文本编辑器里修改 `theme.json`，保存，再用**从文件添加**重新添加。StealthDeck 会把它作为新主题添加，并在名称后面加上“ 2”。用**删除主题**删掉旧的。

也可以在 StealthDeck 里用点击更改其余部分：它现在和其他主题完全一样。

## 给喜欢工具的人

一些免费的编辑器，例如 Visual Studio Code，可以在你输入时检查主题。为此需要 StealthDeck 文档里的文件 [theme.schema.json](../../theme.schema.json)。在 Visual Studio Code 里打开设置，搜索“json schemas”，把 `theme.json` 和这个文件关联起来。之后，编辑器会在错误下面画线，并解释你指向的每一个设置。

## 如果出了问题

- **StealthDeck 说有什么不对。** 它会说明是哪个主题、哪个位置，以及该怎么做，例如 `“Sunset Console”中的 buttons → on → glow 的值为 60。它可以是 0 到 40。` 在文件里修正那个位置，保存，然后重新添加文件。
- **StealthDeck 说文件不是主题，或者读不了它。** 检查逗号、引号和花括号。最常见的是少了一个 `,`，或者在 `}` 前面多了一个 `,`。
- **StealthDeck 说还缺图片，或者无法读取图片。** 检查图片是否在 `pictures` 文件夹里，以及 `theme.json` 里写的名称是否完全一样，包括大小写。也可以点击图片旁边的**选择…**，然后选择图片：在 Mac App Store 版的 StealthDeck 里，只能这样做。
- **在文件窗口里找不到 theme.json。** 记事本可能把它存成了 `theme.json.txt`。把“保存类型”设为**所有文件**，再保存一次。在 Mac 上，文件名可能以 `.txt` 结尾：再保存一次，并点击**使用.json**。
- **其他问题。** 请看[出问题时怎么办](if-something-goes-wrong.md)。
