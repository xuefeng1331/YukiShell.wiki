<p align="center"><img src="https://raw.githubusercontent.com/xuefeng1331/YukiShell/main/shell/YukiShell/assets/yukishell-logo.png" width="112" alt="YukiShell"></p>

<h1 align="center">YukiShell Wiki</h1>

<p align="center">
  A Catppuccin Mocha rice for Hyprland, with its own desktop shell built on Quickshell.<br>
  Made by <a href="https://github.com/xuefeng1331">雪風 (@xuefeng1331)</a>
</p>

---

<p align="center"><img src="https://raw.githubusercontent.com/xuefeng1331/YukiShell/main/docs/screenshots/dashboard.png" alt="The YukiShell dashboard"></p>

**YukiShell** is a complete Hyprland desktop: a menu bar, Dock, Spotlight, Control Center, desktop widgets, notifications and a
System Settings app, all drawn in *Liquid Glass*, plus **YukiLock**, its lock screen. It comes with matching Catppuccin Mocha configs
for Hyprland (Lua), kitty, fish, fastfetch, btop, cava, GTK 3/4 and Qt apps. Mauve and pink accents, a lot of glass, and an animated
wallpaper if you want one.

It started as a fork of [MacShell](https://github.com/0-ss/MacShell) and is now its own project, with its own config folders,
installer and Settings app. It never reads MacShell's files or runs its updater.

The current version is **v1.7bf**. See the [[Changelog]].

## Start here

| | |
| --- | --- |
| 🧰 **[[Installation]]** | requirements, installing, updating, uninstalling |
| ⌨️ **[[Keybindings]]** | every default shortcut, and how to change them |
| 🛠️ **[[Troubleshooting]]** | the shell didn't start, high CPU, notifications, and other common questions |

## The desktop

| Part | What it is |
| --- | --- |
| [[Menu Bar]] | the top bar: app menus, workspaces, status icons, clock and calendar |
| [[Dock]] | app launcher and running windows, with four auto-hide modes |
| [[Spotlight]] | search for apps, files and windows, plus a calculator, unit conversion, clipboard history and emoji |
| [[Control Center]] | quick toggles and sliders on a grid you can rearrange |
| [[Widgets]] | Weather, Calendar, Clock, Now Playing and pictures on the desktop, resizable from 1×1 to 4×4 |
| [[Notifications and Focus]] | banners, Notification Center, Do Not Disturb and Focus schedules |
| [[Wallpapers]] | still and animated wallpapers, the picker, light/dark pairs |
| [[Lock Screen]] | YukiLock: instant lock, Now Playing, notifications, its own wallpaper |
| [[Liquid Glass]] | how the glass works and how to tune it |
| [[Game Mode and Performance]] | Game Mode, `yukishell stats`, settings for weaker GPUs |

## Setting it up your way

- **[[Settings Reference]]**: every pane in System Settings (`Super+Z`) and what's in it
- **[[Configuration Files]]**: the files behind the settings, environment variables and your own keybinds
- **[[Commands and IPC]]**: the `yuki-*` and `yukishell` commands, and controlling the shell from scripts
- **[[Compatibility]]**: what not to run alongside it, distros, GPUs and multiple monitors
- **[[Languages]]**: the seven interface languages, typing Vietnamese and Chinese, adding a translation

## Working on it

- **[[Development]]**: repo layout, hot reload, `tools/check`, the commit style
- **[[Credits]]**: who made what, and the licence

---

<sub>Found something wrong or missing in the wiki? [Open an issue](https://github.com/xuefeng1331/YukiShell/issues).</sub>
