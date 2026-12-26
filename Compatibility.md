## Don't run these next to it

YukiShell already does the job of many small tools. If you run both, they fight:

| Don't run | Why |
| --- | --- |
| **waybar**, eww, ags, another Quickshell config | YukiShell is already the bar. Two bars fight over the space and the tray. |
| **mako**, dunst, swaync, fnott | YukiShell shows the notifications. Only one program can do that, so the first one to start wins. |
| **MacShell** | same idea, with its own bar, Dock and notifications. Pick one. |
| hyprpaper, swww | the wallpapers use `awww` and `mpvpaper` |
| hyprlock (as a locker) | use YukiLock (`Super+L`). Keep the **package** though, YukiLock uses its PAM file. hypridle can stay. |
| an old `hyprland.conf` | everything here is written for the Lua config |

If something starts one of these for you (an old `exec-once`, a systemd user service), turn it off. You don't need KDE Plasma either.
Qt apps get their theme from qt6ct.

## Distros

I build and test it on **CachyOS**. Other distros based on Arch should be fine. On anything else you need Hyprland 0.57+ with Lua config
support and Quickshell 0.3+, and the packages will have other names. If you get it running on something weird, tell me, I want to know.

## Versions

| | Tested |
| --- | --- |
| Hyprland | 0.57 (0.56.2 up to v1.5) |
| Quickshell | 0.3.2 |
| Qt | 6.x (rebuild the YukiVideo plugin after a Qt update: `tools/build-plugins`) |

## Graphics cards

Nothing here needs NVIDIA. AMD and Intel work too. If your GPU is old or weak, look at the environment variables in
[[Game Mode and Performance]].

## More than one monitor

The bar, Dock and wallpaper run on each monitor. *Settings → Displays → Main display* chooses which one gets the Dock, the widgets, the
desktop icons and the lock screen controls. I only have one screen to test on, so if something looks off on yours, please
[open an issue](https://github.com/xuefeng1331/YukiShell/issues).

## MacShell

YukiShell started as a fork of MacShell, but it doesn't read MacShell's folders and never runs its installer or updater. The config names
are different too (`YukiShell`, `yukibar`, `yukidock`, …). Updating one can't break the other. Just don't run both at the same time.
