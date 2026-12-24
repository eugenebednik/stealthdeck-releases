---
lang: zh-Hant
guides: "StealthDeck 指南"
unofficial: "StealthDeck 是非官方的獨立應用程式，未獲 Roberts Space Industries 或 Cloud Imperium Games 認可或支援。"
website: https://stealthdeck.app/zh-Hant/
title: 設定遊戲
order: 1
summary: 開啟 StealthDeck 需要的遊戲設定，無論它在遊戲電腦上還是在另一台電腦上執行。
translated-from: 310b4504c904b2d7ca988887b50e032a2bf2a842
---

StealthDeck 讀取 Star Citizen 提供的飛船和角色資訊，並在你按下按鈕時操作遊戲。只有你開啟之後，遊戲才會這樣做。需要的設定都在遊戲裡的同一個地方。

第一次啟動 StealthDeck 時，設定精靈會一步一步帶你完成，並檢查每一步。它也會問你是否允許 StealthDeck 用語音提醒你：請參閱[語音警告](voice-warnings.md)。在精靈裡，以及之後在設定裡，按一下**沒有遊戲也能試用**，StealthDeck 會顯示虛構的數值，不會向遊戲傳送任何內容。想再設定一遍：**設定 › 設定檢查 › 重新進行設定**。

## 遊戲中的設定

在遊戲電腦上啟動 Star Citizen，開啟 **Options › Comms, FOIP, VR & Head Tracking**（選項 › 通訊、FOIP、VR 和頭部追蹤）。捲動到清單最下方。

1. **Game Telemetry: Yes**（遊戲遙測：是）。StealthDeck 的所有功能都需要它。開啟後，遊戲會產生一個通關密語；在同一台電腦上，StealthDeck 會自己找到它。
2. **Game Telemetry Actions: Yes**（遙測動作：是）。起落架、燈光等會操作遊戲的按鈕需要它。它預設是關閉的。不開啟的話，StealthDeck 仍然會顯示數值，但它的按鈕按不動任何東西。
3. **Local Services Access: External**（本機服務存取：外部）。只有在另一台電腦（例如 Mac 或筆記型電腦）上執行 StealthDeck，或者[讓手機直接連線到遊戲](connect-without-the-pc.md)時才需要。其他情況下，保持 Local Only（僅本機）就行。

然後進入遊戲世界並坐上飛船的座位，就會顯示數值。在遊戲選單和載入畫面裡，還沒有可顯示的內容。

## StealthDeck 會一直檢查

「設定 › 設定檢查」會顯示每一項檢查。有一項沒通過時，視窗上方會出現一條提示，告訴你該做的那一件事。StealthDeck 在背景執行時，會用系統通知提醒你一次（可以在「設定 › 通知」中關閉）。遊戲只是關閉了，不會發通知：只有那條提示會顯示。

你的手機和平板電腦也會在螢幕上方顯示同樣的警告。檢查通過後，它會自動消失。按鈕上有一個小鎖，表示它們還不會操作任何東西：點一下其中一個，它會告訴你原因。

檢查沒有通過時，它的標題也會說明，例如「遊戲沒有回應」。

| 檢查 | 什麼時候沒通過 |
|---|---|
| 遊戲有回應 | 遊戲沒有執行，Game Telemetry 沒有開啟，或者（從另一台電腦上）Local Services Access 設成了 Local Only，或者被防火牆擋住了。 |
| 遊戲接受通關密語 | 通關密語變了，例如在遊戲裡點了 Regenerate（重新產生）。在遊戲電腦上，StealthDeck 會自己取得新通關密語；在另一台電腦上，請重新輸入。 |
| 按鈕可以操作遊戲 | 在你第一次按下按鈕之前，會顯示「尚未確認」：遊戲不會告知 Game Telemetry Actions 是否已開啟。遊戲執行了一次動作後，這一項就通過了。 |
| 手機和平板電腦可以連線 | 已經配對了手機或平板電腦，但共享是關閉的：請在「裝置」中開啟。或者這台電腦沒有連上家用網路，或者另一個程式佔用了 StealthDeck 的連接埠：請看[手機無法連線時怎麼辦](phone-cannot-connect.md)。 |

StealthDeck 絕不會為了檢查而按下任何東西：它只看遊戲已經提供的資訊。

## 在另一台電腦上使用 StealthDeck

StealthDeck 可以在你家用網路中的另一台電腦上執行，例如 Mac、Linux 電腦或筆記型電腦，並讀取遊戲電腦上的遊戲。

1. 在遊戲電腦上，設定好上面的三項，其中 **Local Services Access: External**。
2. 當 Windows 詢問時，允許 Star Citizen 在**私人**網路上通過防火牆。如果錯過了這個詢問：Windows 安全性 › 防火牆與網路保護 › 允許應用程式通過防火牆 › Star Citizen › 私人。
3. 在另一台電腦的 StealthDeck 裡，開啟**設定 › 遊戲在哪裡執行**。如果它問你，選擇**在我家用網路中的另一台電腦上**（Mac 不會問：遊戲不能在 Mac 上執行）。輸入遊戲電腦的名稱或位址（例如 `GAMING-PC` 或 `192.168.1.20`），然後按一下**使用這個位址**。要在遊戲電腦上找到位址，請開啟 Windows 設定 › 網路和網際網路，按一下網路名稱下方的「內容」，找到「IPv4 位址」：用點隔開的四個數字。如果沒有在遊戲裡改過，連接埠就是 2942；改過的話，把它加在後面，例如 `192.168.1.20:3000`。StealthDeck 會馬上檢查遊戲電腦在那裡是否有回應。
4. 輸入一次遊戲的通關密語：在遊戲裡，**Game Telemetry Passphrase** 按鈕可以複製它，但只能在遊戲電腦上複製。要看到它，請把它貼到那台電腦的記事本裡（不需要儲存），再照著輸入到 StealthDeck。輸入欄旁邊的眼睛按鈕可以顯示你輸入的內容。StealthDeck 會把它儲存在執行 StealthDeck 的那台電腦的金鑰儲存區中（在 Mac 上是鑰匙圈）。

**在 Mac 上**，macOS 會問一次是否允許 StealthDeck 尋找區域網路上的裝置。請按一下**允許**：StealthDeck 就是這樣連到遊戲電腦，以及你的手機和平板電腦。如果你按了「不允許」，請開啟**系統設定 › 隱私權與安全性 › 區域網路**，然後開啟 StealthDeck。

StealthDeck 只讀取你自己網路中的遊戲：網際網路上的位址會被拒絕。

**遊戲自己的警告**。兩台電腦之間的連線沒有加密。你網路中的其他裝置可能讀取通關密語和你的遙測資料；如果開啟了 Game Telemetry Actions，還可能操作你的遊戲。請只在你信任的網路中使用，例如家裡的 Wi-Fi，絕不要在公共 Wi-Fi 上使用。

## 在 Linux 上

Star Citizen 是為 Windows 製作的。有些玩家用 Wine 或 Proton 在 Linux 上執行它。遊戲開發商對這兩種方式都沒有任何說明，所以遊戲更新後，效果可能會有變化。

**遊戲在這台 Linux 電腦上執行。** 選擇**在這台電腦上**，並讓 **Local Services Access** 保持 Local Only。啟動遊戲：遊戲執行時，StealthDeck 會找到它，並從遊戲自己的設定裡讀取通關密語。

**遊戲在另一台電腦上執行。** 請按照上面的「在另一台電腦上使用 StealthDeck」操作。如果執行遊戲的電腦也是 Linux，並且有防火牆，請在上面為你的家用網路開放 TCP 連接埠 2942。

**通關密語儲存在哪裡。** 你輸入通關密語後，StealthDeck 會把它儲存在系統的鑰匙圈裡，例如 GNOME Keyring 或 KWallet。如果沒有鑰匙圈，或者它一直鎖著，StealthDeck 會告訴你，並在每次啟動時詢問通關密語。它絕不會把通關密語寫進檔案。
