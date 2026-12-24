The highlights of each release. The full notes are on the [Releases page](https://github.com/xuefeng1331/YukiShell/releases).

To update: `yukishell update` (from v1.9 or older: `cd ~/hypr-yukishell && git pull && hyprctl reload && yuki-restart`).

## [v2.8](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.8)

- **Stage Manager** (*Settings → Desktop & Dock → Windows*): one app at a time on each desktop, the others in a strip on the left.
- **Hot corners** (*Settings → Desktop & Dock → Hot Corners*): Mission Control, App Exposé, the Notification Center, the Control
  Center, a Quick Note or the lock screen; off in full screen and Game Mode.
- **Quick Note** (`Super+Shift+N`): a small note over everything, saved as you type to `Documents/Quick Note.txt`.
- **Your phone in the menu bar**: *Import Photos* copies the new pictures from its camera folder to `Pictures/<phone name>`, with
  broken dates and wrong extensions fixed.
- **A wallpaper per monitor** (*Both* / *Left* / *Right* in the picker), **window buttons on every window**, an optional
  **password sheet** in the shell's style, an **AirPods menu** (with LibrePods), and your **full name** can be changed.
- **The login screen** shows your nickname, follows your changes at once and asks once for your password when it has an update.
- **Mission Control**: swipe between desktops inside it; App Exposé shows minimized windows.
- **Fixed**: right-clicking the screen's top-left corner crashed the shell; banners with their own timeout stayed ~83 minutes.

## [v2.7](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.7): Seamless menus, a nickname and reload notices

- **Nickname** in *Settings → Users & Groups*, shown on the lock screen instead of your full name (any script, emoji too).
- **A reload notice in the shell's style**: *YukiShell reloaded*, or the error when a reload fails, and the file and line when
  only one part didn't load (Quickshell's own popup called that a success).
- **Dropdowns** fit their longest choice, react only on the pill, and open out of it with your choice right over it; long lists
  get a filter field. Digits line up.
- **The Dock preview** in *Settings → Desktop & Dock* shows your wallpaper, the Dock's glass and real magnification.
- **A slider's value** fades after you drag it and shows when you hover the knob.
- **Settings buttons stand out**; *Sleep*, *Restart…* and *Shut Down…* sit on the Keep Awake card.
- **New defaults** for new installs: Blur 6, *Keep Awake* on, display off after 5 minutes, no Recents or Downloads stack in the
  Dock, a large 2 × 2 Weather widget, and more (see the release notes).

## [v2.6](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.6): Help, week start and steady dialogs

- **`!help` in Spotlight** lists everything it understands and its keys; `Return` on a line with an example puts it in the
  search field to try. **More units**: area, speed, data sizes, energy, power, pressure, angle and frequency, cups and spoons,
  and long names like *inches* or *miles per hour*. The calculator reads `1,000` as a thousand; a dot is the decimal point.
- **First day of the week**, Sunday to Saturday, in *Settings → Menu Bar*, for every calendar.
- **Dialogs keep their own size** when *Open windows floating* is on (they were stretched to 900 × 560), Proton VPN's and the
  password prompt's included.
- **Closing Spotlight after switching workspace** keeps you there; **a fast `Alt+Tab`** always switches.
- **Wallpaper folders**: remove any of them, even the last; copies of the same video share one set of encodes (adding such a
  folder re-encoded everything at full CPU); the image count follows deletes as they happen.
- **Spotlight's glass matches the other panels**, and window styles read *Opaque, Acrylic, Liquid Glass*.
- **Long song titles** in Now Playing hold still 7.5 s, roll to their end, rest 3.3 s and start over.
- **`yukishell sc`** deletes every snapshot after you confirm (`-k N` still keeps some).
- Smaller fixes: verification codes skip phone and order numbers, recent files with quotes in their names open, file search
  takes backslashes literally, unreadable Clock and desktop settings are kept aside with a notice, an alarm doesn't ring twice
  after a reload, white slider knobs, switches and morphing icons render right.
- **Removed**: song lyrics on the lock screen.

## [v2.5](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.5): Smooth Files, quick wheel

- **Sliders in your accent color**: the value and knob of Control Center's Display, Sound and Microphone sliders (and the
  Sound menu's) follow the accent color, as the switched-on controls already did.
- **Super + scroll wheel is as fast as the menu bar**: one workspace per notch, no wait between them; the window under the
  pointer still doesn't scroll.
- **Quick Look shows big photos at once**: a photo over 1.5 MB gets a small preview made once and reused (a 25 MB,
  60-megapixel photo took about a second, one after another down the list), and opening *Files* prepares the first recent
  files' previews in the background.
- **Spotlight's sections no longer overshoot**: after *Files*, the box grew while fading out, then opened the next section too
  tall and shrank. Every section now opens at its own size.
- **Quick Look no longer flickers**: picture, name and details change together once the next file is ready, instead of going
  blank, showing the file's icon and moving the lines below up and down.

## [v2.4](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.4): Steadier Spotlight, steady windows, fading tray icons

- **Spotlight sections open under the search bar**: Apps, Files, Actions, Clipboard and Emoji open in one glass box under a
  search bar that stays put; click from one section straight to another. One search field for every section; click the lit
  button again or press `Esc` to go back. It opens without a bounce, sections cross-fade, and no ghost of the last section shows.
- **A Files section**: the files you opened lately, newest first, with Quick Look. Type to search your files by name.
- **Restarting the shell no longer resizes your windows** (a YouTube Shorts page jumped to another video): Hyprland keeps the
  menu bar's strip itself, for every screen whose mode is kept in *Settings → Displays*.
- **Super + mouse wheel no longer scrolls the window under the pointer**, and scrolling over the workspace numbers moves one
  workspace per notch or touchpad swipe (a swipe used to fly through dozens).
- **Menus switch smoothly**: going from one bar menu to Control Center no longer flashes the closing menu in the top-left
  corner, Spotlight → a bar menu takes one click, tray and keyboard-layout menus grow out of their icon, and moving between
  two apps' tray menus glides.
- **A fixed order on the right of the bar**, with the input method next to the volume. **Tray icons fade in and out** as
  their apps start and quit, and the icons beside them stay still.
- **Mute by the icon** in Control Center and the volume menu; every slider is as long as Display's.
- **Scale and rotation for each screen** in *Settings → Displays* (MacShell #46). **Sliders follow the mouse wheel**, and the
  picture picker is restyled.
- **Fixes**: glass knobs and pills keep their light while they move; white text stays readable over a bright wallpaper;
  desktop widgets stay on screen when the screen shrinks; fewer crashes when a window closes under glass (MacShell #41);
  apps keep realtime priority without rtkit (MacShell #61); automatic Game Mode no longer plays the switch click.

## [v2.3](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.3): Lighter glass, one settings folder, OKLCH colours

- **Glass shows the window behind it again**: a window capture that failed before its first frame stayed dead, so Control
  Center's glass, menus, Notification Center, Spotlight and the Dock showed the wallpaper and desktop widgets where
  that window (a game, say) was. Failed captures now retry, first after 0.3 seconds (they fail most while a window opens or
  resizes), then less often, up to every 9.6 seconds.
- **No blur around Control Center**: the soft blur around the open panel is gone. The panel keeps its own glass.
- **Glass costs less**, and looks the same.
  - A still window under open glass, under the bar or by the Dock no longer keeps the shell redrawing up to 60 times a
    second. Each copy of it made the screen redraw, which filled the next copy. Window copies now wait until the shell's last
    frame is on screen, and only a window that changes fills them. A window that keeps changing (a video) is still followed
    at full speed.
  - Spotlight, the volume and brightness popup, the window switcher and the wallpaper picker no longer make the bar copy
    every window as well.
  - Control Center and the menus copy only the windows their glass can show, not a video playing beside them.
  - Mission Control no longer copies still windows 4 times a second, and a timer the bar ran 4 times a second on every
    screen is gone.
- **Pictures in Dolphin's order**: ← and → in the image viewer (swayimg) go through the folder the way Dolphin shows it: by
  name, size, date or type, either way round, including the default sort for folders you never set one for. It used its own A-Z order before, which also put names like `hiyuki-b` and `Hiyuki c` the other way round.
- **Games open at their own size**: Roblox (Sober), Minecraft, osu! and Wine `.exe` games skip the 900×560 size of
  *Open windows floating*, as Steam games already did.
- **Buttons you can spam**: a burst of clicks no longer does the thing once per click.
  - Dock app icons start one copy and wait for its window. Middle-click and *New Window* still open another.
  - Trash and desktop items open one window.
  - Wi-Fi, Bluetooth, Airplane Mode and the power profile flip at once but send one command with your last choice, so the
    radio can't end up opposite to the switch.
  - Fill Code types the code once, the colour picker opens one picker, and Sleep (menu, Spotlight, Settings, login screen)
    no longer queues a second suspend that fires right after you wake the computer.
  - A double-click on a window's red light closes that window only, not the one under it.
  - VPN rows, Spotlight, menus, sheets, Control Center pages and the Clock app ignore clicks while they fade out, so a quick
    second click doesn't run the action again (two alarms, two New Folders). `yukishell update` refuses to run twice at once.
- **The Dock's right-click menu closes when you click anywhere else**, not only near the Dock.
- **Settings in the Dock**: the open Settings window lights the Settings icon by the Trash instead of adding a second
  YukiShell icon, and clicking that icon brings Settings forward on the page it's on.
- **Displayed details**:
  - The bell's panel is called *Notification Center*, as in Settings.
  - The weather widget's "Now" matches the big temperature, its hours follow the 24-hour clock, and day names are translated.
  - The GPU temperature is a whole number.
  - The resolution picker shows a custom mode instead of the first one in the list.
  - The stopwatch uses your locale's decimal mark.
  - Spotlight finds actions by any word ("set" → System Settings).
  - *Keep Awake* is no longer listed under "While Do Not Disturb Is On"; it's in *Power* and Control Center.
- **All settings in one folder**: `~/.config/hypr-yukishell/` holds the bar, Dock, widgets, lock screen and shell settings, and
  *Settings → About → Shell settings* opens it. The old folders in `~/.config/` are moved in on the next start, with a link left behind.
- **Clear All** in Notification Center disappears as soon as you click it; more clicks used to restart the sweep, so clearing took longer.
- **The first click after scrolling works**: lists stop where the wheel leaves them instead of gliding on, so a click (on *About*
  at the bottom of the Settings sidebar, say) no longer only stops the glide.
- **Desktop icons on the main display only**, as on a Mac; the other monitors show just the wallpaper.
- **Readable text on the accent**: menu rows, Spotlight results, buttons and text selections pick dark or white text from
  the accent's perceived lightness (OKLCH), so a light accent like pink gets dark text instead of faint white.
- **OKLCH colours**: every row of the colour picker is one perceived lightness, and the wallpaper-tinted menu edge is equally
  bright on blue and yellow wallpapers. With the accent wash off, greys still keep a faint hint of the accent.
- **Calmer details**: Notification Center cards come in one after another as it opens; Settings explanations stop at about 65
  characters a line with a little more line spacing and no lone last word; notification text breathes a little more;
  the Calendar widget's capitals get some letter spacing.
- **Long dropdowns filter as you type** (a monitor's resolutions); Return takes the first match.
- **Wi-Fi's first scan** shows rows shaped like networks instead of one line that jumps to a list.
- **Bigger hit areas** for the small × buttons (notifications, wallpaper folders, search fields, world clocks), without
  changing how they look.
- **Ticking numbers hold still**: in the menu bar clock, battery percentage, stopwatch, timers, the Player widget, slider values and
  the lock screen, every digit is as wide as the widest one, so the icons beside the clock no longer shift every second.

## [v2.2](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.2): Trash, login screen, Fill Code

- **Minimise and restore the Mac way**: clicking a minimised window in the Dock, picking it in `Alt+Tab`, Spotlight or the
  Window menu brings it back onto the desktop you're on, in front, instead of opening the minimised windows over everything.
  A hidden window (*Hide*, `Super+Alt+S`) comes back where you hid it. Clicking an app's Dock icon takes turns through its
  windows on screen and brings a minimised one back only when none is showing. `Super+Shift+M` and *Window → Show Minimized
  Windows* bring all of them back. None of this moves the pointer.
- **Fill Code**: a notification with a one-time code ("Your verification code is 123456", "G-123456", "123 456") gets a
  *Fill Code* button that types the code into the box you were typing in and copies it (marked sensitive, so clipboard
  history skips it).
- **A lighter Dock in dark mode**: smoky grey glass instead of near-black, so it still reads as glass over dark wallpapers.
- **Lock screen in Liquid Glass**: notifications, the timer and alarm card, the music player and the password field refract like the
  shell's panels and follow *Settings → Appearance* (strength, rim, opacity; Acrylic gives frosted glass). "N more notifications"
  sits on a glass pill. The login screen matches.
- **Password field**: a blinking text cursor; what you type while a wrong password is being checked is kept for the next try; the
  real reason is shown when signing in fails (for example a locked account after three wrong tries) instead of "Incorrect
  password"; `Return` on an empty field shows where to type. The cursor rides right behind the dots without trailing or jumping
  over them, and comes back lit after a check.
- **Lock screen feels like a flagship phone**: it comes in in order (clock, music, notifications one by one, then the password
  field); a lock above the date unlatches when the password is right before the screen dissolves; the Caps Lock sign reacts the
  moment you press the key.
- **The login screen unlocks your keyring**, so apps no longer ask for your password again after you sign in.
- **Login screen extras**: with more than one account or desktop session, Liquid Glass buttons along the bottom pick them (it
  remembers your session); Sleep, Restart and Shut Down sit at the bottom right; each account signs in on its own keyboard
  layout. *Settings → Lock Screen → Login screen* syncs it and updates the installed copy after you pull changes.
  `bash install.sh --remove-login-screen` puts greetd's own settings back.
- **Desktop icons and widgets share one grid**, like a phone's home screen: each widget cell holds 2 x 2 icons (one when the
  icons are large), icons line up with the widgets' edges, and while you drag or resize a widget the icons under it move aside.
  An icon dropped on a widget goes to the nearest free place. Fixes icons sliding under the third column of a 3-wide Player.
- **Desktop names like Finder's**: two lines, the last cut in the middle so the end and the extension stay
  ("Screenshot-2026-1…59.png"); select an icon and its whole name shows on an accent pill.
- **The Player widget's visualizer keeps moving under windows** (see-through ones show it); it rests only under a fullscreen
  window and in Gaming mode.
- **Click away to close bar menus anywhere**: a click below an open menu (where the Dock is) or on another monitor closes it,
  like a click beside it already did; it also works over a fullscreen window on the other monitor.
- **Trash in the Dock** (a slim bin of our own, not the icon theme's), after Downloads and Settings: it shows full or empty, hops when something lands in it, and Empty Trash
  (right-click, confirm) shakes it empty. Drop desktop icons or files from a file manager on it. *Settings → Desktop & Dock →
  Show Trash in the Dock*.
- **Brightness on every monitor**: the slider and the brightness keys set every external monitor (DDC/CI) at once, each scaled to
  its own range, and a laptop panel together with them. Plugging a monitor in or out is noticed.
- **Your IP address in the Wi-Fi menu** next to the network and signal; wired connections in the network menu show theirs.
- **Control Center glow**: the backdrop around the open Control Center blurs softly.
- **Screenshots: Save on Desktop** (*Settings → Menu Bar → Screenshots*), into your real Desktop folder even when it has a
  translated name; two screenshots in the same second no longer overwrite each other.
- **Fixes**: `clockAppEnabled` in settings.json turns the Clock app off (a ringing alarm can still be stopped); the desktop's
  trash fallback no longer replaces an older trashed file of the same name. A window that opens while the pointer rests on the
  desktop (Settings with `Super+Z`, for one) no longer pulls the pointer into its middle, where your next click would land. Windows
  on the minimised or hidden workspace count again for the Dock's auto-hide, the menu bar's look, `Super+Alt+S` and
  `Super+Shift+Tab` (Hyprland 0.57 gives those workspaces no number).

## [v2.1](https://github.com/xuefeng1331/YukiShell/releases/tag/v2.1): the big update

- **Mission Control and App Exposé** (`Super+Alt+Up` / `Super+Alt+Down`, or three fingers up / down): every window at a glance,
  live; drag one onto a desktop at the top to move it there. *Show All Windows* in a Dock icon's menu.
- **Spotlight finds files and folders**, with a Quick Look preview beside the results (`Ctrl+Return` shows the file in its folder).
- **Dock**: unread badges and progress bars (apps that use the Unity launcher API), a bounce when an app needs you, a Downloads stack,
  and the apps you used last.
- **Desktop icons**: the files on your desktop, with folder colours, renaming and a quick preview (*Settings → Desktop & Dock*).
- **Folder pictures**: *Folder Icon…* in a folder's right-click menu can give it any picture (*Choose Picture…*) or the picture, video
  still or icon of a file inside it (*From This Folder*). *Default* puts the normal folder back. Folder symbols and colours now come
  from Papirus-style icon packs too.
- **Desktop sheets open above your windows** (Rename, Quick Preview, Folder Icon, Folder Emoji, Add Folder): they used to open behind
  any window covering the middle of the screen. `Escape` closes any of them, and they step aside while their file dialog is open.
- **Move & Resize**: tile a window into a half, a quarter, fill the screen or centre it, from the **Window** menu,
  `Super+Ctrl+Alt+Arrows`, `Super+Ctrl+F` / `C` / `R`, or the green button of the new window buttons (*Settings → Desktop & Dock →
  Window buttons*, off by default).
- **Notification Center groups notifications by app**; click a stack to open it.
- **Live Text** (`Super+Shift+T`): pick a part of the screen and its text is copied (needs `tesseract`).
- **Shake the pointer to find it** (*Settings → Cursor*).
- **A login screen that looks like the lock screen**: the installer offers it (greetd) when you have no login screen.
- Icons that match: wired connections, Bluetooth mice, phones and speakers, a muted volume, the calculator, Users & Groups, PDFs and
  videos on the desktop, and notifications from apps that send no icon.
- **More Liquid Glass**: the desktop's right-click menu (now fades in, works with the keyboard and with press, drag and release), the
  Rename, Quick Look, link, symbol and emoji sheets it opens, the Dock's app name bubbles, the Move & Resize menu, window titles in
  Mission Control and the clock's alarm and timer banner.
- **Fixes**: the Downloads stack's menu scrolls and has *Remove from Dock*; clicking a connected wired network opens its settings
  instead of disconnecting it; shake to find no longer lags the system and grows and shrinks smoothly.
- **Installer: say yes and wait.** It explains what it's about to do and asks once, asks how you want to log in when you have no login
  screen (SDDM, or Hyprland starting by itself on the text console), keeps sudo alive through long AUR builds, and offers to restart at
  the end. `--yes` asks nothing.
- **Drag a window to a workspace**: the icon stays steady while gliding across the numbers, the dropped window no longer flashes on the
  menu bar glass, the window growing back from its icon stays under the menu bar, and the glass follows it while it changes size.
- **The volume and brightness pop-up shows over fullscreen windows** (videos, games).
- **Steam games skip the 900×560 floating size** of *Open windows floating*, native and Proton alike: they open the way Hyprland
  would open them, so a game no longer starts squeezed into a small window.
- **Smoother Dock magnification**: the glass no longer re-allocates its textures on every pointer move, and the app name bubble waits
  until the pointer rests on an icon. About half the CPU while sweeping across it, more with many pinned apps.
- **Wi-Fi status** finds the connected network on more systems.
- The shell's own windows no longer show up in the Dock's recent apps.

## v2.0

- **Lock automatically and turn the display off** after a set time without input (*Settings → Lock Screen*). Off by default; both wait while Keep Awake or Game Mode is on.
- **Keyboard layout picker** in *Settings → Keyboard*.
- **`yukishell update`** and an *Update* button in *Settings → About*.
- **`./install.sh --uninstall`** removes YukiShell's links and restores your old files.
- **New shortcuts**: `Super+Tab` (previous workspace), `Super+/` (every shortcut), `Super+Shift+S` (screenshot a region).
- A welcome message on first run.

## v1.9

- **Two-step installer**: download `install.sh` and run it. It installs every package itself (repositories and AUR), sets up a machine with no Hyprland config, and asks for your password once.
- **Lock screen on a system without hyprlock**: the lock screen authenticated through hyprlock's PAM file, so without the hyprlock package a locked session could not be unlocked. It now uses `login`. `Super+L` also works while locked, to bring back a crashed lock screen.
- **Glass captures recover**: a window that resized or went full screen stopped showing in the glass until the shell restarted; the capture now restarts by itself.
- **Monitors plugged in later** get the wallpaper (still and video). Settings is centred at its scaled size on small screens.
- **New installs**: a default wallpaper, and the terminal, Dolphin and Chromium in the Dock. The monitor is no longer pinned to one output, and fastfetch no longer points at a missing picture.
- `Super+Shift+Tab` could turn a window invisible; the menu bar background blur rule is now included.
- **Window drag to a workspace, polished**: the window turns into its icon through a live snapshot that first covers it exactly, so there is no flash, no double image and no fade-in when it comes back. Fullscreen and maximized windows arrive on the new workspace the way they were, tiled windows keep tiling, and pinned windows get a plain drag. The drag now grabs the same window Hyprland moves, even where windows overlap. A window is never left invisible: not when its app closes mid-drag, Hyprland reloads its config, or the shell restarts.
- **Drag a window to a workspace**: while moving a window with *Super + left button*, hold it over a workspace number in the menu bar. The window turns into its app icon and the number lights up; let go to send the window there (a floating window keeps its old position). Move off the number to get the window back.
- **Three glass styles**: *Settings → Menu Bar → Menu Bar style* and *Desktop & Dock → Dock style* choose **Normal** (a plain panel), **Acrylic** (a frosted blur of what is behind, without refraction) or **Liquid Glass**. Acrylic replaces *Normal Blur*, which only tinted the panels without blurring them. The style covers the menus, popovers, Control Center, notifications, Spotlight, the window switcher, the wallpaper picker and the menu bar itself; Settings, Clock, About and the file picker are solid in Normal and see-through over Hyprland's window blur otherwise, and the Clock alarm banner gets Hyprland's blur. The screenshot tool's size label and hint are glass instead of black pills.
- **Games**: automatic Game Mode only starts for a game in real fullscreen, so a windowed (maximized) game no longer turns off the workspace-switch animations. Steam games and gamescope tile instead of opening at the 900×560 floating size, even with *Open windows floating* on. Steam games show their name and icon (e.g. "Wuthering Waves") in the menu bar, Dock and window bar instead of `steam_app_…`.
- **Smoother workspace switching**: switching workspaces (or moving the pointer between windows) no longer makes the shell ask Hyprland for every window 60 times a second for 1.5 seconds; a few quick checks do the job. The audio visualizers stop working while they are hidden (closed Control Center, the unused Music widget layout) or while windows cover the desktop, so the shell's main thread uses about 4% of a core instead of 24% while music plays.
- **The menu bar's menus animate like its other popups**: Apple, the app menu, File, Edit, View, Window and Help grow out of their title when opened and shrink back into it when closed, instead of a quick fade.

## [v1.8](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.8): the widgets and shortcuts update

- **The brightness and volume indicator** uses the same Liquid Glass as the menu bar's popups, with an icon and bar that follow the light and dark themes.
- **Scroll the menu bar for brightness and volume**: scrolling the empty space left of the workspace numbers changes the screen brightness, right of them the volume (5% per notch, with the on-screen indicator).
- **Keyboard shortcuts in Settings**: every shortcut is listed, including the ones that were hidden (the other arrows and workspace numbers of a group, Pseudo-tile, the mouse and scroll-wheel binds, and the volume, brightness and media keys). They are grouped into Apps, Windows, Focus and Workspaces, YukiShell, Screenshots and Recording, Media and Hardware, and System, and the keys sit in three aligned columns. In your own binds, `section("Name")` starts a new group and binds that share a description are shown as one row.
- **Widgets fit every size**: the Calendar and Weather contents fill their card with even margins on all sides (they used about 90% of it, leaving a wider gap on the right and bottom). The Calendar stretches over medium and large cards and spaces its rows by the weeks the month has; the tall Calendar lists the following weeks; the Weather widget fetches 24 hours and 16 days so tall and large cards fill with forecast rows. 4×3 and 4×4 widgets use the large layout, so the Clock and Music widgets no longer run off the edge; the tall Clock centres its digits. Without a cover, the music note lines up with the text margin.
- **Control Center**: the music card says "No Music Playing" when no player is running.
- **A plain music note for tracks without a cover**: the Music widget shows it instead of the playing app's icon, and both the widget and the Control Center's music card draw it without a background tile.
- **mpv, VLC and swayimg open at 900×560**, centred, like every other floating window (they used two thirds of the screen).
- **The audio visualizer no longer blanks on resume**: after a pause the bars carry on from where they froze instead of disappearing for a moment. The audio capture keeps running for two minutes after a pause, so resuming within that time is instant.
- **Widget fixes**: the Music widget switches to the player you started last, even when an older one that is still playing has cover art (pausing it hands the widget back). The Clock widget is labelled with your own time zone's city (it always said "RIY") and follows the menu bar's 24-hour setting instead of always showing 12-hour time.
- **Bug fixes**: Alt+Tab from the desktop no longer logs an error, and `Shift+Alt+Tab` from the desktop lands on the last app instead of skipping it. Dismissing a notification only lowers the unread count when that notification was unread (a stale dismiss could drop one from the lock screen). The glass knobs and lenses in Settings no longer log a shader warning on every switch.
- **Focus follows the pointer more reliably**: with the pointer resting on the desktop, no window takes the keyboard after you minimize, hide or send away the window you were using, or switch workspaces with `Super`+number or `Super`+scroll (Alt+Tab and the Dock still focus the window you pick). A window that opens while the pointer is on the desktop now gets the keyboard; before, typing went nowhere until you moved the pointer onto it.
- **Desktop widget margins**: widgets sit 28 px from the left and right screen edges, the same as the gap under the menu bar (the grid columns spread to fill the width instead of being centred).
- **Music widget margins**: shuffle and repeat line up with the album art and the progress bar, so the left and right margins match the top.
- **Floating windows are 900×560**: new windows with *Open windows floating*, `Super+Alt+Space`, floating Chromium, Dolphin and terminals, and Shift-launches from the Dock and Spotlight. File pickers, Save/Open dialogs, the YukiShell picker and Settings keep their own sizes.
- **Dock and Spotlight choose tiled or floating**: a click or `Enter` opens the app tiled; `Shift`+click or `Shift+Enter` opens it floating (900×560, centred). The Dock's right-click menu adds *Open Floating* / *New Floating Window*.
- `Super+Return` opens the terminal tiled again, even with *Open windows floating* on (`Super+Shift+Return` still floats).

## [v1.7bf](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.7bf): bug fix

- The `ll` / `la` / `cll` colours are now built into `ll` itself; the separate `yuki-ls` command is gone (delete the leftover `~/.local/bin/yuki-ls`).

## [v1.7](https://github.com/xuefeng1331/YukiShell/releases/tag/v1.7): the terminal and windows update

Run `./install.sh` once after updating (new fish functions, `yuki-ls`, `fff` and the link handler).

- **New fish prompt**: Arch logo, **YukiShell** in a blue-to-pink gradient, folder, git branch, slow-command time, exit code, and the time on the right. Catppuccin Mocha syntax colours. No longer needs `fish-pure-prompt`.
- **`ff` / `fff`** in one horizontal blue-to-pink gradient; **`ll` / `la` / `cll`** colour folders blue, programs pink, the rest in the gradient (`yuki-ls`).
- All fish aliases and `fff` are in the repo; `install.sh` links every fish function. `warp` is no longer shipped.
- **Floating windows are 1280×800, centred** (new windows with *Open windows floating*, and `Super+Alt+Space`); Settings, mpv, VLC and swayimg keep their sizes.
- **Chromium always tiles**, tabs dragged out too; **links from other apps** open in a small floating Chromium window.
- `Super+Shift+Q` force quits; mpv and VLC float at two thirds of the screen; `Super+Alt+D` tiles again.
- Settings: one type scale, reset icons, a sidebar that follows the window width, accent-coloured switches, a Wallpaper header that no longer overlaps its filter, wallpaper switches that only work with a live wallpaper (and no longer vanish), no Network traffic graphs.
- Weather icons for every condition; the Dock's right-click menu in Liquid Glass; swayimg as the image viewer; Dolphin's *Open With* lists apps again; `yukishell sc` cleans snapper snapshots.
- Explanatory comments removed across the code.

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
