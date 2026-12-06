Most things are set in [[System Settings|Settings Reference]]. This page covers what lives in files.

## Where your settings are

Everything is in one folder, `~/.config/hypr-yukishell/` (*Settings → About → Shell settings* opens it). Older versions kept
these folders straight in `~/.config/`: the shell moves them in by itself and leaves a link at the old place.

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
| `~/.local/share/icons` | cursor themes added in *Settings → Cursor* |
| `~/.local/state/hypr-yukishell/YukiShell.log` | the shell's log |
| `~/.cache/yukishell` | thumbnails, weather, compiled shaders and other caches (safe to delete while the shell is stopped) |

The JSON files are written by the shell. After editing one, run `yuki-restart` right away: the shell rewrites the file whenever
you change a setting, which would undo your edit. To start over, move a file away (`mv ~/.config/hypr-yukishell/yukibar/settings.json{,.old}`)
and restart; the shell comes back with its defaults.

### Keys you might want

`~/.config/hypr-yukishell/yukibar/settings.json` (leave out what you don't change):

```json
{
  "accent": "#eeacbe",
  "wsNumerals": "han",
  "language": "auto",
  "use24h": true,
  "showSeconds": true,
  "weekStartsMonday": true,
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

`hideMode` is `smart`, `windows`, `always` or `never`; `dockStyle` is `liquid` or `blur`.

## The repo's config files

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

Hyprland reloads the Lua files when you save them. `hyprctl configerrors` shows mistakes.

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

Copy `shell/env.example` to `~/.config/hypr-yukishell/env` and uncomment what you need. `yuki-start` reads it before starting the shell;
run `yuki-restart` afterwards.

```sh
# icons for the Dock and Spotlight (empty: your GTK icon theme, else Papirus, WhiteSur, Tela, Adwaita or breeze)
export QS_ICON_THEME=Papirus-Dark

# older graphics: try these one at a time
#export QSG_RHI_BACKEND=opengl        # OpenGL instead of Vulkan
#export QSG_RENDER_LOOP=basic         # simpler render loop
#export QT_QUICK_BACKEND=software     # last resort, turns off Liquid Glass
```

## Terminal, launcher and file manager the shell uses

`~/.config/hypr-yukishell/yukibar/settings.json`:

```json
{
  "terminal": "kitty",
  "launcher": "",
  "filesCmd": "xdg-open \"$HOME\"",
  "reduceMotion": false
}
```

- `launcher` empty means Spotlight; or put in `fuzzel`, `rofi -show drun` and so on.
- `reduceMotion: true` turns off Spotlight's pop and slide animations.

Terminals opened from the shell use your login shell (`chsh -s /usr/bin/fish` to change it, then restart the shell).

## Terminal transparency

`kitty/kitty.conf`:

```
background_opacity 0.55
dynamic_background_opacity yes
```

`Super+Shift+Tab` cycles a terminal between solid, this glass value, and clear.

## Qt and KDE apps

Without KDE Plasma, Qt apps such as Dolphin are themed through **qt6ct** (`QT_QPA_PLATFORMTHEME=qt6ct`, set in `look.lua`):

- `qt/qt6ct/YukiShell.conf`: the Catppuccin colours, linked to `~/.config/qt6ct/colors/`
- `~/.config/qt6ct/qt6ct.conf`: written by `install.sh` (Breeze style, Papirus-Dark icons, Noto Sans / JetBrainsMono Nerd Font)
- `kdeglobals`: the *CatppuccinMauve* scheme for KDE apps, and kitty as their terminal

Needs `qt6ct` and `breeze`.

## Colours

The whole palette is in `hypr/scripts/theme.lua`. The shell's accent colour is in *Settings → Appearance*.

See also: [[Commands and IPC]] · [[Keybindings]]
