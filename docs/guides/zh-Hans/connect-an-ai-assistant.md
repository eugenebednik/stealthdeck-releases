---
lang: zh-Hans
guides: "StealthDeck 指南"
unofficial: "StealthDeck 是非官方的独立应用，未获得 Roberts Space Industries 或 Cloud Imperium Games 的认可或支持。"
website: https://stealthdeck.app/zh-Hans/
title: 让 AI 助手制作主题
order: 13
summary: 把 Claude Desktop、Claude Code 或其他 AI 助手连接到 StealthDeck，让它为你制作主题，并检查主题的样子。
translated-from: a19c5d0bc831aaf26e03cbd16eb73fb7b1d3e51f
---

AI 助手是你电脑上的一种程序，你用文字告诉它要做什么，例如 Claude Desktop 或 Claude Code。连接到 StealthDeck 之后，它可以直接在 StealthDeck 里为你制作主题。你写下愿望，例如“让我的按钮看起来像 80 年代的街机”，助手就会制作主题，查看它的图像，修正不满意的地方，然后保存。

不需要来回复制和粘贴。（想改用网站上的 AI 聊天？请看[用 AI 聊天制作主题](make-a-theme-with-an-ai-chat.md)。）

## 助手能做什么，不能做什么

它**可以**：

- 制作新主题，更改你制作的主题；
- 复制 StealthDeck 自带的主题，然后更改副本；
- 画背景图片，或者添加你电脑上的图片、视频或字体；
- 查看主题在手机或平板电脑上的样子；
- 在 StealthDeck 窗口里显示一个主题。

它**不可以**：

- 更改 StealthDeck 自带的主题；
- 更改你的布局，或者按钮发送的内容；
- 查看或更改你的手机和平板电脑，或者配对新的设备；
- 在你的游戏里按下任何东西，或者看到游戏里的任何内容。

它做的每一次更改都会显示在 StealthDeck 里，旁边有**撤销**。

## 开始之前

- StealthDeck 已打开。
- 同一台电脑上已安装 AI 助手，例如 Claude Desktop 或 Claude Code。其他助手也可以，只要它们支持“MCP 服务器”（AI 助手连接其他程序的方式）。

**Mac App Store 版的 StealthDeck** 做不到这一点：Apple 不允许其他程序连接从那里下载的应用。如果系统显示你未满 13 岁，StealthDeck 也不会提供这个功能。请改为参阅[用 AI 聊天制作主题](make-a-theme-with-an-ai-chat.md)。

## 第 1 步：开启 AI 连接

在你开启之前，AI 连接是关闭的。

1. 在 StealthDeck 里点击左边的**主题**（在控制台上，它在**菜单**里）。
2. 点击**新建主题**，然后点击**用 AI 制作主题**。
3. 选择**这台电脑上的 AI 助手**（在 Mac 上：**这台 Mac 上的 AI 助手**）。
4. 点击**开启**。

## 第 2 步：连接助手

这只需要做一次。在 StealthDeck 里选择你的助手，然后按照它的步骤做。在 Linux 上，可以选择 **Claude Code** 或**其他助手**。

### Claude Desktop

1. 点击**安装到 Claude Desktop**。
2. Claude Desktop 会打开并显示 StealthDeck。点击那里的安装按钮。

如果 Claude Desktop 没有打开，请检查这台电脑上是否安装了它，然后再次点击**安装到 Claude Desktop**。

### Claude Code

1. 点击**复制命令**。
2. 打开终端。（在 Windows 上：按 Windows 键，输入 **Terminal**，然后按 Enter 键。在 Mac 上：按 ⌘ 和空格键，输入 **Terminal**，然后按回车键。）
3. 按 Ctrl+V 粘贴命令（在 Mac 上按 ⌘V，在 Linux 终端里按 Ctrl+Shift+V），然后按 Enter 键。
4. 重新启动 Claude Code。现在它在任何项目里都能使用 StealthDeck。

### 其他助手

1. 点击**复制配置**。
2. 助手的帮助里会说明在哪里添加“MCP 服务器”（MCP server）。把配置粘贴到那里。
3. 重新启动助手。

## 第 3 步：向助手提出要求

助手连接后，StealthDeck 会显示**已连接**和助手的名称。（如果没有，请向助手问一件和 StealthDeck 有关的事：它就会连接。）

向助手写下你的愿望。例如：

- “给我做一个 StealthDeck 主题，要有 80 年代街机的厚实按钮和霓虹日落。”
- “复制 Deep Space，把它变成绿色电脑终端的样子。”
- “把我的 Arcade 84 主题的按钮做得更圆，再给我看看平板电脑上的预览。”

助手会了解 StealthDeck 主题的工作方式，制作主题，并检查它的图像。做完之后，在**主题**里找到这个主题，再到**设备**里为手机或平板电脑选择它。

## 撤销更改

助手更改过的主题会显示**由你的 AI 助手更改**。

- 点击**撤销**，主题会回到助手更改之前的样子。
- 如果这个主题是助手制作的，**撤销**会把它删除。

一旦你自己更改了这个主题，这个撤销就会消失：你自己的更改优先。

StealthDeck 退出后，撤销也会消失，例如电脑重新启动或 StealthDeck 更新之后。想保住一个主题，请先点击**创建副本**，再让助手更改它。

## 关闭连接

1. 点击**主题**，然后点击**新建主题**下面的 AI 连接按钮。它显示**AI 连接已开启**，连接着助手时则显示助手的名称。
2. 点击**关闭**。

助手会马上断开，在你重新开启之前无法再连接。即使重新启动，StealthDeck 也会记住你的选择。

## 值得知道

- **你的游戏信息不会外泄。** AI 助手通常会把看到的内容发送到互联网上开发公司的电脑。所以，助手绝不会得到游戏里的任何东西：它看到的图像里是虚构的数值，不是你的。它也不会知道你电脑的名称、你的设备或口令。
- **助手能看到什么：** 你的主题，你的图片、视频和字体的名称，以及它要求查看的主题图像，包括你设为背景的图片。
- **只有这台电脑上、以你的身份登录运行的程序才能连接。** 其他的，StealthDeck 一律拒绝。
- **图片必须是你可以使用的。** 请助手画原创的图，不要照搬游戏的美术作品：请看[可以使用和分享的图片、视频和字体](pictures-videos-and-fonts.md)。

## 如果出了问题

**助手说“Open StealthDeck on this computer and switch on the AI connection”（请在这台电脑上打开 StealthDeck，并开启 AI 连接）。** StealthDeck 没有打开，或者 AI 连接是关闭的。打开 StealthDeck，再做一遍第 1 步。

**助手说 StealthDeck 窗口画不出预览。** 打开 StealthDeck 窗口，然后再请助手试一次。

**Claude Desktop 或 Claude Code 说无法启动与 StealthDeck 的连接。** StealthDeck 的位置可能变了，例如重新安装之后。在 Claude Desktop 里，再做一遍第 2 步：新的配置会代替旧的。在 Claude Code 里，请先照下一条回答移除旧的配置。

**Claude Code 说“MCP server stealthdeck already exists”（MCP 服务器 stealthdeck 已经存在）。** 它里面还是旧的配置。把下面的命令粘贴到终端，然后按 Enter 键：

```
claude mcp remove --scope user stealthdeck
```

然后再做一遍第 2 步。

**助手的更改被拒绝，并显示一句话。** StealthDeck 会检查每个主题，并说明哪里不对，例如 `In "Arcade 84", buttons → on → glow is 60. It can be 0 to 40.`（“Arcade 84”中的 buttons → on → glow 的值为 60。它可以是 0 到 40。）助手也会看到这句话，通常会自己修正。

更多帮助：[出问题时怎么办](if-something-goes-wrong.md)。
