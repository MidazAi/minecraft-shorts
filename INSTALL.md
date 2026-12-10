# Installing Minecraft Shorts (free)

You install it once; after that it's there in every chat, in the Claude desktop app (Code tab) and in the Claude Code CLI.

## Fastest: install straight from GitHub (no download)

In Claude Code (the **Code** tab of the Claude desktop app, or `claude` in a terminal), type:

```
/plugin marketplace add MidazAi/minecraft-shorts
/plugin install minecraft-shorts@midaz-minecraft-free
/reload-plugins
```

Or in a terminal: `claude plugin marketplace add MidazAi/minecraft-shorts`, then `claude plugin install minecraft-shorts@midaz-minecraft-free`.

That's it. Skip to **3. Check it works** below. The rest of this page is for installing from the zip.

## Or: upload the zip in the Claude desktop app

1. Download the zip: [direct link](https://github.com/MidazAi/minecraft-shorts/archive/refs/heads/main.zip) (`minecraft-shorts-main.zip`, no account needed). Don't unzip it.
2. In the Claude desktop app open **Customize** (bottom of the left sidebar) → **Plugins** → **Add** → **Upload plugin**, and choose `minecraft-shorts-main.zip`.
3. Claude asks if you trust it: **Install**. (On a Mac, if Safari unzipped it, right-click the folder → **Compress** and upload that zip.)

## 1. Download, unzip and put the folder somewhere safe

1. Download the zip: [direct link](https://github.com/MidazAi/minecraft-shorts/archive/refs/heads/main.zip) (no GitHub account needed). Or on the GitHub page, click the green **Code** button → **Download ZIP**.
2. Unzip it (Windows: right-click the zip → **Extract All**; Mac: double-click it). It contains one folder, `minecraft-shorts-main`.
3. Move the `minecraft-shorts-main` folder to a place where it can stay, for example your **Documents** folder. Claude keeps reading it from there, so don't delete or move it later.
4. Check you have the right folder: `minecraft-shorts-main` contains `README.md`, `INSTALL.md`, a `skills` folder and a hidden `.claude-plugin` folder.
   - Windows "Extract All" sometimes adds an extra folder around it (a second `minecraft-shorts-main` inside the first). Use the inner `minecraft-shorts-main` folder.
   - On a Mac, folders starting with a dot are hidden in Finder. That's normal (press Cmd+Shift+. to show them).

Your path will look like:
- Windows: `C:\Users\YOU\Documents\minecraft-shorts-main`
- Mac: `/Users/YOU/Documents/minecraft-shorts-main`

Tip: to copy the exact path, on Windows Shift + right-click the folder → **Copy as path**; on a Mac, right-click the folder, hold Option → **Copy "minecraft-shorts-main" as Pathname**.

**Always put the path in quotes** (paths with spaces break otherwise).

## 2. Install (pick one way)

### Easiest: let Claude install it (Claude desktop app)

1. Open the Claude desktop app, go to the **Code** tab and choose the `minecraft-shorts-main` folder as the project folder.
2. Paste this and press Enter:

```
Install the Claude Code plugin in this folder for me. Run claude plugin marketplace add with the full path of this folder (in quotes), then run claude plugin install minecraft-shorts@midaz-minecraft-free. Tell me when it's done.
```

3. Allow the two commands when Claude asks.
4. Start a new session (or type `/reload-plugins`). Under **+ → Plugins → Manage plugins** you'll now see `minecraft-shorts`.

### Way A: in a terminal

Open Command Prompt / PowerShell (Windows) or Terminal (Mac) and run these two lines, with your own path:

Windows:
```
claude plugin marketplace add "C:\Users\YOU\Documents\minecraft-shorts-main"
claude plugin install minecraft-shorts@midaz-minecraft-free
```

Mac:
```
claude plugin marketplace add "/Users/YOU/Documents/minecraft-shorts-main"
claude plugin install minecraft-shorts@midaz-minecraft-free
```

If the terminal says `claude` is not found, install the Claude Code CLI first (official page: https://claude.com/claude-code), or use the easiest way above inside the app.

The Claude desktop app reads the same settings, so after this the plugin shows in the app under **+ → Plugins** in the Code tab. If the app was open, restart it.

### Way B: inside a Claude Code session

In a Claude Code session (CLI, or the Code tab if it accepts `/plugin`), type these one at a time:

```
/plugin marketplace add "C:\Users\YOU\Documents\minecraft-shorts-main"
/plugin install minecraft-shorts@midaz-minecraft-free
/reload-plugins
```

(Mac: use your `/Users/YOU/...` path.)

### Way C: just try it once, no install

Start the CLI with the plugin loaded for this session only:

Windows:
```
claude --plugin-dir "C:\Users\YOU\Documents\minecraft-shorts-main"
```

Mac:
```
claude --plugin-dir "/Users/YOU/Documents/minecraft-shorts-main"
```

## 3. Check it works

1. Create a new folder called `minecraft-shorts` (for your videos; not the plugin folder).
2. In the Claude app, open the **Code** tab and choose that folder (or in a terminal: `cd` into it and run `claude`).
3. Type `/minecraft-shorts:start`. Claude explains the workflow and tells you the first step.

Type `/minecraft-shorts` to see every command in the list.

Already have the free Town Shorts (`town-shorts@midaz-free`) or Map Shorts (`map-shorts@midaz-map-free`) plugin? They all work side by side: they have different names.

## Update or remove

- Update to a new version: `claude plugin marketplace update midaz-minecraft-free`, then `claude plugin update minecraft-shorts@midaz-minecraft-free`. (From the zip: replace the `minecraft-shorts-main` folder with the new one first, or reinstall.)
- Remove: `claude plugin uninstall minecraft-shorts@midaz-minecraft-free`, then `claude plugin marketplace remove midaz-minecraft-free`.

## Need help?

Ask in the community **Midaz | Ai Animation Lab**: https://www.skool.com/midaz-ai-animation-lab-7255/about

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
