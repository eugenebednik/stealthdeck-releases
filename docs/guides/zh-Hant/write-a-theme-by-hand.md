---
lang: zh-Hant
guides: "StealthDeck 指南"
unofficial: "StealthDeck 是非官方的獨立應用程式，未獲 Roberts Space Industries 或 Cloud Imperium Games 認可或支援。"
website: https://stealthdeck.app/zh-Hant/
title: 手寫主題
order: 14
summary: 在一個很短的文字檔裡寫主題，把圖片放在旁邊，再新增到 StealthDeck。
translated-from: b354943a215e7c2bb87cd81846decd193467c262
---

主題是一個很短的文字檔。如果你喜歡打字，可以自己用簡單的文字編輯器來寫，例如 Windows 的記事本。這份指南教你怎樣做。

## 會遇到的詞

- **檔案：** 儲存在電腦上的一樣東西，例如一張照片或一段文字。它有名稱，例如 `theme.json`。
- **資料夾：** 電腦上存放檔案的地方，就像一個抽屜。
- **JSON：** 用文字寫設定的一種方式。名稱和文字寫在 "引號" 裡，每個名稱後面寫 `:`，兩個設定之間寫 `,`，用大括號 `{ }` 把一組設定括在一起。

## 第 1 步：建立資料夾

1. 在電腦上建立一個資料夾，例如在桌面上。把它命名為 `My Theme`。
2. 在裡面再建一個名為 `pictures` 的資料夾。
3. 把背景圖片放進 `pictures` 資料夾，例如 `sunset.png`。

現在資料夾是這樣的（`theme.json` 會在第 2 步寫）：

```
My Theme
├── theme.json        (you write this in Step 2)
└── pictures
    └── sunset.png
```

## 第 2 步：寫主題

這些步驟適用於 Windows。在其他電腦上，只有文字編輯器不同：

- **Mac**：開啟**文字編輯**，先按一下**格式** › **製作純文字格式**。寫好下面的主題，然後以 `theme.json` 為名儲存到 `My Theme` 資料夾。如果「文字編輯」詢問要使用哪個副檔名，請按一下**使用.json**。
- **Linux**：用任何文字編輯器，把檔案以 `theme.json` 為名儲存到 `My Theme` 資料夾。

在 Windows 上：

1. 開啟**記事本**。
2. 輸入或複製這個最小的主題：

   ```json
   {
     "stealthdeck": "theme",
     "name": "Hot Pink",
     "colours": { "accent": "#FF3EA5" }
   }
   ```

   主題只需要前兩行。沒有寫的內容，都會和 StealthDeck 內建的主題 Deep Space 一樣。這個主題只是把強調色變成亮粉紅色。
3. 按一下**檔案** › **另存新檔**。
4. 開啟你的 `My Theme` 資料夾。
5. 在「存檔類型」旁邊選擇**所有檔案**。
6. 檔案名稱輸入 `theme.json`。
7. 在「編碼」旁邊選擇 **UTF-8**，然後按一下**儲存**。

## 第 3 步：新增到 StealthDeck

1. 在 StealthDeck 裡按一下左邊的**主題**（在控制台上，它在**選單**裡）。
2. 按一下**新增主題**，然後按一下**從檔案新增**。
3. 開啟你的 `My Theme` 資料夾，按一下 `theme.json`，然後按一下**開啟**。StealthDeck 會顯示**檢查**這一步：主題的名稱，以及所有不對的地方。也可以不做第 2、3 步，直接把 `theme.json` 拖到 StealthDeck 視窗上再放開。
4. 按一下**新增到 StealthDeck**。主題現在在你的清單裡了。

`theme.json` 旁邊資料夾裡的圖片，StealthDeck 會自己找到。

**Mac App Store 版的 StealthDeck** 做不到這一點：Apple 只允許從那裡下載的應用程式開啟你自己選擇的檔案。在**檢查**這一步，按一下每張圖片旁邊的**選擇…**，然後選擇圖片。

## 一個帶圖片的完整主題

這個主題幾乎什麼都有。把裡面的值改成你喜歡的。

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

各個部分的意思：

- **`colours`**：九種顏色。請看[更改顏色](change-the-colours.md)。
- **`background`**：方塊後面的內容。`"file"` 是主題資料夾裡圖片的名稱：`pictures/sunset.png`。`"darken": 30` 讓它變暗 30%。
- **`fonts`**：字型。字型名稱要和[選擇字型](choose-fonts.md)裡寫的完全一樣。
- **`tiles`**：每個方塊的樣子。`"surface": "solid"` 會去掉玻璃。`"raised": 6` 讓方塊像真正的按鈕一樣立起來。
- **`buttons`**：只用於可以按的方塊。`"on"` 裡面的內容只在按鈕開啟時使用。
- **`readings`**：用於只顯示數值的方塊。
- **`styles`**：有名稱的外觀，可以在**樣式**中用在你選定的按鈕上。

每一個鍵、每一個值和每一個數值範圍，都在[主題檔案詳解](../../themes.md)裡。

## 容易忘記的規則

- 要寫 `colours` 和 `colour`，不要寫 `colors` 和 `color`。
- 兩個設定之間寫 `,`，但一組中最後一個設定後面不寫。
- 使用直引號 `"`，不要用彎引號 `“ ”`。記事本用的是直引號；有些文書軟體不是，所以不要用 Word 寫主題。
- 在圖片名稱裡，資料夾之間用 `/`：`pictures/sunset.png`。絕不要寫網址，也不要寫以 `C:` 或 `/` 開頭的位置。
- 數字不加引號：寫 `"darken": 30`，不要寫 `"darken": "30"`。

## 做更改

想更改主題，就在文字編輯器裡修改 `theme.json`，儲存，再用**從檔案新增**重新新增。StealthDeck 會把它作為新主題新增，並在名稱後面加上「 2」。用**刪除主題**刪掉舊的。

也可以在 StealthDeck 裡用滑鼠更改其餘部分：它現在和其他主題完全一樣。

## 給喜歡工具的人

一些免費的編輯器，例如 Visual Studio Code，可以在你輸入時檢查主題。為此需要 StealthDeck 說明文件裡的檔案 [theme.schema.json](../../theme.schema.json)。在 Visual Studio Code 裡開啟設定，搜尋「json schemas」，把 `theme.json` 和這個檔案關聯起來。之後，編輯器會在錯誤下面畫線，並解釋你指向的每一個設定。

## 如果出了問題

- **StealthDeck 說有什麼不對。** 它會說明是哪個主題、哪個位置，以及該怎麼做，例如 `「Sunset Console」中的 buttons → on → glow 的值是 60。它可以是 0 到 40。` 在檔案裡修正那個位置，儲存，然後重新新增檔案。
- **StealthDeck 說檔案不是主題，或者讀不了它。** 檢查逗號、引號和大括號。最常見的是少了一個 `,`，或者在 `}` 前面多了一個 `,`。
- **StealthDeck 說還缺圖片，或者無法讀取圖片。** 檢查圖片是否在 `pictures` 資料夾裡，以及 `theme.json` 裡寫的名稱是否完全一樣，包括大小寫。也可以按一下圖片旁邊的**選擇…**，然後選擇圖片：在 Mac App Store 版的 StealthDeck 裡，只能這樣做。
- **在檔案視窗裡找不到 theme.json。** 記事本可能把它存成了 `theme.json.txt`。把「存檔類型」設為**所有檔案**，再儲存一次。在 Mac 上，檔名可能以 `.txt` 結尾：再儲存一次，並按一下**使用.json**。
- **其他問題。** 請看[出問題時怎麼辦](if-something-goes-wrong.md)。
