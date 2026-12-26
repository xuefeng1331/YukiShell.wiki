`Super` is the main key (the one with the Windows logo). You can change every shortcut here in **System Settings → Keyboard → Keyboard
Shortcuts**. The menus in the menu bar also show the shortcut next to each item.

## Apps and windows

| Keys | What it does |
| --- | --- |
| `Super+Enter` | terminal |
| `Super+Shift+Enter` | floating terminal |
| `Super+W` / `Super+E` | Chromium / Dolphin (Dolphin opens tiled: full screen on an empty workspace, beside your other windows otherwise) |
| `Super+Shift+W` / `Super+Shift+E` | floating Chromium / Dolphin, centred |
| `Super+Q` | close window |
| `Super+Shift+Q` | force quit: kills an app that stopped responding (also *Force Quit* in the app menu) |
| `Super+Alt+Esc` | pick an app to force quit from a list |
| `Super+F` | fullscreen (press again to go back) |
| `Super+Shift+F` | maximize, keeping the bar and gaps |
| `Super+Alt+Space` | toggle floating / tiled |
| `Super+C` | centre a floating window |
| `Super+Shift+P` | pin a floating window to every workspace |
| `Super+M` / `Super+Shift+M` | minimize / bring minimized windows back |
| `Super+Alt+S` | hide the focused window (again: the next one); with nothing focused, bring them all back |
| `Super+D` | show the desktop: goes to an empty one, and back when you press it again |
| `Super+Shift+Tab` | terminal see-through: solid → glass → clear (terminals only) |
| `Super+Alt+D` | dashboard (fastfetch, clock, cava) |

New windows open **floating in the middle**, at 900 × 560. Dialogs keep their own size. Don't like that? Turn it off in *Settings →
Desktop & Dock → Windows → Open windows floating*. `Super+Alt+Space` still switches one window between floating and tiled.

`Super+Alt+S` brings hidden windows back just like they were: same workspace, same size, same place, full screen too. It does that when
nothing is focused, so when everything is hidden, the workspace is empty, or your pointer is on the empty desktop.

## Moving around

| Keys | What it does |
| --- | --- |
| `Super+1…0` | go to workspace 1–10 |
| `Super+Shift+1…0` | move the window there and follow it |
| `Super+Alt+1…0` | send the window there and stay where you are |
| `Super+Shift+PgDn` / `PgUp` | move the window to the next / previous workspace |
| `Super+Shift+O` | move the window to the next monitor |
| `Super+Scroll` | next / previous workspace, one per wheel notch |
| `Super+Tab` | back to the previous workspace |
| `Super+Arrows` (or `H` `K` `N`) | move focus |
| `Super+Shift+Arrows` | swap with the neighbouring window |
| `Super+Ctrl+Arrows` | resize from the keyboard (hold it) |
| `Super+Left mouse` / `Super+Right mouse` | drag / resize a window |

## Shell

| Keys | What it does |
| --- | --- |
| `Super+Space` | [[Spotlight]] |
| `Super+V` / `Super+.` | clipboard history / emoji |
| `Super+A` | [[Control Center]] |
| `Super+,` | notifications |
| `Super+Shift+N` | Quick Note |
| `Super+Z` | System Settings |
| `Super+/` | every keyboard shortcut (Settings → Keyboard) |
| `Alt+Tab` | window switcher |
| `Ctrl+Alt+W` | wallpaper picker |
| `Print` (or `Super+Shift+S`) / `Shift+Print` / `Ctrl+Print` | screenshot a region / the screen / a window |
| `Super+Alt+R` | start / stop screen recording |
| `Super+Alt+C` | colour picker |
| `Super+G` | [[Game Mode|Game Mode and Performance]] |
| `Super+L` | lock |
| `Super+Shift+R` | restart the shell |
| `Super+Shift+C` | reload the Hyprland config |

## Typing

| Keys | What it does |
| --- | --- |
| `Ctrl+Space` | input method on / off: Vietnamese (Telex) or Pinyin, see [[Languages]] |

## Keys that are missing on purpose

There is no key to quit Hyprland, restart or shut down. It's way too easy to hit one by accident, and always at the worst time. They're in
the menus (the logo menu, *Settings → Power*) and you have to click twice.

## Changing shortcuts

### In Settings

Go to *System Settings → Keyboard → Keyboard Shortcuts*, click a shortcut and press the new keys. *Reset* puts one back. *Reset All
Shortcuts* puts all of them back.

Your changes go to `~/.config/hypr-yukishell/yukishell/keybinds.tsv`. It has one shortcut per line: the name, a tab, then the keys. Leave
the keys empty to turn a shortcut off:

```
Open Browser	SUPER + O
Dashboard	
```

### In Lua

Add your own to `hypr/scripts/binds.lua` with the `bind` helper, and they show up in Settings too:

```lua
local bind = require("scripts.keys").bind

bind("SUPER + B", hl.dsp.exec_cmd("firefox"), "Open Firefox")
bind("SUPER + SHIFT + B", hl.dsp.exec_cmd("firefox --private-window"), "Private Firefox")
```

Hyprland reloads the file when you save it. `hyprctl configerrors` shows your mistakes.

You can put anything the shell does on a key with IPC, for example
`bind("SUPER + N", hl.dsp.exec_cmd("qs -c YukiShell ipc call notifications open"), "Notifications")`. See [[Commands and IPC]].
