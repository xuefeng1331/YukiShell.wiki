The short version of every release. If you want all the details, they're on the
[Releases page](https://github.com/xuefeng1331/YukiShell/releases).

To update, run `yukishell update`. If you're on v1.9 or older: `cd ~/hypr-yukishell && git pull && hyprctl reload && yuki-restart`.

## [v3.0.1](https://github.com/xuefeng1331/YukiShell/releases/tag/v3.0.1)

- **Fixed**: with *Hide the menu bar automatically* on, the bar came back blurry, like it forgot its glasses. It even stayed that way after
  you turned the setting off.
- **Fcitx 5** can be in *Settings → Applications → Open at Login* now, and its switch there really works.

## [v3.0](https://github.com/xuefeng1331/YukiShell/releases/tag/v3.0)

- **Security fix, please update.** A web page title, a song name or a notification with hidden HTML in it could make the shell load an
  address from the internet. All text is plain text now.
- **Widget Gallery** with live previews, and six new widgets: Photos, Notes, Reminders, Alarms, Batteries and Stocks.
- **Reply to a message** right in its notification. The app's own buttons are there too.
- **Spotlight** knows money (`100 usd in vnd`), English words (`define serendipity`) and the pages in Settings.
- **Dock**: keep any folder in it, and drop files on an app to open them.
- **Menu bar**: a system monitor, the running recording or timer, auto-hide, and an arrow that folds other apps' icons away.
- **Show Desktop** (`Super+D`) and a **Force Quit** window (`Super+Alt+Esc`).
- **New pages in Settings**: *Storage* clears the junk from your disk, *Accessibility* has reduce motion, reduce transparency and zoom.
- **Export and import** your settings as one file, and choose which apps **open at login**. Apps with their own "start at login" switch
  really start now. Before, they only said they would.
- **Forget a Wi-Fi network** from the Wi-Fi menu. Small popups for Caps Lock, the microphone and the keyboard layout.
- **Fixed**: closing About or the Clock could close the whole shell. One wrong value in a settings file could break the bar or the Dock.

## [v2.9](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.9)

- **Your volume stays where you left it.** The login screen used to set the speakers to 40% and the mic to 100% at every boot. The fix is in
  the login screen, so say yes when YukiShell asks for your password after the update.
- **The volume popup** doesn't show up for no reason anymore, like when you open Steam.
- **Hot corners** can wait for a click: *Activate by* → *Click*.
- **The Quick Note's close button** works. So do the edges of the *Move & Resize* menu.
- The README, the wiki and the release notes are easier to read now. You're looking at the proof.

## [v2.8](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.8)

- **Stage Manager**: one app at a time, the others wait in a strip on the left. Turn it on in *Settings → Desktop & Dock → Windows*.
- **Hot corners**: push the pointer into a corner to open Mission Control, App Exposé, Notification Center, the Control Center or a Quick
  Note, or to lock the screen. They're off in full screen and in Game Mode, so you won't lock your PC in the middle of a fight.
- **Quick Note** (`Super+Shift+N`): a small note on top of everything. It saves while you type, to `Documents/Quick Note.txt`.
- **Your phone in the menu bar**: *Import Photos* copies the new pictures to `Pictures/<phone name>`. It also fixes broken dates and wrong
  file endings.
- **A wallpaper for each monitor**: *Both*, *Left* or *Right* in the picker.
- **Window buttons on every window**, if you want them.
- **Password prompts** can look like YukiShell now (off by default).
- **AirPods menu**, if you have LibrePods.
- You can change your **full name** in Settings.
- **The login screen** shows your nickname and follows your settings right away. When it has an update, it asks for your password once.
- **Mission Control**: swipe between desktops while it's open. App Exposé shows minimised windows too.
- **Fixed**: right-clicking the top-left corner crashed the shell. Oops. Also, some banners stayed for 83 minutes. Double oops.

## [v2.7](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.7)

- **Nickname**: set one in *Settings → Users & Groups* and the lock screen shows it instead of your full name. Emoji work too.
- **A reload notice** that looks like the rest of the shell. It says *YukiShell reloaded*, or shows you the error with the file and line.
- **Dropdowns** open right on top of your choice, only react when you're really on them, and long ones have a search field.
- **The Dock preview** in Settings shows your wallpaper, the glass and the real magnification.
- **Slider values** show up when you point at the knob and go away after you drag it.
- **Buttons in Settings** are easier to see. *Sleep*, *Restart…* and *Shut Down…* are on the Keep Awake card now.
- **New defaults** for new installs: Blur 6, *Keep Awake* on, display off after 5 minutes, no Recents or Downloads in the Dock, a big 2 × 2
  Weather widget, and a few more (see the release notes).

## [v2.6](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.6)

- **`!help` in Spotlight** shows everything it can do. Press `Return` on an example to try it.
- **More units** to convert: area, speed, data sizes, energy, power, pressure, angle, frequency, cups and spoons. You can also write
  *inches* or *miles per hour*. The calculator knows that `1,000` is a thousand and not one.
- **First day of the week**: choose any day in *Settings → Menu Bar*.
- **Dialogs keep their own size.** Before, *Open windows floating* stretched them to 900 × 560, even the password prompt.
- **Closing Spotlight** after you switch workspace doesn't throw you back. A very fast `Alt+Tab` works every time.
- **Wallpaper folders**: you can remove any of them, even the last one. The same video in two folders is only encoded once (it used to burn
  your whole CPU doing it again).
- **Spotlight's glass** looks like the other panels.
- **Long song titles** wait 7.5 s, roll to the end, wait 3.3 s, then start again.
- **`yukishell sc`** deletes every snapshot after you say yes (`-k N` still keeps some).
- Small fixes: *Fill Code* doesn't mistake phone numbers for codes, recent files with quotes in the name open, file search understands
  backslashes, broken Clock and desktop settings are kept aside instead of lost, and an alarm doesn't ring twice after a reload.
- **Removed**: song lyrics on the lock screen.

## [v2.5](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.5)

- **Sliders use your accent colour** in Control Center and the volume menu.
- **`Super` + scroll wheel** is as fast as scrolling on the menu bar: one workspace per notch, no waiting.
- **Big photos open right away in Quick Look.** Before, a 25 MB photo took about a second, every time.
- **Spotlight's sections** open at the right size. They used to open too tall and then shrink.
- **Quick Look doesn't flicker** when you go to the next file.

## [v2.4](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.4)

- **Spotlight's sections** (Apps, Files, Actions, Clipboard, Emoji) open under the search bar, and the bar stays where it is.
- **A Files section** with the files you opened lately and a preview next to them.
- **Restarting the shell doesn't resize your windows anymore.** YouTube Shorts used to jump to another video because of that.
- **`Super` + mouse wheel** doesn't scroll the window under it. Scrolling over the workspace numbers moves one at a time (a swipe used to
  fly through dozens).
- **Menus switch smoothly**, and tray menus grow out of their icon.
- **The right side of the bar has a fixed order.** Tray icons fade in and out and the others stay still.
- **Mute** by clicking the icon in Control Center and the volume menu.
- **Scale and rotation for each screen** in *Settings → Displays* (MacShell #46). Sliders follow the mouse wheel. The picture picker has a
  new look.
- **Fixes**: white text is readable on a bright wallpaper, widgets stay on the screen when it gets smaller, fewer crashes when a window
  closes under the glass (MacShell #41), apps keep realtime priority without rtkit (MacShell #61), and Game Mode doesn't click at you when
  it starts by itself.

## [v2.3](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.3)

- **The glass shows your windows again.** If taking a picture of a window failed once, it never tried again. Now it does.
- **The glass costs less and looks the same.** A window that doesn't move is no longer copied up to 60 times a second for nothing, and only
  the windows you can see through the glass are copied at all.
- **The blur around Control Center** is gone. The panel is still glass.
- **Pictures go in Dolphin's order** when you press ← and → in the image viewer.
- **Games open at their own size**: Roblox (Sober), Minecraft, osu! and Wine `.exe` games.
- **You can spam buttons now.** Ten angry clicks on a Dock icon open one app, not ten. The same goes for Wi-Fi, Bluetooth, Sleep, Trash and
  many more. `yukishell update` won't run twice at once either.
- **All settings are in one folder**, `~/.config/hypr-yukishell/`. Your old folders are moved there, with a link in the old place.
- **The Dock's right-click menu** closes when you click anywhere else. The Settings window uses the Settings icon in the Dock.
- **Clear All** in Notification Center only needs one click.
- **The first click after scrolling works.** It used to only stop the scrolling.
- **Desktop icons** are only on the main display.
- **Text on your accent colour** is dark or white, whichever is easier to read. The colour picker uses OKLCH, so every row really looks
  equally bright.
- **Numbers don't wiggle**: every digit in the clock, the battery and the timers has the same width.
- **Long dropdowns** filter while you type. The small × buttons are easier to hit.
- And many small things: day names in the weather widget are translated, the GPU temperature is a whole number, Spotlight finds "set" →
  System Settings.

## [v2.2](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.2)

- **Minimised windows** come back to the desktop you're on, in front. Hidden ones come back where you hid them. `Super+Shift+M` brings back
  all the minimised ones.
- **Fill Code**: when a notification has a login code, one click types it for you.
- **Trash in the Dock**: it looks full or empty, hops when you throw something in, and shakes when you empty it.
- **The lock screen is glass too**: notifications, timer, music player and password field.
- **The password field** has a blinking cursor, keeps what you type while it checks the last try, and tells you the real reason when it
  fails (like a locked account after three wrong tries).
- **The lock screen has nicer animations**: things come in one after another, and a small lock opens when your password is right.
- **The login screen** unlocks your keyring, so apps don't ask for your password again. It lets you choose the account and session, has
  Sleep, Restart and Shut Down, and uses each account's keyboard layout. `bash install.sh --remove-login-screen` puts greetd's own settings
  back.
- **Desktop icons and widgets share one grid**, like on a phone. Icons move away when you drag a widget over them. Long names are cut in
  the middle, so you can still see the file ending.
- **Brightness works on every monitor at once**, with the slider or the keys.
- **Your IP address** is in the Wi-Fi menu.
- **Screenshots** can be saved on the Desktop. Two in the same second don't overwrite each other.
- **Click anywhere to close a bar menu**, also on another monitor.
- **A lighter Dock**: smoky grey instead of almost black.
- **Fixes**: opening a window doesn't pull your pointer into it anymore, and the music visualizer keeps moving under other windows.
  `clockAppEnabled` in settings.json turns the Clock app off.

## [v2.1](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.1)

- **Mission Control and App Exposé** (`Super+Alt+Up` / `Super+Alt+Down`, or three fingers up / down): see all your windows, live, and drag
  them to another desktop.
- **Spotlight finds files and folders**, with a preview.
- **The Dock** got unread badges, progress bars, a Downloads stack and your last used apps. Icons bounce when an app needs you.
- **Desktop icons**, with folder colours, renaming and a quick preview. *Folder Icon…* can put any picture on a folder.
- **Move & Resize**: put a window in a half or a quarter, fill the screen or centre it. Use the **Window** menu, `Super+Ctrl+Alt+Arrows`,
  `Super+Ctrl+F` / `C` / `R`, or the green window button.
- **Notifications are grouped by app.** Click a stack to open it.
- **Live Text** (`Super+Shift+T`): pick a part of the screen and copy the text in it (needs `tesseract`).
- **Shake the pointer to find it** (*Settings → Cursor*). We've all been there.
- **A login screen** that looks like the lock screen. The installer asks if you want it.
- **The installer** asks once, then does everything, even long AUR builds. `--yes` asks nothing.
- **More glass**: the desktop's right-click menu, the sheets it opens, the names in the Dock and more.
- **The Dock** uses about half the CPU when you move over it.
- **Steam games** open at their own size and not in a tiny window.
- **Fixes**: the volume pop-up shows over fullscreen windows, clicking a wired network opens its settings instead of disconnecting you, and
  the Downloads menu scrolls.

## [v2.0](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.0)

- **Lock and turn the display off by themselves** after some time (*Settings → Lock Screen*). Both wait while Keep Awake or Game Mode is on.
- **Choose your keyboard layout** in *Settings → Keyboard*.
- **`yukishell update`**, and an *Update* button in *Settings → About*.
- **`./install.sh --uninstall`** removes YukiShell and gives you your old files back.
- **New shortcuts**: `Super+Tab` (last workspace), `Super+/` (all shortcuts), `Super+Shift+S` (screenshot a region).
- It says hi the first time you start it.

## [v1.9](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.9)

- **The installer is two lines now.** It gets every package itself and asks for your password once.
- **Fixed a scary one**: without the hyprlock package, you could lock your PC but not unlock it.
- **Drag a window to a workspace**: hold it over a number in the menu bar with *Super + left button*. It turns into its icon. Let go and it
  moves there.
- **Three glass styles**: **Normal** (plain), **Acrylic** (blurry) and **Liquid Glass**.
- **Game Mode** only starts by itself for real fullscreen games. Steam games show their real name and icon, not `steam_app_…`.
- **Faster workspace switching.** With music playing, the shell uses about 4% of a core instead of 24%.
- **Menus grow out of their title** when you open them.
- **Monitors you plug in later** get the wallpaper too. Windows that stopped showing in the glass come back by themselves.
- **New installs** get a default wallpaper, and the terminal, Dolphin and Chromium in the Dock.
- `Super+Shift+Tab` can't make a window invisible anymore.

## [v1.8](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.8)

- **Scroll on the menu bar**: left of the workspaces changes the brightness, right of them the volume.
- **All shortcuts are in Settings**, in groups, also the ones that were hidden before.
- **Widgets fill their card** at every size, and big ones show more. The clock widget shows your own city. It said "RIY" before, no matter
  where you live.
- **The volume and brightness pop-up** is glass.
- **The visualizer** goes on from where it stopped after a pause. The music widget follows the player you started last.
- **Songs without a cover** get a music note.
- **Floating windows are 900×560.** File pickers and Settings keep their own size.
- **Click opens an app tiled, `Shift`+click opens it floating**, in the Dock and in Spotlight.
- `Super+Return` opens the terminal tiled again (`Super+Shift+Return` floats).
- **Keyboard focus** follows the pointer better. A new window gets the keyboard even when the pointer is on the desktop.

## [v1.7bf](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.7bf)

- The colours of `ll` / `la` / `cll` are in `ll` itself now. You can delete the old `~/.local/bin/yuki-ls`.

## [v1.7](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.7)

Run `./install.sh` once after updating.

- **A new fish prompt**: Arch logo, YukiShell in blue to pink, folder, git branch, how long slow commands took, and the time on the right.
- **`ff` / `fff` and `ll` / `la` / `cll`** use the same blue to pink colours.
- All the fish aliases are in the repo now. `warp` is not included anymore.
- **Floating windows are 1280×800**, in the middle.
- **Chromium always tiles.** Links from other apps open in a small floating Chromium window.
- `Super+Shift+Q` force quits.
- Settings looks cleaner: one set of text sizes, reset icons, switches in your accent colour.
- Icons for every kind of weather, a glass menu for the Dock, and swayimg opens your pictures.
- Dolphin's *Open With* has apps in it again. `yukishell sc` cleans up snapper snapshots.

## [v1.6](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.6)

Run `./install.sh` once after updating (the Lua folder has a new name, `hypr/scripts`).

- **Dark only.** The Light / Dark / Auto setting and `Super+Alt+A` are gone.
- Text on the bar and in its menus is always white. It used to turn black over bright things.
- **Workspace numbers** can be Han, Japanese, Korean, Roman, plain, or follow your language.
- *Edit Controls* in the Control Center has **Save** and **Cancel**. You can't add controls your PC has no hardware for.
- The input method icon is white like the others: a keyboard, **VI** or **拼**.
- More menus are glass: the ones on the left of the bar, the tray menus, the ones in Settings and the colour picker.
- `Super+E` opens Dolphin tiled.
- New defaults: a Screenshot button in the Control Center, a white visualizer and a wide music widget.

## [v1.5](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.5)

- **New windows open floating in the middle.** Turn it off in *Settings → Desktop & Dock → Windows → Open windows floating*.
- Switching a window between tiled and floating is smoother.
- The keyboard follows your pointer, also onto the empty desktop.
- **`Super+L` locks right away**, because a YukiLock is always waiting.
- The music widget keeps a paused song, works with **mpv** (with `mpv-mpris`), and has no lyrics anymore.
- **The calendar grows out of the clock.**
- **You don't need KDE Plasma.** Qt apps use qt6ct, password prompts work, and Dolphin's *Open Terminal* opens kitty.
- New commands: `warp on` / `warp off` and **`yukishell stats`**.

## [v1.4](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.4)

- The same glass everywhere: menu bar, widgets, Spotlight, Dock and lock screen.
- All the glass shares one video decoder for the moving wallpaper.
- Window borders use your accent colour, and you can change how thick they are.
- `Super+Alt+S` hides windows one after another. `Super+Shift+Tab` only works on terminals.
- *Add Cursor Theme…* takes **Windows cursor packs**.
- Lighter: about 3 background programs every 20 s, down from about 25. GPU use went from about 20 % to about 13 % on my test PC.
- New defaults: pink accent (`#eeacbe`), real-time glass, seconds in the clock, weeks start on Monday, a 1 px border.
- The folder is called `~/hypr-yukishell` now.

## [v1.3](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.3)

- **Resize widgets** from 1×1 to 4×4. Each shape has its own layout.
- The music widget got Cover glow, Living artwork, a Slim or Bold progress bar, and a visualizer with up to 128 columns.
- **Tint the interface** with your accent colour. One Blur slider for all the glass.
- A new **Settings → Cursor** page.
- `Super+Alt+H` hides and shows windows (it's `Super+Alt+S` now). The scratchpad is gone. Spotlight is only on `Super+Space`.
- Works with Hyprland 0.57.

## [v1.2](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.2)

- The bar and Dock show up in about 1 second. It was 5. The moving wallpaper starts about 0.3 s after you log in. It was 8.
- The weather is still there after a restart, and the glass doesn't flash a random colour first.

## [v1.1](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.1)

- **Displays**: change the resolution and refresh rate. If you can't see anything, it goes back after 15 seconds.
- More in **Network**, **Power**, **Notifications**, **Sound** and **Focus**. The lock screen can have its own wallpaper.

## [v1.0](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.0)

- YukiShell (menu bar, Dock, Spotlight, Control Center, widgets, notifications, Settings) and YukiLock, all in glass.
- Moving wallpapers up to 60 fps, also inside the glass. You can see your windows live behind the Dock.
- A Control Center you can move around, shortcuts you can change, seven languages.
- Uses about 1.2 GB of RAM when it does nothing. It was about 3.5 GB where it started, so I call that a win.
