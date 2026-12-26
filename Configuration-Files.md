Most things are in [[System Settings|Settings Reference]]. This page is for the people who like files.

## Where your settings are

They're all in one folder, `~/.config/hypr-yukishell/` (*Settings → About → Shell settings* opens it). Older versions put these folders
straight in `~/.config/`. The shell moves them for you and leaves a link in the old place.

| Path | What |
| --- | --- |
| `~/.config/hypr-yukishell/yukibar/settings.json` | most settings: menu bar, Spotlight, Control Center, notifications, Focus, sound, input, cursor, lock screen look, glass, language |
| `~/.config/hypr-yukishell/yukidock/settings.json` | the Dock, its glass, and the wallpaper path |
| `~/.config/hypr-yukishell/yukidock/pinned.json` | apps kept in the Dock |
| `~/.config/hypr-yukishell/yukiwidgets/settings.json` | desktop widgets, their layout, weather location and unit |
| `~/.config/hypr-yukishell/yukilock/settings.json` | where Now Playing sits on the lock screen |
| `~/.config/hypr-yukishell/yukishell/keybinds.tsv` | your shortcut changes |
| `~/.config/hypr-yukishell/yukishell/monitor-modes.tsv` | display modes you kept in *Settings → Displays* |
| `~/.config/hypr-yukishell/yukishell/cursor` | cursor theme and size, read by `hypr/scripts/look.lua` at login |
| `~/.config/hypr-yukishell/env` | your environment variables |
| `~/.config/autostart` | the apps in *Settings → Applications → Open at Login* |
| `~/.local/share/icons` | cursor themes added in *Settings → Cursor* |
| `~/.local/state/hypr-yukishell/YukiShell.log` | the shell's log |
| `~/.cache/yukishell` | thumbnails, weather, compiled shaders and other caches (safe to delete while the shell is stopped) |

The shell writes the JSON files. If you edit one, run `yuki-restart` right after. The shell writes the file again every time you change a
setting, so your edit would be lost.

**Moving to another PC?** *Settings → General → Export…* puts your settings in one file, and *Import…* reads it on the other side. *Undo
Import* brings back what you had before. The settings that run a command (your terminal, launcher, file manager and so on), the `env` file
and your display modes are not taken from the file. The first two could run something you didn't ask for, and the last one belongs to your
monitor.

Want to start over? Move the file away (`mv ~/.config/hypr-yukishell/yukibar/settings.json{,.old}`) and restart. The shell comes back with
its defaults.

### Keys you may want

`~/.config/hypr-yukishell/yukibar/settings.json` (only add the ones you want to change):

```json
{
  "accent": "#eeacbe",
  "wsNumerals": "han",
  "language": "auto",
  "use24h": true,
  "showSeconds": true,
  "weekStart": 1,
  "floatNewWindows": true,
  "windowBorder": 1,
  "visColor": "white",
  "screenshotDir": "/home/you/Screenshots",
  "ccControls": ["nowplaying", "focus", "record", "keepawake", "nightshift", "display", "sound", "micmute", "settings", "wallpapers", "lock", "screenshot"]
}
```

| Key | Values |
| --- | --- |
| `wsNumerals` | `han`, `katakana`, `hangul`, `roman`, `numbers`, `auto` (follow the language) |
| `language` | `auto`, `en`, `zh_CN`, `zh_TW`, `ja`, `ko`, `vi`, `ru` |
| `visColor` | `white`, `art` (the album cover's colour), `accent` |
| `ccControls` | the Control Center's controls in order: `wifi`, `bluetooth`, `airplane`, `focus`, `nightshift`, `keepawake`, `gaming`, `record`, `nowplaying`, `display`, `sound`, `micmute`, `lock`, `screenshot`, `colorpicker`, `wallpapers`, `settings`, `powermode` |

`~/.config/hypr-yukishell/yukidock/settings.json`:

```json
{
  "iconSize": 48,
  "magnification": 1.5,
  "hideMode": "windows",
  "dockStyle": "liquid"
}
```

`hideMode` can be `smart`, `windows`, `always` or `never`. `dockStyle` can be `liquid` or `blur`.

## Config files in the repo

| File | What |
| --- | --- |
| `hypr/scripts/monitor.lua` | your monitor (change this before your first login) |
| `hypr/scripts/theme.lua` | the Catppuccin Mocha palette |
| `hypr/scripts/look.lua` | gaps, borders, blur, animations, the cursor, Qt / GTK environment |
| `hypr/scripts/input.lua` | keyboard, mouse, touchpad |
| `hypr/scripts/ime.lua` | fcitx5 |
| `hypr/scripts/keys.lua` | the `bind()` helper behind *Keyboard Shortcuts* |
| `hypr/scripts/binds.lua` | window and workspace keys |
| `hypr/scripts/rules.lua` | window rules (including "open new windows floating") |
| `hypr/scripts/shell.lua` | starts YukiShell, its keys, the lock key, the polkit agent |
| `kitty/kitty.conf`, `fish/`, `fastfetch/`, `btop/`, `cava/` | the apps' configs |
| `gtk-3.0/`, `gtk-4.0/`, `qt/` | GTK and Qt themes |

Hyprland reloads the Lua files when you save them. `hyprctl configerrors` shows your mistakes.

## Your monitor

`hypr/scripts/monitor.lua`:

```lua
hl.monitor({
    output   = "DP-1",            -- from `hyprctl monitors`
    mode     = "2560x1440@144",
    position = "0x0",
    scale    = 1,
})
```

## Environment variables

Copy `shell/env.example` to `~/.config/hypr-yukishell/env` and uncomment what you need. `yuki-start` reads it before it starts the shell, so
run `yuki-restart` after you change it.

```sh
# icons for the Dock and Spotlight (empty: your GTK icon theme, else Papirus, WhiteSur, Tela, Adwaita or breeze)
export QS_ICON_THEME=Papirus-Dark

# older graphics: try these one at a time
#export QSG_RHI_BACKEND=opengl        # OpenGL instead of Vulkan
#export QSG_RENDER_LOOP=basic         # simpler render loop
#export QT_QUICK_BACKEND=software     # last resort, turns off Liquid Glass
```

## Which terminal, launcher and file manager the shell uses

`~/.config/hypr-yukishell/yukibar/settings.json`:

```json
{
  "terminal": "kitty",
  "launcher": "",
  "filesCmd": "xdg-open \"$HOME\"",
  "reduceMotion": false
}
```

- `launcher`: empty means Spotlight. You can put `fuzzel`, `rofi -show drun` and so on.
- `reduceMotion`: `true` turns off Spotlight's pop and slide animations.

Terminals you open from the shell use your login shell. Change it with `chsh -s /usr/bin/fish`, then restart YukiShell.

## How see-through the terminal is

`kitty/kitty.conf`:

```
background_opacity 0.55
dynamic_background_opacity yes
```

`Super+Shift+Tab` goes from solid to this number to fully clear, then back to solid.

## Qt and KDE apps

You don't need KDE Plasma. Qt apps like Dolphin get their theme from **qt6ct** (`QT_QPA_PLATFORMTHEME=qt6ct`, set in `look.lua`):

- `qt/qt6ct/YukiShell.conf`: the Catppuccin colours, linked to `~/.config/qt6ct/colors/`
- `~/.config/qt6ct/qt6ct.conf`: made by `install.sh` (Breeze style, Papirus-Dark icons, Noto Sans / JetBrainsMono Nerd Font)
- `kdeglobals`: the *CatppuccinMauve* colours for KDE apps, with kitty as their terminal

You need `qt6ct` and `breeze` for this.

## Colours

All the colours are in `hypr/scripts/theme.lua`. The shell's accent colour is in *Settings → Appearance*.

See also: [[Commands and IPC]] · [[Keybindings]]
