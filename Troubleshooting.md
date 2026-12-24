Start with these two; they answer most problems:

```sh
cd ~/hypr-yukishell && tools/doctor                     # what's missing on this machine
tail -n 50 ~/.local/state/hypr-yukishell/YukiShell.log  # what the shell complained about
```

## The shell

**The bar and Dock didn't show up after logging in.**
Run `yuki-start` in a terminal and read the log. Usually `quickshell` is missing, or Hyprland isn't using the Lua config
(`~/.config/hypr/hyprland.lua`). `tools/doctor` checks both.

**I got a "keeps crashing" notification.**
`yuki-start` gives up after a few crashes in a row so it doesn't loop forever. Check the log, fix what it complains about, then run
`yuki-restart`.

**How do I restart the shell?**
`Super+Shift+R`, or `yuki-restart`. Please don't use `qs kill`: Quickshell can crash on the way out, and then you end up with two shells.

**I edited a QML file and nothing changed.**
QML reloads by itself a few seconds after you save, but only if the file is valid. A syntax error keeps the old version running;
the log says why. Language files are cached: restart the shell after editing them.

**Liquid Glass is missing; Settings says "Liquid Glass couldn't start".**
The shader couldn't run on your GPU, or the ready-built `liquidglass.frag.qsb` is missing from `shell/YukiShell` (`git status` / `git pull`).
If you set `QT_QUICK_BACKEND=software` in your env file, that turns it off too.

## Performance

**It's using a lot of CPU / it's slow on my GPU.**
See [[Game Mode and Performance]]: try `Super+G` first to see whether the effects are the cause, then work down the list there.
`yukishell stats` shows where the time goes.

**The wallpaper inside the glass is a little behind the desktop.**
It catches up within a couple of seconds after it starts, because it syncs to the desktop player's clock. If it stays behind, `yuki-restart`.

## Apps and windows

**Every new window opens floating.**
That's the default since v1.5. Turn it off in *Settings → Desktop & Dock → Windows → Open windows floating*, or tile a single window
with `Super+Alt+Space`.

**My phone doesn't show in the menu bar.**
Unlock it and pick *File transfer* when it asks what the USB connection is for. If Dolphin also says the phone "does not
exist", unplug it and plug it in again.

**My notifications from mako / dunst stopped working.**
On purpose: YukiShell is the notification server now. See [[Compatibility]].

**Terminals opened from the shell use the wrong shell.**
They use your login shell. `chsh -s /usr/bin/fish` to change it, then restart the shell.

**Dolphin's terminal.**
*Open Terminal* (`Shift+F4`, or right-click a folder) opens kitty in that folder. The terminal **panel** inside Dolphin (`F4`) can only be
Konsole: Dolphin embeds Konsole's terminal component, and no other terminal can be embedded. Install `konsole` if you want that panel.

**Pictures open in a browser or an image editor.**
Install `swayimg` and run `./install.sh` again: pictures then open in swayimg, floating and centred, with nothing but the picture.
`←` / `→` go through the pictures in the folder (videos and other files are skipped), scroll zooms, `Enter` shows thumbnails, `F` is full screen, `T` shows file info, `Esc` closes.
Its settings are in `swayimg/init.lua` in the repo (linked to `~/.config/swayimg/init.lua`).

**Dolphin's *Open With* has no apps to choose from** (only a name box, and typing a name says it isn't found).
KDE apps get their list of installed apps from an app menu file that Plasma ships and Hyprland doesn't. `./install.sh` links one to
`~/.config/menus/applications.menu`; run it once more if you installed before this fix. If an app you just installed is missing,
run `kbuildsycoca6 --noincremental`.

**Dolphin / Qt apps are light or use the wrong font.**
Install `qt6ct` and `breeze`, run `./install.sh` again, and log out and back in (the `QT_QPA_PLATFORMTHEME` variable is set at login).

**Apps that need a password (GParted, installers) do nothing.**
A polkit agent must be running. The rice starts `polkit-kde-authentication-agent-1` with Hyprland; install `polkit-kde-agent`.

**mpv doesn't show up in the Now Playing widget.**
Install `mpv-mpris`. mpv has no MPRIS support of its own.

## Lock screen

**`Super+L` does nothing.**
Check that `/etc/pam.d/hyprlock` exists (it comes with the `hyprlock` package, which must stay installed), then run
`sh ~/.config/quickshell/YukiLock/lock-via-ipc.sh` in a terminal to see its error.

**The PC doesn't lock before sleep.**
hypridle must be running; YukiShell adds the lock to its `before_sleep_cmd` when Hyprland starts. If closing the lid does nothing, that's
your system's logind lid policy, not YukiLock.

## Hyprland

**A shortcut stopped working after I edited a Lua file.**
Run `hyprctl configerrors`. A mistake in one file shows a notification naming the file (`scripts.<name> failed: …`).

**The screen went black after picking a resolution.**
Wait 15 seconds: the old mode comes back unless you pressed *Keep*.

## Still stuck?

[Open an issue](https://github.com/xuefeng1331/YukiShell/issues) with:

- the output of `tools/doctor`,
- the last lines of `~/.local/state/hypr-yukishell/YukiShell.log`,
- your distro, GPU, and `hyprctl version` / `qs --version`.
