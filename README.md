# Momentum's Stud UI v1 (free)

Simulator-style Roblox UI you can build in one line of code: chunky 3D stud buttons, glass windows, spinning sunbursts, rarity tabs and bouncy menus. Comes with a Claude Code skill that builds any new screen in the same style.

Made by **@momentumcash**. Free to use in your games.

![HUD + Rebirth](pics/hud-rebirth.jpg)

![Daily Rewards + Index](pics/daily-index.jpg)

## What you get

| Part | What it does |
|---|---|
| `src/StudUI.luau` | Builds buttons, windows, shop cards, item slots, panels, progress bars and badges |
| `src/StudMotion.luau` | Hover and press bounce, menu open/close with blur, idle animations, sounds, phone scaling |
| `src/CheckUIIcons.luau` | 1022 ready icons with real Roblox image ids |
| `examples/` | Shop, HUD, Rebirth, Daily Rewards, Index with tabs, and a menu controller |
| `SKILL.md` + `references/` | The Claude Code skill: colors, fonts, layouts, motion and a QA checklist |

## Set it up with your AI (easiest)

Connect Roblox Studio to Claude Code first: in Studio, **Assistant** > **...** > **Manage MCP Servers** > **Quick connect** > **Claude Code**. Open your game in Studio, then paste this into Claude Code:

```
Set up Momentum's Stud UI v1 from https://github.com/momentumcash/momentums-stud-ui-v1
Download it and copy the whole folder into ~/.claude/skills/momentums-stud-ui-v1,
then put StudUI, StudMotion and CheckUIIcons in ReplicatedStorage in my open Roblox Studio game
and build the HUD from examples/02_Hud.luau into StarterGui so I can see it.
```

## Or set it up yourself

1. Download this repo: green **Code** button > **Download ZIP**, then unzip it.
2. In Roblox Studio, make three ModuleScripts in **ReplicatedStorage** named `StudUI`, `StudMotion` and `CheckUIIcons`, and paste in the matching files from `src/`. (Using Rojo? `default.project.json` does this for you.)
3. Make one more ModuleScript in **ReplicatedStorage** named `Hud` and paste in `examples/02_Hud.luau`.
4. Paste this into the **Command Bar** (View > Command Bar) and press Enter. The HUD appears in StarterGui:

```lua
local RS = game.ReplicatedStorage
require(RS.Hud)(require(RS.StudUI), require(RS.CheckUIIcons), game.StarterGui)
```

The other examples work the same way (Shop, Rebirth, Daily Rewards, Index). `06_MenuController` is a LocalScript that adds the animations and sounds.

Want the skill too? Copy this folder into `~/.claude/skills/momentums-stud-ui-v1/` (Windows: `C:\Users\<you>\.claude\skills\`) and restart Claude Code.

## Licence

MIT. Free to use in your games. Credits: `CREDITS.md`.
