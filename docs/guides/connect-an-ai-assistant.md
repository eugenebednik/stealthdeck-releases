---
lang: en
guides: "StealthDeck guides"
unofficial: "StealthDeck is unofficial and independent. It is neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games."
website: https://stealthdeck.app/
title: Let an AI assistant make themes
order: 13
summary: Connect Claude Desktop, Claude Code or another AI assistant to StealthDeck, so it can make a theme for you and check how it looks.
---

An AI assistant is a program on your computer that you write to, such as Claude Desktop or
Claude Code. Connected to StealthDeck, it can make a theme for you right inside StealthDeck. You write
your wish, such as "make my buttons look like 80s arcade buttons", and the assistant makes the
theme, looks at a picture of it, fixes what it doesn't like, and saves it.

You don't need to copy or paste anything back and forth. (If you'd rather use an AI chat on a
website, see [Make a theme with an AI chat](make-a-theme-with-an-ai-chat.md).)

## What the assistant can and can't do

It **can**:

- make new themes, and change the themes you made;
- copy a theme that comes with StealthDeck, and change the copy;
- draw a background picture, or add a picture, video or font from your computer;
- look at a picture of a theme on a phone or tablet;
- show a theme in StealthDeck's window.

It **can't**:

- change the themes that come with StealthDeck;
- change your layouts, or what a button sends;
- see or change your phones and tablets, or connect new ones;
- press anything in your game, or see anything from your game.

Every change it makes shows in StealthDeck, with an **Undo** button.

## Before you start

- StealthDeck is open.
- An AI assistant is installed on the same computer, such as Claude Desktop or Claude Code.
  Other assistants work too, if they can use "MCP servers" (the way AI assistants connect to
  other programs).

**StealthDeck from the Mac App Store** can't do this: Apple lets no other program into an app
from there. If your system says that you are under 13, StealthDeck doesn't offer it either.
[Make a theme with an AI chat](make-a-theme-with-an-ai-chat.md) instead.

## Step 1: Switch on the AI connection

The AI connection is off until you switch it on.

1. In StealthDeck, click **Themes** on the left (on the Deck, under **Menu**).
2. Click **New theme**, then **Make a theme with AI**.
3. Choose **An AI assistant on this computer** (on a Mac: **An AI assistant on this Mac**).
4. Click **Switch on**.

## Step 2: Connect your assistant

You do this once. Choose your assistant in StealthDeck, then follow its steps. On Linux, the choice
is **Claude Code** or **Another assistant**.

### Claude Desktop

1. Click **Install in Claude Desktop**.
2. Claude Desktop opens and shows StealthDeck. Click its install button.

If Claude Desktop doesn't open, check that it is installed on this computer, then click
**Install in Claude Desktop** again.

### Claude Code

1. Click **Copy the command**.
2. Open a terminal. (On Windows: press the Windows key, type **Terminal**, and press Enter.
   On a Mac: press ⌘ and the space bar, type **Terminal**, and press Return.)
3. Paste the command with Ctrl+V (on a Mac, ⌘V; in a Linux terminal, Ctrl+Shift+V), and press
   Enter.
4. Start Claude Code again. It now has StealthDeck in every project.

### Another assistant

1. Click **Copy the setup**.
2. Your assistant's help tells you where to add an "MCP server". Paste the setup there.
3. Start your assistant again.

## Step 3: Ask your assistant

When the assistant has connected, StealthDeck shows **Connected**, with the assistant's name.
(If it doesn't, ask your assistant anything about StealthDeck: it connects then.)

Write your wish to the assistant. For example:

- "Make me a StealthDeck theme with chunky 80s arcade buttons on a neon sunset."
- "Copy Deep Space and make it look like a green computer terminal."
- "Make the buttons of my theme Arcade 84 rounder, and show me a preview on my tablet."

The assistant reads how StealthDeck themes work, makes the theme, and checks a picture of it.
When it's done, find the theme on the **Themes** page, and choose it for your phone or tablet
on the **Devices** page.

## Undo a change

A theme the assistant changed shows **Changed by your AI assistant**.

- Click **Undo** to put the theme back as it was before the assistant changed it.
- If the assistant made the theme, **Undo** removes it.

Once you change the theme yourself, its Undo goes away: your own change counts.

Undo also goes away when StealthDeck quits, for example when your computer restarts or StealthDeck
updates itself. To keep a theme safe, click **Make a copy** before you ask the assistant to change
it.

## Switch it off

1. Click **Themes**, then the AI connection button under **New theme**. It says **AI connection
   on**, or the name of your assistant once one is connected.
2. Click **Switch off**.

The assistant is disconnected at once, and can't connect again until you switch it on. StealthDeck
remembers your choice when it starts again.

## Good to know

- **Your game stays private.** AI assistants usually send what they see to their maker's
  computers on the internet. So the assistant never gets anything from your game: the pictures
  it looks at show made-up readings, never your own. It doesn't learn your computer's name,
  your devices, or your passphrase either.
- **What the assistant does see:** your themes, the names of your pictures, videos and fonts,
  and the pictures of themes it asks for, including any picture you use as a background.
- **Only programs on this computer, signed in as you,** can connect. StealthDeck refuses
  everything else.
- **Pictures must be yours to use.** Ask the assistant to draw its own, not to copy a game's
  artwork: see [Pictures, videos and fonts you may use and share](pictures-videos-and-fonts.md).

## If something goes wrong

**The assistant says "Open StealthDeck on this computer and switch on the AI connection".**
StealthDeck is closed, or the AI connection is off. Open StealthDeck and do Step 1 again.

**The assistant says StealthDeck's window could not draw the preview.**
Open StealthDeck's window, then ask the assistant again.

**Claude Desktop or Claude Code says the StealthDeck connection failed to start.**
StealthDeck may have moved, for example after you installed it again. In Claude Desktop, do Step 2
again: it replaces the old setup. In Claude Code, first remove the old setup, as the next answer
says.

**Claude Code says "MCP server stealthdeck already exists".**
It still has the old setup. Paste this command into a terminal, and press Enter:

```
claude mcp remove --scope user stealthdeck
```

Then do Step 2 again.

**The assistant says StealthDeck refused a change.**
StealthDeck checks every theme and says what's wrong, such as `In "Arcade 84", buttons → on →
glow is 60. It can be 0 to 40.` The assistant reads that too, and usually fixes it by itself.

More help: [If something goes wrong](if-something-goes-wrong.md).
