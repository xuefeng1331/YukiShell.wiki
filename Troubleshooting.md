Try these two first. Most of the time the answer is in there:

```sh
cd ~/hypr-yukishell && tools/doctor                     # what's missing on this machine
tail -n 50 ~/.local/state/hypr-yukishell/YukiShell.log  # what the shell complained about
```

## The shell

**The bar and Dock didn't show up after I logged in.**
Run `yuki-start` in a terminal and read the log. Most of the time `quickshell` is missing, or Hyprland isn't using the Lua config
(`~/.config/hypr/hyprland.lua`). `tools/doctor` checks both.

**I got a "keeps crashing" notification.**
After a few crashes in a row, `yuki-start` gives up so it doesn't try forever. Read the log, fix what it says, then run `yuki-restart`.

**How do I restart the shell?**
`Super+Shift+R`, or `yuki-restart`. Please don't use `qs kill`. Quickshell can crash while closing, and then you have two shells.

**I edited a QML file and nothing happened.**
QML reloads a few seconds after you save, but only if the file has no mistakes. If it does, the old version keeps running and the log
tells you why. Language files are cached, so restart the shell after you edit those.

**The glass is gone and Settings says "Liquid Glass couldn't start".**
Your GPU couldn't run the shader, or `liquidglass.frag.qsb` is missing from `shell/YukiShell` (try `git status` / `git pull`). If you
have `QT_QUICK_BACKEND=software` in your env file, that turns it off too.

## Speed

**It's slow, or it uses a lot of CPU.**
Press `Super+G` first. If it's fast now, the effects are the problem, and [[Game Mode and Performance]] has a list of things to turn off.
`yukishell stats` shows what uses what.

**The wallpaper inside the glass is a bit behind the desktop.**
Give it a few seconds after it starts, it has to catch up. If it stays behind, run `yuki-restart`.

## Apps and windows

**Every new window is floating.**
That's normal since v1.5. Turn it off in *Settings → Desktop & Dock → Windows → Open windows floating*, or press `Super+Alt+Space` to
tile one window.

**My phone doesn't show up in the menu bar.**
Unlock it, and pick *File transfer* when it asks about the USB connection. If Dolphin also says the phone "does not exist", unplug it and
plug it in again. Yes, "did you try turning it off and on" is real advice.

**My notifications from mako / dunst stopped working.**
That's on purpose. YukiShell shows the notifications now. See [[Compatibility]].

**Terminals I open from the shell use the wrong shell.**
They use your login shell. Change it with `chsh -s /usr/bin/fish`, then restart YukiShell.

**How do I open a terminal from Dolphin?**
*Open Terminal* (`Shift+F4`, or right-click a folder) opens kitty in that folder. The terminal **panel** inside Dolphin (`F4`) only works
with Konsole, that's how Dolphin is made. If you want that panel, install `konsole`.

**My pictures open in a browser or an image editor.**
Install `swayimg` and run `./install.sh` again. Then pictures open in swayimg, floating in the middle, with only the picture. `←` / `→` go
to the next picture in the folder (it skips videos and other files), scroll zooms, `Enter` shows thumbnails, `F` is full screen, `T` shows
file info and `Esc` closes it. Its settings are in `swayimg/init.lua` in the repo (linked to `~/.config/swayimg/init.lua`).

**Dolphin's *Open With* is empty** (only a name box, and it says it can't find the name you type).
KDE apps read the list of apps from a menu file. Plasma has that file, Hyprland doesn't. `./install.sh` links one to
`~/.config/menus/applications.menu`, so if you installed before this fix, run it once more. If only a new app is missing, run
`kbuildsycoca6 --noincremental`.

**Dolphin / Qt apps are light, or the font is wrong.**
Install `qt6ct` and `breeze`, run `./install.sh` again, then log out and back in (`QT_QPA_PLATFORMTHEME` is only set when you log in).

**Apps that need a password (GParted, installers) do nothing.**
You need a polkit agent. Install `polkit-kde-agent`. It starts together with Hyprland (`polkit-kde-authentication-agent-1`).

**mpv isn't in the Now Playing widget.**
Install `mpv-mpris`. mpv can't do this alone.

**My volume is 40% after every restart.**
That was the login screen, and v2.9 fixes it. Run `yukishell update`, then *Settings → Lock Screen → Login screen → Update*, and restart.

## Lock screen

**`Super+L` does nothing.**
Run `sh ~/.config/quickshell/YukiLock/lock-via-ipc.sh` in a terminal and read the error.

**The PC doesn't lock before it sleeps.**
hypridle has to be running. YukiShell adds the lock to its `before_sleep_cmd` when Hyprland starts. If closing the lid does nothing,
that's your system's logind setting, not YukiLock.

## Hyprland

**A shortcut stopped working after I edited a Lua file.**
Run `hyprctl configerrors`. If a file has a mistake, you also get a notification with its name (`scripts.<name> failed: …`).

**The screen went black after I changed the resolution.**
Don't panic, wait 15 seconds. The old one comes back if you don't press *Keep*.

## Still broken?

[Open an issue](https://github.com/xuefeng1331/YukiShell/issues) and add:

- what `tools/doctor` says,
- the last lines of `~/.local/state/hypr-yukishell/YukiShell.log`,
- your distro, your GPU, and `hyprctl version` / `qs --version`.

"It doesn't work" with nothing else is hard to fix. I'm good, but not that good.
