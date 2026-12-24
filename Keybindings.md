`Super` is the main key. Every shortcut below can be changed in **System Settings → Keyboard → Keyboard Shortcuts**, and the menus
in the menu bar show each item's shortcut next to it.

## Apps and windows

| Keys | What it does |
| --- | --- |
| `Super+Enter` | terminal |
| `Super+Shift+Enter` | floating terminal |
| `Super+W` / `Super+E` | Chromium / Dolphin (Dolphin opens tiled: full screen on an empty workspace, beside your other windows otherwise) |
| `Super+Shift+W` / `Super+Shift+E` | floating Chromium / Dolphin, centred |
| `Super+Q` | close window |
| `Super+Shift+Q` | force quit: kills an app that stopped responding (also *Force Quit* in the app menu) |
| `Super+F` | fullscreen (press again to go back) |
| `Super+Shift+F` | maximize, keeping the bar and gaps |
| `Super+Alt+Space` | toggle floating / tiled |
| `Super+C` | centre a floating window |
| `Super+Shift+P` | pin a floating window to every workspace |
| `Super+M` / `Super+Shift+M` | minimize / bring minimized windows back |
| `Super+Alt+S` | hide the focused window (again: the next one); with nothing focused, bring them all back |
| `Super+Shift+Tab` | terminal see-through: solid → glass → clear (terminals only) |
| `Super+Alt+D` | dashboard (fastfetch, clock, cava) |

New windows open **floating and centred**, at 900 × 560; dialogs keep their own size. Turn that off in *Settings → Desktop & Dock → Windows → Open windows floating*;
`Super+Alt+Space` still switches a single window either way.

`Super+Alt+S` puts hidden windows back exactly how they were: their workspace, floating or tiled, size, position and full screen.
"Nothing focused" means everything is hidden, the workspace is empty, or the pointer rests on the empty desktop.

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

There's no shortcut to quit Hyprland, reboot or shut down. Those are easy to hit by accident. They're in the
menus (the logo menu, *Settings → Power*) and need a second click.

## Changing shortcuts

### In Settings

*System Settings → Keyboard → Keyboard Shortcuts*: click a shortcut, press the new keys. *Reset* puts one back; *Reset All Shortcuts*
returns to the rice's defaults.

Changes are saved in `~/.config/hypr-yukishell/yukishell/keybinds.tsv`, one line per shortcut, with the name and the keys separated by a tab.
Leave the keys empty to turn a shortcut off:

```
Open Browser	SUPER + O
Dashboard	
```

### In Lua

Add your own to `hypr/scripts/binds.lua` with the `bind` helper, so they show up in Settings too:

```lua
local bind = require("scripts.keys").bind

bind("SUPER + B", hl.dsp.exec_cmd("firefox"), "Open Firefox")
bind("SUPER + SHIFT + B", hl.dsp.exec_cmd("firefox --private-window"), "Private Firefox")
```

Hyprland reloads the file when you save it. Check for mistakes with `hyprctl configerrors`.

Anything the shell can do can also be bound through IPC, for example
`bind("SUPER + N", hl.dsp.exec_cmd("qs -c YukiShell ipc call notifications open"), "Notifications")`. See [[Commands and IPC]].
