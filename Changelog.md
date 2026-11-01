The highlights of each release. The full notes are on the [Releases page](https://github.com/xuefeng1331/YukiShell/releases).

To update: `cd ~/hypr-yukishell && git pull && hyprctl reload && yuki-restart`.

## Unreleased

- ll / la / cll: folders in blue, executables in pink, other files in a blue-to-pink gradient (yuki-ls). ff and fff show the info box in the same horizontal gradient. All fish aliases (cl, ff, sysup, clock, cmatrix, pipes, cbonsai...) and fff are now in the repo; install.sh links every fish function.
- fish: new two-line prompt with Nerd Font icons: folder, git branch (dirty state in yellow), how long a slow command took, the exit code of a failed one, and the time on the right. Syntax highlighting uses Catppuccin Mocha with the pink accent. No longer needs the fish-pure-prompt package.
- Floating windows are now 1280x800, centred: new windows with "Open windows floating" on, and windows switched to floating with Super+Alt+Space. YukiShell Settings keeps its own size, and apps with their own rule (mpv, VLC, swayimg) keep theirs.
- Chromium windows now always tile, even with "Open windows floating" on: Super+W, new windows, and tabs dragged out of the tab bar. Links from other apps and Super+Shift+W still open floating.
- Links opened from other apps (terminal, Discord, Dolphin...) now open in a small floating Chromium window, like Super+Shift+W. Super+W still opens a normal one. install.sh only sets this when Chromium is your link handler.
- Settings: the Wallpapers heading no longer runs into its filter bar. In a narrow window the bar moves to its own line and spans the page; otherwise it sits flush right beside the heading.
- Settings → Wallpaper: "Pause behind windows" and "Animated wallpaper in glass" are always shown, but can only be switched while a live or animated wallpaper is set; with a picture they are dimmed and say why (no more switch vanishing when turned off).
- Settings: the sidebar now grows and shrinks with the window. It never gets so narrow that a pane name wraps.
- Settings, menu-bar panels and the Clock app: switches now use your accent colour instead of green.
- Settings → Network: removed the Download/Upload graphs (and the once-a-second traffic polling behind them).
- Code: removed explanatory comments across the project; notes, how-to-change guidance, credits and licence lines stay.
- **Weather icons for every condition**: cloudy, rain, fog, snow and storm hours had no icon (only sun and moon were drawn); the clouds lost their holes and notch, and the Light widget style gets darker clouds that stay visible.
- **Settings has one type scale**: headings, row titles, text, descriptions and captions each have one size and weight on every page, and the Reset buttons are reset icons like the sliders'.
- **Fixed `Super+Alt+D`**: the dashboard's three windows tile again instead of piling up floating in the middle ("Open windows floating" caught them).
- **The Dock's right-click menu** uses the same Liquid Glass as the menu bar's menus (it had an older frosted bubble).
- **swayimg as the image viewer**: just the picture, Catppuccin colours, floating and centred, the default for pictures if a browser had them.
- **Dolphin's *Open With* lists your apps again**: install.sh adds the app menu file KDE apps need outside Plasma.
- **`Super+Shift+Q` force quits** the focused window (kills an app that stopped responding).
- **`yukishell sc`**: clean up snapper snapshots (keeps the newest few, asks first, rebuilds the GRUB snapshot menu).
- **mpv and VLC open floating and centred at two thirds of the screen** (a 4K video used to open them bigger than the screen; VLC also grew to the video's size once it played). Run `./install.sh` once so VLC keeps that size.

## [v1.6](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.6): dark, white and tidy

Run `./install.sh` once after updating (the Lua folder was renamed).

- New defaults: Screenshot button in the Control Center, white visualizer, a wide (3×1) Now Playing widget on first start, the lock screen player above the password field. A fresh install no longer adds Game Mode to the Control Center on its second start.
- Control Center: *Edit Controls* has **Save** and **Cancel**; controls for missing hardware (Wi-Fi, Bluetooth, Airplane Mode) can no longer be added.
- **Dark only**: the Light / Dark / Auto setting, the Dark Mode tile, its *View* menu item and `Super+Alt+A` are gone; YukiShell always uses its dark look and tells GTK apps to prefer dark.
- Menu and popover text on the bar is always white (it turned black over bright backdrops). The shell no longer screenshots the screen to pick a text colour.
- The input method (fcitx5) icon on the bar is white like the others: a keyboard, **VI** or **拼**. No more empty gap where the layout button was.
- **Workspace numbers** setting (*Settings → Menu Bar*): Han, Japanese (katakana), Korean (Hangul), Roman, plain numbers, or match the interface language.
- The Lua config folder `hypr/rice` is now `hypr/scripts` (`./install.sh` moves older installs over).
- Settings' pop-up menus (resolution, refresh rate, Focus times, …) and the colour picker are Liquid Glass.
- The menu bar's left-hand menus (logo, app, File, Edit, …), the keyboard-layout menu and the tray menus use the same glass as the right-hand ones.
- `Super+E` opens Dolphin tiled: full screen on an empty workspace, beside your other windows otherwise.

## [v1.5](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.5): windows and focus

- **New windows open floating and centred**; *Settings → Desktop & Dock → Windows → Open windows floating* turns it off.
- Smoother tile ↔ float switching: Chromium no longer keeps resizing its toolbar after the window has arrived.
- The empty desktop takes focus when the pointer moves onto it; closing a window focuses what's under the pointer.
- **`Super+L` locks at once**: a warmed-up YukiLock waits in the background.
- Music widget keeps the paused track, shows *No Music Playing* with no player, supports **mpv** (with `mpv-mpris`); lyrics removed from the widget.
- **The calendar grows out of the clock** like the Wi-Fi menu, in clear Liquid Glass.
- **No KDE Plasma needed**: Qt apps are themed through qt6ct. Password prompts work (polkit agent). Dolphin's *Open Terminal* opens kitty.
- `warp on` / `warp off` fish command; **`yukishell stats`**.

## [v1.4](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.4): the glass update

- One liquid glass look everywhere: menu bar hover tiles, workspace pills, widgets, Spotlight, the Dock's label and menu, the lock screen.
- One video decoder for the animated wallpaper in all the glass.
- Settings: frosted page area, slider value bubbles, grouped cards, **window border thickness**.
- Window borders follow the accent colour. `Super+Alt+S` hides windows one after another. `Super+Shift+Tab` affects terminals only.
- *Add Cursor Theme…* converts **Windows cursor packs**.
- Lighter: helpers stop with the shell, ~3 background programs every 20 s instead of ~25, GPU use down from ~20 % to ~13 % on a test machine.
- New defaults: pink accent (`#eeacbe`), real-time glass, seconds in the clock, Monday-first calendar, 1 px accent border.
- The install folder is now `~/hypr-yukishell`.

## [v1.3](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.3): widgets and personalisation

- **Resize widgets in grid cells** (1×1 to 4×4), with a design for every shape.
- Music widget: Cover glow, Living artwork, Slim / Bold progress bar, Ambient / Strip visualizer with up to 128 columns.
- **Tint the interface** with your accent colour; one Blur slider for all the glass.
- New **Settings → Cursor** pane.
- `Super+Alt+H` hide / show (later replaced by `Super+Alt+S`); scratchpad removed; Spotlight on `Super+Space` only.
- Works with Hyprland 0.57.

## [v1.2](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.2): faster start

- The bar and Dock show up in about 1 second instead of 5; the live wallpaper plays ~0.3 s after login instead of ~8 s.
- Weather is kept between restarts; no colour flash before the glass.

## [v1.1](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.1): a Settings update

- **Displays**: resolution and refresh rate, with a 15-second safety revert.
- **Network**, **Power**, **Notifications**, **Sound** and **Focus** panes filled out; the lock screen gets its own wallpaper.

## [v1.0](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.0): first release

- YukiShell (menu bar, Dock, Spotlight, Control Center, widgets, notifications, Settings) and YukiLock, in Liquid Glass.
- Animated wallpapers up to 60 fps, playing inside the glass; live windows behind the Dock.
- Rearrangeable Control Center, changeable shortcuts, seven languages.
- About 1.2 GB of RAM at idle instead of ~3.5 GB where it started.
