The menu bar runs along the top of every monitor. Its menus, popovers and hover tiles are [[Liquid Glass]]; the text and icons on
the bar are always white.

## From left to right

| Part | What it does |
| --- | --- |
| **Logo menu** | *About This Linux*, *System Settings…*, *Sleep*, *Restart…*, *Shut Down…*, *Lock Screen*, *Log Out…* (the ones with … ask for a second click). The logo can be the Arch mark, an Apple logo or your own picture (*Settings → Menu Bar → Menu Bar logo*). |
| **Application menus** | the focused app's name (About, Hide, Quit, Force Quit), then *File*, *Edit*, *View*, *Window* and *Help*. The items fit the app: tabs and private windows for a browser, a new terminal for kitty, zoom and reload in *View*, moving the window between workspaces and monitors in *Window*, screenshots and the colour picker in *File*, clipboard history and emoji in *Edit*, the Hyprland keybinds in *Help*. Each item shows its shortcut. With no window focused the name reads *Desktop*. |
| **Workspace switcher** | the workspaces in use, numbered in Chinese numerals (一 二 三 … 十). Neighbouring busy workspaces share one glass pill. Click to switch, scroll to step through them. |
| **Live wallpaper button** | pauses / plays an animated wallpaper; only shown while the wallpaper is a video. |
| **Privacy indicators** | a dot while an app uses the microphone, a camera or screen sharing; it goes away as soon as it stops. |
| **System tray** | icons of tray apps (Discord, Steam, …). Click an icon for its menu. |
| **Keyboard layout** | the current layout; click for the list, scroll over it to cycle. |
| **Volume** | slider, output and input devices, and per-app volume for anything playing. Scroll over the icon to change the volume. |
| **Bluetooth** | devices and a toggle. Hidden when there's no Bluetooth adapter. |
| **Wi-Fi and network** | networks to join, or *Network Settings…* on a wired-only PC. |
| **Spotlight** | the magnifier opens [[Spotlight]]. |
| **Control Center** | opens the [[Control Center]]. |
| **Notifications** | opens Notification Center (see [[Notifications and Focus]]). |
| **Clock** | click it for the **calendar**, which grows out of the clock like the Wi-Fi menu. |

Every part except the clock can be switched off in *Settings → Menu Bar → Top Bar Widgets*.

## Clock and calendar

In *Settings → Menu Bar*:

- **24-hour clock** (shared with the lock screen), **Show date**, **Show seconds**
- **Week starts on Monday** (calendar and Calendar widget)
- **Battery percentage** on laptops

## Size and look

| Setting | What it does |
| --- | --- |
| Menu Bar style | Liquid Glass bar, or a plain bar |
| Menu Bar size | scales the bar, its menus and the Control Center together |
| Automatic scaling | shrinks the interface on screens smaller than 1920×1080 |
| UI scale | your own multiplier on top of automatic scaling |
| Bar background | a blurred background strip (needs the Hyprland layer rule `blur` on `yukibarbg`, which the rice sets) |
| Real-time glass / Animated wallpaper in glass | see [[Liquid Glass]] |

## Popover behaviour

- Popovers open from the icon you clicked: the glass shape springs out of it, sharpens, then the content fades up.
- Clicking another bar item switches popovers directly; clicking outside or pressing `Esc` closes them.
- Hovering the bar shows a soft glass tile under the item under the pointer.

See also: [[Settings Reference]] · [[Keybindings]]
