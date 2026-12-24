## Don't run these alongside it

YukiShell does the jobs a lot of separate tools usually do. Running both makes them fight:

| Don't run | Why |
| --- | --- |
| **waybar**, eww, ags, another Quickshell config | YukiShell is already the bar; two of them fight over the space and the tray |
| **mako**, dunst, swaync, fnott | YukiShell is the notification server. Only one program can be, so whichever starts first wins. |
| **MacShell** | same idea as YukiShell with its own bar, Dock and notifications. Pick one. |
| hyprpaper, swww | wallpapers go through `awww` and `mpvpaper` |
| hyprlock (as a locker) | use YukiLock (`Super+L`). Keep the **package**: YukiLock uses its PAM file. hypridle can stay. |
| an old `hyprland.conf` | the rice is written for the Lua config only |

If something autostarts one of these (an old `exec-once`, a systemd user service), turn it off. You also don't need KDE Plasma:
Qt apps are themed through qt6ct.

## Distros

Built and tested on **CachyOS**. Other Arch-based distros should be fine. On other distros you'll need Hyprland 0.57+ with Lua config
support and Quickshell 0.3+, and the package names will differ.

## Versions

| | Tested |
| --- | --- |
| Hyprland | 0.57 (0.56.2 up to v1.5) |
| Quickshell | 0.3.2 |
| Qt | 6.x (rebuild the YukiVideo plugin after a Qt update: `tools/build-plugins`) |

## Graphics cards

Nothing depends on NVIDIA. AMD and Intel work too. For older or weaker GPUs, see the environment variables in
[[Game Mode and Performance]].

## Multiple monitors

The bar, Dock and wallpaper run per monitor, and *Settings → Displays → Main display* chooses where the Dock, the lock screen controls,
the widgets and the desktop icons go. It's developed on a single screen, so please [open an issue](https://github.com/xuefeng1331/YukiShell/issues) if
something looks off on yours.

## MacShell

YukiShell started as a fork of MacShell but no longer reads MacShell's folders, never runs its installer or updater, and uses
different config names (`YukiShell`, `yukibar`, `yukidock`, …). Updating one can't break the other, but don't run both at once.
