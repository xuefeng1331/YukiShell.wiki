I build and test YukiShell on **CachyOS** with **Hyprland 0.57** (Lua config), **Quickshell 0.3.2** (Qt 6) and an **NVIDIA** card. Other
distros based on Arch should work. The package names here are the Arch ones. **The installer gets them all for you**, the lists are only
here so you know what each one does.

## What you need

### Must have

Nothing works without these.

| Package | Why |
| --- | --- |
| `hyprland` | 0.56 or newer, using the **Lua config** (`~/.config/hypr/hyprland.lua`). The old `hyprland.conf` format is not supported. |
| `quickshell` | runs YukiShell and YukiLock |
| `kitty`, `fish` | the terminal and the shell the configs are written for |

### You really want these

It works without them, but it looks wrong:

```sh
sudo pacman -S adw-gtk-theme papirus-icon-theme qt6ct breeze ttf-jetbrains-mono-nerd
```

Also get the **Bibata-Modern-Classic** cursor, or pick another one later in *Settings → Cursor*.

### Optional

Each one turns on a feature. If you don't have it, that feature stays off and the rest still works.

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
| `pacman-contrib` | clearing old package versions in *Settings → Storage* |
| `python-gobject` | apps that open at login, and the input method icon on the menu bar follows `Ctrl+Space` right away |
| `dolphin`, `chromium` | the default file manager and browser (`Super+E`, `Super+W`) |
| `swayimg` | the image viewer: pictures open with just the picture, floating and centred |
| `python-numpy` | used once, to generate the UI sound effects |
| `cmake` + Qt 6 development files | building the YukiVideo plugin (one video decoder for all the glass) |

> **Tip:** nobody reads tables this long. Run `tools/doctor`, it tells you what's missing on your PC and what won't work without it. It
> doesn't change anything.

## Installing

Two lines:

```sh
curl -LO https://github.com/xuefeng1331/YukiShell/raw/main/install.sh
bash install.sh
```

Say yes, choose how you want to log in, type your password once and wait a few minutes. At the end it asks to restart.

The installer puts YukiShell in `~/hypr-yukishell`, updates your system, installs every package on this page, links the configs and makes
`~/.config/hypr/hyprland.lua`. AUR packages go through `paru` or `yay`, and if you have neither, it builds `yay`. If a package can't be
installed, it skips it and tells you at the end.

Want to clone it yourself? `git clone https://github.com/xuefeng1331/YukiShell.git ~/hypr-yukishell`, then run `./install.sh` in that
folder.

What `install.sh` changes on your PC:

1. It **links** the configs into `~/.config`, and the `yuki-*` / `yukishell` commands into `~/.local/bin`. If you already have a real file
   there, it's renamed to `<name>.pre-rice` once. Your files are not deleted.
2. It adds **one `require` block** to the top of `~/.config/hypr/hyprland.lua` (backup: `hyprland.lua.pre-rice`). If there is an old
   MacShell block, it takes that out (backup: `hyprland.lua.pre-fork`).
3. It sets the **GTK**, **Qt** (qt6ct + kdeglobals) and **btop** themes, makes Dolphin's *Open Terminal* use kitty, and makes the UI
   sounds.
4. It builds the **YukiVideo** plugin (`tools/build-plugins`). The shell works without it, but then a moving wallpaper inside the glass
   costs more.
5. It reloads Hyprland and runs `tools/doctor`.

You can run it again any time. `./install.sh --doctor` only checks and changes nothing.

## After the restart

If you had no login screen, the installer asked you what you want. This is what you picked:

- **YukiShell's login screen**: it looks like the lock screen. If you have more than one account or desktop session, there are buttons for
  them at the bottom. Sleep, Restart and Shut Down are at the bottom right. It shows your nickname, and when you change your settings or
  picture, it changes too. When an update has a new login screen, YukiShell asks for your password once to install it. You can also do
  that yourself in *Settings → Lock Screen → Login screen → Update*. To remove it, run `./install.sh --remove-login-screen`.
- **SDDM**: the installer set it up. Log in there.
- **Text console**: log in on the first text console (tty1) and Hyprland starts by itself.
- **Neither**: log in and type `start-hyprland`. Old school. Respect.

If you already had a login screen, choose **Hyprland** in its session menu once. It remembers. The shell starts by itself, and
`yuki-start` starts it again if it crashes.

`./install.sh --yes` asks you nothing. It doesn't touch your login screen and doesn't restart.

## Updating

Run `yukishell update`, or press *Update* in *Settings → About*. It downloads the new version, installs what's new and restarts the
shell.

If you're on v1.9 or older, do it by hand once:

```sh
cd ~/hypr-yukishell && git pull && hyprctl reload && yuki-restart
```

After a Qt update, run `tools/build-plugins` again.

### From v1.5 or older to v1.6

Pull, then run `./install.sh` once. The Lua folder moved from `hypr/rice` to `hypr/scripts`. The installer changes the
`require("rice." …)` line in your `~/.config/hypr/hyprland.lua` to `scripts.` (backup: `hyprland.lua.pre-scripts`), links
`~/.config/hypr/scripts` and removes the old `~/.config/hypr/rice` link. If you had your own binds in the old folder, they moved too. Look
in `hypr/scripts/binds.lua`.

The Light / Dark / Auto choice is gone, YukiShell is only dark now. Your eyes will get used to it. All your other settings stay.

### From v1.6 to v1.7

Pull, then run `./install.sh` once. It links the new fish functions (the prompt, the `ll` colours, the aliases) and puts `fff` in
`~/.local/bin`. If Chromium opens your links, links from other apps now open in a small floating window. If you already had fish functions
with the same names, they're kept as `name.fish.pre-rice`.

## Uninstalling

Sad to see you go.

1. Run `~/hypr-yukishell/install.sh --uninstall`. It removes the links into the repo and the text console autostart, and puts your
   `*.pre-rice` files back. The packages stay.
2. Log out.
3. Your settings are still in `~/.config/hypr-yukishell/yukibar`, `yukidock`, `yukishell`, `yukilock` and `yukiwidgets`. Delete them if
   you don't want them.

See also: [[Configuration Files]] · [[Compatibility]] · [[Troubleshooting]]
