YukiShell is built and tested on **CachyOS** with **Hyprland 0.57** (Lua config), **Quickshell 0.3.2** (Qt 6) and an
**NVIDIA** card. Other Arch-based distros should work. Package names on this page are the Arch ones, and **the installer installs them all for you**; the lists are here so you know what each one is for.

## Requirements

### Required

Nothing works without these.

| Package | Why |
| --- | --- |
| `hyprland` | 0.56 or newer, using the **Lua config** (`~/.config/hypr/hyprland.lua`). The old `hyprland.conf` format is not supported. |
| `quickshell` | runs YukiShell and YukiLock |
| `kitty`, `fish` | the terminal and the shell the configs are written for |

### Strongly recommended

The rice looks wrong without these:

```sh
sudo pacman -S adw-gtk-theme papirus-icon-theme qt6ct breeze ttf-jetbrains-mono-nerd
```

and the **Bibata-Modern-Classic** cursor (or pick any cursor later in *Settings → Cursor*).

### Optional

Each package turns on a feature. If one is missing, that feature switches itself off and the rest keeps working.

| Package | What it's for |
| --- | --- |
| `grim`, `slurp` | screenshots |
| `imagemagick` | cropping your profile picture, a picture as the menu bar logo, light/dark wallpaper blends |
| `awww`, `mpvpaper`, `ffmpeg`, `jq` | still and animated wallpapers |
| `wl-clipboard`, `cliphist` | copying, clipboard history (`Super+V`) |
| `playerctl`, `cava` | Now Playing widget, media keys, the audio visualizer |
| `mpv-mpris` | mpv in the Now Playing widget and on the media keys (mpv has no MPRIS support of its own) |
| `networkmanager`, `bluez-utils` | Wi-Fi and Bluetooth menus |
| `wireplumber`, `pipewire` | volume, UI sounds |
| `brightnessctl`, `ddcutil` | brightness for laptops / for external monitors over DDC/CI |
| `hyprsunset` | Night Shift |
| `power-profiles-daemon` | power mode |
| `inotify-tools` | wallpaper folders refresh by themselves |
| `wtype` | typing emoji from Spotlight |
| `fcitx5`, `fcitx5-bamboo`, `fcitx5-chinese-addons` | Vietnamese and Chinese typing |
| `python-gobject` | the input method icon on the menu bar follows `Ctrl+Space` right away |
| `dolphin`, `chromium` | the default file manager and browser (`Super+E`, `Super+W`) |
| `swayimg` | the image viewer: pictures open with just the picture, floating and centred |
| `python-numpy` | used once, to generate the UI sound effects |
| `cmake` + Qt 6 development files | building the YukiVideo plugin (one video decoder for all the glass) |

> **Tip:** don't want to read the table? `tools/doctor` checks your machine and lists exactly what's missing and what each missing
> package turns off. It changes nothing.

## Installing

Two steps:

```sh
curl -LO https://github.com/xuefeng1331/YukiShell/raw/main/install.sh
bash install.sh
```

The installer downloads YukiShell to `~/hypr-yukishell`, updates the system, installs every package on this page (the AUR ones through
`paru` or `yay`, and it builds `yay` if you have neither), links the configs and creates `~/.config/hypr/hyprland.lua`. It asks for your
password once. A package that can't be installed is skipped and listed at the end.

If you'd rather clone it yourself, `git clone https://github.com/xuefeng1331/YukiShell.git ~/hypr-yukishell`, then run `./install.sh` in that folder.

What `install.sh` does:

1. **Symlinks** the configs into `~/.config`, and the `yuki-*` / `yukishell` commands into `~/.local/bin`. If a real file is already there,
   it's moved to `<name>.pre-rice` once, so nothing of yours is deleted.
2. Adds **one `require` block** to the top of `~/.config/hypr/hyprland.lua` (backup: `hyprland.lua.pre-rice`). If an old MacShell block is
   there, it's removed (backup: `hyprland.lua.pre-fork`).
3. Sets the **GTK**, **Qt** (qt6ct + kdeglobals) and **btop** themes, makes Dolphin's *Open Terminal* use kitty, and generates the UI sounds.
4. Builds the **YukiVideo** plugin (`tools/build-plugins`). Without it the shell still works; the animated wallpaper inside the glass
   just uses more decoders.
5. Reloads Hyprland and runs `tools/doctor`.

It's safe to run again any time. To only check what's missing: `./install.sh --doctor`.

## Before you log in

Two files are personal to the maintainer's machine:

- **`hypr/scripts/monitor.lua`**: pinned to `HDMI-A-1` at 1920×1080@100. Put your own output in; `hyprctl monitors` lists the names.

  ```lua
  hl.monitor({
      output   = "DP-1",
      mode     = "2560x1440@144",
      position = "0x0",
      scale    = 1,
  })
  ```

- **`fastfetch/config.jsonc`**: `logo.source` points at a picture that isn't in the repo. Change it or delete the line.

Then log out and back into Hyprland. The shell starts by itself: `yuki-start` keeps it running and restarts it if it crashes.

## Updating

```sh
cd ~/hypr-yukishell && git pull && hyprctl reload && yuki-restart
```

- `hyprctl reload` picks up new shortcuts and the cursor settings; `yuki-restart` restarts the shell.
- If the release notes say new files were added, run `./install.sh` again.
- After a Qt update, run `tools/build-plugins` again.

### From v1.5 or older to v1.6

Run `./install.sh` once after pulling. The Lua folder moved from `hypr/rice` to `hypr/scripts`; the installer changes the
`require("rice." …)` line in your `~/.config/hypr/hyprland.lua` to `scripts.` (backup: `hyprland.lua.pre-scripts`), links
`~/.config/hypr/scripts` and removes the old `~/.config/hypr/rice` link. If you added your own binds to the old folder, they moved
with it: they're in `hypr/scripts/binds.lua` now.

Your Light / Dark / Auto choice is gone (YukiShell is dark only now); everything else in your settings carries over.

### From v1.6 to v1.7

Run `./install.sh` once after pulling. It links the new fish functions (the prompt, the `ll` colours, the aliases) and `fff` into
`~/.local/bin`, and, if Chromium opens your links, makes links from other apps open in a small
floating window. Fish functions you already had under the same names are kept as `name.fish.pre-rice`.

## Uninstalling

1. Delete the symlinks `install.sh` created (they all point into `~/hypr-yukishell`):

   ```sh
   find ~/.config ~/.local/bin ~/.local/share/color-schemes -maxdepth 3 -lname "$HOME/hypr-yukishell/*" -print
   ```

   Check the list, then remove those links.
2. Rename the `*.pre-rice` files back to their original names (and `hyprland.lua.pre-rice` back to `hyprland.lua`).
3. Your YukiShell settings live in `~/.config/yukibar`, `yukidock`, `yukishell`, `yukilock` and `yukiwidgets`. Delete them if you
   don't want to keep them.

See also: [[Configuration Files]] · [[Compatibility]] · [[Troubleshooting]]
