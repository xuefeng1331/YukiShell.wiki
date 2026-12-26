Almost everything is in **System Settings**. Open it with `Super+Z`, the logo menu, or the gear in the Dock. Changes work right away. Pages
for things your PC doesn't have (Wi-Fi, Bluetooth, Trackpad, Battery) are hidden or grey.

You can open a page from a terminal: `qs -c YukiShell ipc call settings pane displays`. The name to use is next to each page below.

## Network

| Pane | What's in it |
| --- | --- |
| **Wi-Fi** `wifi` | networks, known networks, *Scan Again* |
| **Bluetooth** `bluetooth` | your devices, pairing (*Put the device in pairing mode, then scan again*) |
| **Network** `network` | link speed, time connected, live download / upload with a 60-second graph, IP, subnet mask, router, DNS, DHCP lease, IPv6, MAC, adapter and driver, other connections (e.g. Tailscale), an optional public IP lookup, *Copy All Details*, *Edit Connections…* |

## System

| Pane | What's in it |
| --- | --- |
| **General** `general` | language (see [[Languages]]); show the Dock and the Menu Bar; **Settings File**: *Export…*, *Import…* and *Undo Import* |
| **Appearance** `appearance` | accent colour, *Tint the interface*, font, Dock style, Blur, Liquid strength, Real-time glass. See [[Liquid Glass]]. |
| **Wallpaper** `wallpaper` | wallpaper folders, the picker, *Pause behind windows*, *Animated wallpaper in glass* and its *Full resolution*, light/dark appearance. See [[Wallpapers]]. |
| **Displays** `displays` | brightness, Night Shift and its colour temperature, main display (the Dock, widgets, desktop icons and lock screen controls), **resolution** and **refresh rate** |
| **Storage** `storage` | how full your disks are, and *Clean Up* buttons for the Trash, old package versions (the two newest stay), AUR downloads and builds, thumbnails and converted wallpaper videos. Each one needs a second click. |
| **Accessibility** `accessibility` | *Reduce motion*, *Reduce transparency*, *Zoom* up to 4× |
| **Power** (or **Battery**) `battery` | battery level, energy mode, CPU model / governor / clock / load / temperature, GPU load / temperature / memory / power draw (NVIDIA), uptime, Keep Awake, Game Mode, Sleep / Restart / Shut Down (click twice) |

**About the resolution:** if you choose a new one and don't press **Keep**, the old one comes back after 15 seconds. So if your screen
goes black, just wait. The ones you keep are saved in `~/.config/hypr-yukishell/yukishell/monitor-modes.tsv` and used at every start.

## Desktop

| Pane | What's in it |
| --- | --- |
| **Desktop & Dock** `dock` | Dock size, magnification, icon tint, spacing, distance from the edge, corner radius; auto-hide mode and delay, *Show Dock on*, labels, folders in the Dock, window previews, live window capture, indicators, bouncing; the window switcher style; **Windows**: border thickness (in your accent colour), *Open windows floating*, window buttons *On every window*, and **Stage Manager**; **Hot Corners**: what each screen corner opens, and *Activate by* *Hover* or *Click*; *Click the wallpaper to show the desktop*. See [[Dock]]. |
| **Menu Bar** `menubar` | bar style and size, auto-hide, the **System Monitor**, automatic scaling, UI scale, logo, bar background, clock options, real-time glass, which items show, and the **workspace numbers** (Han, Japanese, Korean, Roman, Numbers or Match the language). See [[Menu Bar]]. |
| **Control Center** `controlcenter` | tile size, spacing, highlight colour, controls, *Tidy Up*, *Reset*. See [[Control Center]]. |
| **Widgets** `widgets` | edit mode, the Widget Gallery, widget size, the music widget and its visualizer, adding / removing widgets, weather unit and location. See [[Widgets]]. |

## Notifications and sound

| Pane | What's in it |
| --- | --- |
| **Notifications** `notifications` | banners, duration, sound, screenshot notifications, lock screen, per-app, test, clear. See [[Notifications and Focus]]. |
| **Sound** `sound` | UI sound effects, alert sound and volume, output device and volume, per-app volume, input device and volume, mute microphone |
| **Focus** `focus` | Do Not Disturb, schedule, fullscreen, urgent notifications |

## You

| Pane | What's in it |
| --- | --- |
| **Lock Screen** `lockscreen` | wallpaper, Now Playing, notifications, clock font / weight / style / colour, date, preview, *Lock Screen Now*. See [[Lock Screen]]. |
| **Users & Groups** `users` | full name (you can change it), nickname (shown on the lock and login screens), *Password prompts in YukiShell*, account name, home folder, and your picture (cropped here, used on the lock screen) |

## Input

| Pane | What's in it |
| --- | --- |
| **Keyboard** `keyboard` | key repeat rate and delay, layout, **Keyboard Shortcuts** (see [[Keybindings]]) |
| **Mouse** `mouse` | tracking speed, natural scrolling, **mouse acceleration** on / off |
| **Cursor** `cursor` | cursor theme (with previews), *Add Cursor Theme…*, size, hide while typing, hide when idle, focus follows the mouse, jump to the focused window, magnifier |
| **Trackpad** `trackpad` | tap to click, natural scrolling, ignore while typing, scrolling speed |

**Cursor themes:** *Add Cursor Theme…* takes a folder with a Linux cursor theme. It also takes a **Windows cursor pack** (`.cur` / `.ani`
files with an `install.inf`) and turns it into a Linux theme in several sizes, animations too. So yes, your anime cursor from 2012 works.
Themes you add go to `~/.local/share/icons`. GTK, Qt/KDE and X apps use the same cursor.

## Other

| Pane | What's in it |
| --- | --- |
| **Applications** `apps` | apps kept in the Dock, *Choose App…*, *Custom App…*; **Open at Login**: the apps that start with your PC |
| **About** `about` | version, credits, source code link |

See also: [[Configuration Files]] for where all of this is saved.
