---
lang: zh-Hans
guides: "StealthDeck 指南"
unofficial: "StealthDeck 是非官方的独立应用，未获得 Roberts Space Industries 或 Cloud Imperium Games 的认可或支持。"
website: https://stealthdeck.app/zh-Hans/
title: 设置游戏
order: 1
summary: 开启 StealthDeck 需要的游戏设置，无论它在游戏电脑上还是在另一台电脑上运行。
translated-from: 310b4504c904b2d7ca988887b50e032a2bf2a842
---

StealthDeck 读取 Star Citizen 提供的飞船和角色信息，并在你按下按钮时操作游戏。只有你开启之后，游戏才会这样做。需要的设置都在游戏里的同一个地方。

第一次启动 StealthDeck 时，设置向导会一步一步带你完成，并检查每一步。它还会问你是否允许 StealthDeck 用语音提醒你：请参阅[语音警告](voice-warnings.md)。在向导里，以及之后在设置里，点击**没有游戏也能试用**，StealthDeck 会显示虚构的数值，不会向游戏发送任何内容。想再设置一遍：**设置 › 设置检查 › 重新进行设置**。

## 游戏中的设置

在游戏电脑上启动 Star Citizen，打开 **Options › Comms, FOIP, VR & Head Tracking**（选项 › 通讯、FOIP、VR 和头部追踪）。滚动到列表末尾。

1. **Game Telemetry: Yes**（游戏遥测：是）。StealthDeck 的所有功能都需要它。开启后，游戏会生成一个口令；在同一台电脑上，StealthDeck 会自己找到它。
2. **Game Telemetry Actions: Yes**（遥测操作：是）。起落架、灯光等会操作游戏的按钮需要它。它默认是关闭的。不开启的话，StealthDeck 仍然会显示数值，但它的按钮按不动任何东西。
3. **Local Services Access: External**（本地服务访问：外部）。只有在另一台电脑（例如 Mac 或笔记本电脑）上运行 StealthDeck，或者[让手机直接连接游戏](connect-without-the-pc.md)时才需要。其他情况下，保持 Local Only（仅本地）就行。

然后进入游戏世界并坐上飞船的座位，就会显示数值。在游戏菜单和加载画面里，还没有可显示的内容。

## StealthDeck 会一直检查

“设置 › 设置检查”会显示每一项检查。有一项没通过时，窗口上方会出现一条提示，告诉你该做的那一件事。StealthDeck 在后台运行时，会用系统通知提醒你一次（可以在“设置 › 通知”中关闭）。游戏只是关闭了，不会发通知：只有那条提示会显示。

你的手机和平板电脑也会在屏幕上方显示同样的警告。检查通过后，它会自动消失。按钮上有一把小锁，表示它们还不会操作任何东西：轻点一个，它会告诉你原因。

检查没有通过时，它的标题也会说明，例如“游戏没有响应”。

| 检查 | 什么时候没通过 |
|---|---|
| 游戏有响应 | 游戏没有运行，Game Telemetry 没有开启，或者（从另一台电脑上）Local Services Access 设成了 Local Only，或者被防火墙挡住了。 |
| 游戏接受口令 | 口令变了，例如在游戏里点了 Regenerate（重新生成）。在游戏电脑上，StealthDeck 会自己取得新口令；在另一台电脑上，请重新输入。 |
| 按钮可以操作游戏 | 在你第一次按下按钮之前，会显示“尚未确认”：游戏不会告知 Game Telemetry Actions 是否已开启。游戏执行了一次操作后，这一项就通过了。 |
| 手机和平板电脑可以连接 | 已经配对了手机或平板电脑，但共享是关闭的：请在“设备”中开启。或者这台电脑没有连接家庭网络，或者另一个程序占用了 StealthDeck 的端口：请看[手机无法连接时怎么办](phone-cannot-connect.md)。 |

StealthDeck 绝不会为了检查而按下任何东西：它只看游戏已经提供的信息。

## 在另一台电脑上使用 StealthDeck

StealthDeck 可以在你家庭网络中的另一台电脑上运行，例如 Mac、Linux 电脑或笔记本电脑，并读取游戏电脑上的游戏。

1. 在游戏电脑上，设置好上面的三项，其中 **Local Services Access: External**。
2. 当 Windows 询问时，允许 Star Citizen 在**专用**网络上通过防火墙。如果错过了这个询问：Windows 安全中心 › 防火墙和网络保护 › 允许应用通过防火墙 › Star Citizen › 专用。
3. 在另一台电脑的 StealthDeck 里，打开**设置 › 游戏在哪里运行**。如果它问你，选择**在我家庭网络中的另一台电脑上**（Mac 不会问：游戏不能在 Mac 上运行）。输入游戏电脑的名称或地址（例如 `GAMING-PC` 或 `192.168.1.20`），然后点击**使用此地址**。要在游戏电脑上找到地址，请打开 Windows 设置 › 网络和 Internet，点击网络名称下方的“属性”，找到“IPv4 地址”：用点隔开的四个数字。如果没有在游戏里改过，端口就是 2942；改过的话，把它加在后面，例如 `192.168.1.20:3000`。StealthDeck 会马上检查游戏电脑在那里是否有响应。
4. 输入一次游戏的口令：在游戏里，**Game Telemetry Passphrase** 按钮可以复制它，但只能在游戏电脑上复制。要看到它，请把它粘贴到那台电脑的记事本里（不需要保存），再照着输入到 StealthDeck。输入框旁边的眼睛按钮可以显示你输入的内容。StealthDeck 会把它保存在运行 StealthDeck 的那台电脑的密钥库中（在 Mac 上是钥匙串）。

**在 Mac 上**，macOS 会问一次是否允许 StealthDeck 查找本地网络中的设备。请点击**允许**：StealthDeck 就是这样连接游戏电脑，以及你的手机和平板电脑的。如果你点击了“不允许”，请打开**系统设置 › 隐私与安全性 › 本地网络**，然后开启 StealthDeck。

StealthDeck 只读取你自己网络中的游戏：互联网上的地址会被拒绝。

**游戏自己的警告**。两台电脑之间的连接没有加密。你网络中的其他设备可能读取口令和你的遥测数据；如果开启了 Game Telemetry Actions，还可能操作你的游戏。请只在你信任的网络中使用，例如家里的 Wi-Fi，绝不要在公共 Wi-Fi 上使用。

## 在 Linux 上

Star Citizen 是为 Windows 制作的。有些玩家用 Wine 或 Proton 在 Linux 上运行它。游戏开发商对这两种方式都没有任何说明，所以游戏更新后，效果可能会有变化。

**游戏在这台 Linux 电脑上运行。** 选择**在这台电脑上**，并让 **Local Services Access** 保持 Local Only。启动游戏：游戏运行时，StealthDeck 会找到它，并从游戏自己的设置里读取口令。

**游戏在另一台电脑上运行。** 请按照上面的“在另一台电脑上使用 StealthDeck”操作。如果运行游戏的电脑也是 Linux，并且有防火墙，请在上面为你的家庭网络开放 TCP 端口 2942。

**口令保存在哪里。** 你输入口令后，StealthDeck 会把它保存在系统的密钥环里，例如 GNOME Keyring 或 KWallet。如果没有密钥环，或者它一直锁着，StealthDeck 会告诉你，并在每次启动时询问口令。它绝不会把口令写进文件。
