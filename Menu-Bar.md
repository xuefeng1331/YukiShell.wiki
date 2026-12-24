The menu bar runs along the top of every monitor. Its menus, popovers and hover tiles are [[Liquid Glass]]; the text and icons on
the bar and in its menus are always white, whatever is behind them.

## From left to right

| Part | What it does |
| --- | --- |
| **Logo menu** | *About This Linux*, *System Settings…*, *Sleep*, *Restart…*, *Shut Down…*, *Lock Screen*, *Log Out…* (the ones with … ask for a second click). The logo can be the Arch mark, an Apple logo or your own picture (*Settings → Menu Bar → Menu Bar logo*). |
| **Application menus** | the focused app's name (About, Hide, Quit, Force Quit), then *File*, *Edit*, *View*, *Window* and *Help*. The items fit the app: tabs and private windows for a browser, a new terminal for kitty, zoom and reload in *View*, moving the window between workspaces and monitors in *Window*, screenshots and the colour picker in *File*, clipboard history and emoji in *Edit*, the Hyprland keybinds in *Help*. Each item shows its shortcut. With no window focused the name reads *Desktop*. |
| **Workspace switcher** | the workspaces in use, numbered in Han characters (一 二 三 … 十) by default; see [Workspace numbers](#workspace-numbers). Neighbouring busy workspaces share one glass pill. Click to switch, scroll to step through them (one workspace per wheel notch or touchpad swipe). |
| **Live wallpaper button** | pauses / plays an animated wallpaper; only shown while the wallpaper is a video. |
| **Privacy indicators** | a dot while an app uses the microphone, a camera or screen sharing; it goes away as soon as it stops. |
| **System tray** | icons of tray apps (Discord, Steam, …). Click an icon for its menu. Icons fade in and out as their apps start and quit. |
| **Keyboard layout** | the current layout (only with two or more layouts); click for the list, scroll over it to cycle. |
| **Input method** | fcitx5's tray item, drawn in the bar's white: a keyboard while you type plain letters, **VI** for Vietnamese, **拼** for Pinyin (あ, 한, 中 … for other input methods). It follows `Ctrl+Space` right away. Click to switch, right-click for fcitx's menu. |
| **Volume** | slider, output and input devices, and per-app volume for anything playing. Scroll over the icon to change the volume. |
| **Phone** | only while a phone is plugged in and set to *File transfer*: *Import Photos* copies the new pictures and videos from its camera folder to `Pictures/<phone name>` (fixing broken dates and wrong extensions), *Show in Files* opens it. |
| **AirPods** | battery for each bud and the case, Noise Control and Conversation Awareness. Needs [LibrePods](https://github.com/librepods-org/librepods) running. |
| **Bluetooth** | devices and a toggle. Hidden when there's no Bluetooth adapter. |
| **Wi-Fi and network** | networks to join, or *Network Settings…* on a wired-only PC. |
| **Spotlight** | the magnifier opens [[Spotlight]]. |
| **Control Center** | opens the [[Control Center]]. |
| **Notifications** | opens Notification Center (see [[Notifications and Focus]]). |
| **Clock** | click it for the **calendar**, which grows out of the clock like the Wi-Fi menu. |

On the right the order is fixed: other apps' tray icons, live wallpaper, input method, keyboard layout, volume, phone, AirPods,
Bluetooth, Wi-Fi, battery, notifications, Spotlight, Control Center, clock. Tray icons come and go at the left end, so nothing else moves.

Every part except the clock and the phone can be switched off in *Settings → Menu Bar → Top Bar Widgets*.

## Workspace numbers

*Settings → Menu Bar → Top Bar Widgets → Workspace numbers* chooses how the workspaces are written:

| Style | 1, 2, 3 … 10, 11 |
| --- | --- |
| **Han** (default) | 一 二 三 … 十, 十一 |
| **Japanese** | イチ ニ サン … ジュウ, ジュウイチ |
| **Korean** | 일 이 삼 … 십, 십일 |
| **Roman** | I II III … X, XI |
| **Numbers** | 1 2 3 … 10, 11 |
| **Match the language** | follows the interface language: Chinese → Han, Japanese → Japanese, Korean → Korean, any other → Numbers |

Cells grow to fit longer labels such as ジュウキュウ or XVIII. Only the label changes; the workspaces themselves are still 1, 2, 3 for
Hyprland and your shortcuts.

## Clock and calendar

In *Settings → Menu Bar*:

- **24-hour clock** (shared with the lock screen), **Show date**, **Show seconds**
- **First day of the week**, Sunday to Saturday (every calendar, the Calendar widget included)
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
