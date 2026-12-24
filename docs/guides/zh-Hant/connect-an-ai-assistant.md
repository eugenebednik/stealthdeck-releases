---
lang: zh-Hant
guides: "StealthDeck 指南"
unofficial: "StealthDeck 是非官方的獨立應用程式，未獲 Roberts Space Industries 或 Cloud Imperium Games 認可或支援。"
website: https://stealthdeck.app/zh-Hant/
title: 讓 AI 助理製作主題
order: 13
summary: 把 Claude Desktop、Claude Code 或其他 AI 助理連線到 StealthDeck，讓它為你製作主題，並檢查主題的樣子。
translated-from: a19c5d0bc831aaf26e03cbd16eb73fb7b1d3e51f
---

AI 助理是你電腦上的一種程式，你用文字告訴它要做什麼，例如 Claude Desktop 或 Claude Code。連線到 StealthDeck 之後，它可以直接在 StealthDeck 裡為你製作主題。你寫下願望，例如「讓我的按鈕看起來像 80 年代的街機」，助理就會製作主題，查看它的影像，修正不滿意的地方，然後儲存。

不需要來回複製和貼上。（想改用網站上的 AI 聊天？請看[用 AI 聊天製作主題](make-a-theme-with-an-ai-chat.md)。）

## 助理能做什麼，不能做什麼

它**可以**：

- 製作新主題，更改你製作的主題；
- 複製 StealthDeck 內建的主題，然後更改副本；
- 畫背景圖片，或者新增你電腦上的圖片、影片或字型；
- 查看主題在手機或平板電腦上的樣子；
- 在 StealthDeck 視窗裡顯示一個主題。

它**不可以**：

- 更改 StealthDeck 內建的主題；
- 更改你的版面配置，或者按鈕傳送的內容；
- 查看或更改你的手機和平板電腦，或者配對新的裝置；
- 在你的遊戲裡按下任何東西，或者看到遊戲裡的任何內容。

它做的每一次更改都會顯示在 StealthDeck 裡，旁邊有**復原**。

## 開始之前

- StealthDeck 已開啟。
- 同一台電腦上已安裝 AI 助理，例如 Claude Desktop 或 Claude Code。其他助理也可以，只要它們支援「MCP 伺服器」（AI 助理連接其他程式的方式）。

**Mac App Store 版的 StealthDeck** 做不到這一點：Apple 不允許其他程式連線到從那裡下載的應用程式。如果系統顯示你未滿 13 歲，StealthDeck 也不會提供這個功能。請改為參閱[用 AI 聊天製作主題](make-a-theme-with-an-ai-chat.md)。

## 第 1 步：開啟 AI 連線

在你開啟之前，AI 連線是關閉的。

1. 在 StealthDeck 裡按一下左邊的**主題**（在控制台上，它在**選單**裡）。
2. 按一下**新增主題**，然後按一下**用 AI 製作主題**。
3. 選擇**這台電腦上的 AI 助理**（在 Mac 上：**這台 Mac 上的 AI 助理**）。
4. 按一下**開啟**。

## 第 2 步：連線助理

這只需要做一次。在 StealthDeck 裡選擇你的助理，然後按照它的步驟做。在 Linux 上，可以選擇 **Claude Code** 或**其他助理**。

### Claude Desktop

1. 按一下**在 Claude Desktop 中安裝**。
2. Claude Desktop 會開啟並顯示 StealthDeck。按一下那裡的安裝按鈕。

如果 Claude Desktop 沒有開啟，請檢查這台電腦上是否安裝了它，然後再次按一下**在 Claude Desktop 中安裝**。

### Claude Code

1. 按一下**複製指令**。
2. 開啟終端機。（在 Windows 上：按 Windows 鍵，輸入 **Terminal**，然後按 Enter 鍵。在 Mac 上：按 ⌘ 和空白鍵，輸入 **Terminal**，然後按 Return 鍵。）
3. 按 Ctrl+V 貼上指令（在 Mac 上按 ⌘V，在 Linux 終端機裡按 Ctrl+Shift+V），然後按 Enter 鍵。
4. 重新啟動 Claude Code。現在它在任何專案裡都能使用 StealthDeck。

### 其他助理

1. 按一下**複製設定**。
2. 助理的說明裡會說明在哪裡新增「MCP 伺服器」（MCP server）。把設定貼到那裡。
3. 重新啟動助理。

## 第 3 步：向助理提出要求

助理連線後，StealthDeck 會顯示**已連線**和助理的名稱。（如果沒有，請向助理問一件和 StealthDeck 有關的事：它就會連線。）

向助理寫下你的願望。例如：

- 「給我做一個 StealthDeck 主題，要有 80 年代街機的厚實按鈕和霓虹日落。」
- 「複製 Deep Space，把它變成綠色電腦終端機的樣子。」
- 「把我的 Arcade 84 主題的按鈕做得更圓，再給我看看平板電腦上的預覽。」

助理會了解 StealthDeck 主題的工作方式，製作主題，並檢查它的影像。做完之後，在**主題**裡找到這個主題，再到**裝置**裡為手機或平板電腦選擇它。

## 復原更改

助理更改過的主題會顯示**由你的 AI 助理修改**。

- 按一下**復原**，主題會回到助理更改之前的樣子。
- 如果這個主題是助理製作的，**復原**會把它刪除。

一旦你自己更改了這個主題，這個復原就會消失：你自己的更改優先。

StealthDeck 結束後，復原也會消失，例如電腦重新啟動或 StealthDeck 更新之後。想保住一個主題，請先按一下**建立副本**，再讓助理更改它。

## 關閉連線

1. 按一下**主題**，然後按一下**新增主題**下面的 AI 連線按鈕。它顯示**AI 連線已開啟**，有助理連線時則顯示助理的名稱。
2. 按一下**關閉**。

助理會馬上中斷連線，在你重新開啟之前無法再連線。即使重新啟動，StealthDeck 也會記住你的選擇。

## 值得知道

- **你的遊戲資訊不會外洩。** AI 助理通常會把看到的內容傳送到網際網路上開發公司的電腦。所以，助理絕不會得到遊戲裡的任何東西：它看到的影像裡是虛構的數值，不是你的。它也不會知道你電腦的名稱、你的裝置或通關密語。
- **助理能看到什麼：** 你的主題，你的圖片、影片和字型的名稱，以及它要求查看的主題影像，包括你設為背景的圖片。
- **只有這台電腦上、以你的身分登入執行的程式才能連線。** 其他的，StealthDeck 一律拒絕。
- **圖片必須是你可以使用的。** 請助理畫原創的圖，不要照抄遊戲的美術作品：請看[可以使用和分享的圖片、影片和字型](pictures-videos-and-fonts.md)。

## 如果出了問題

**助理說「Open StealthDeck on this computer and switch on the AI connection」（請在這台電腦上開啟 StealthDeck，並開啟 AI 連線）。** StealthDeck 沒有開啟，或者 AI 連線是關閉的。開啟 StealthDeck，再做一遍第 1 步。

**助理說 StealthDeck 視窗畫不出預覽。** 開啟 StealthDeck 視窗，然後再請助理試一次。

**Claude Desktop 或 Claude Code 說無法啟動與 StealthDeck 的連線。** StealthDeck 的位置可能變了，例如重新安裝之後。在 Claude Desktop 裡，再做一遍第 2 步：新的設定會代替舊的。在 Claude Code 裡，請先照下一則回答移除舊的設定。

**Claude Code 說「MCP server stealthdeck already exists」（MCP 伺服器 stealthdeck 已經存在）。** 它裡面還是舊的設定。把下面的指令貼到終端機，然後按 Enter 鍵：

```
claude mcp remove --scope user stealthdeck
```

然後再做一遍第 2 步。

**助理的更改被拒絕，並顯示一句話。** StealthDeck 會檢查每個主題，並說明哪裡不對，例如 `In "Arcade 84", buttons → on → glow is 60. It can be 0 to 40.`（「Arcade 84」中的 buttons → on → glow 的值是 60。它可以是 0 到 40。）助理也會看到這句話，通常會自己修正。

更多說明：[出問題時怎麼辦](if-something-goes-wrong.md)。
