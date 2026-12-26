The menu bar is at the top of every monitor. Its menus are [[Liquid Glass]]. The text and icons are always white, whatever is behind them.

## From left to right

| Part | What it does |
| --- | --- |
| **Logo menu** | *About This Linux*, *System Settings…*, *Sleep*, *Restart…*, *Shut Down…*, *Lock Screen*, *Log Out…*. The ones with … need a second click. The logo can be the Arch one, an Apple one or your own picture (*Settings → Menu Bar → Menu Bar logo*). |
| **App menus** | the name of the app you're using (About, Hide, Quit, Force Quit), then *File*, *Edit*, *View*, *Window* and *Help*. What's inside depends on the app. A browser gets tabs and private windows, kitty gets a new terminal. *View* has zoom and reload, *Window* moves the window to other workspaces and monitors, *File* has screenshots and the colour picker, *Edit* has the clipboard history and emoji, *Help* has the Hyprland keybinds. Every item shows its shortcut. If no window is focused, the name is *Desktop*. |
| **Workspaces** | the ones you're using, with Han numbers (一 二 三 … 十) unless you [change that](#workspace-numbers). Busy ones next to each other share one glass pill. Click to switch, or scroll (one workspace per notch or swipe). |
| **Live wallpaper button** | pauses and plays a moving wallpaper. You only see it when the wallpaper is a video. |
| **Privacy dot** | shows up when an app uses your microphone, your camera or shares your screen. It goes away when the app stops. |
| **Running now** | the time in red while you record the screen, in orange for a timer or stopwatch. Click the recording to stop it, or the others to open the Clock. |
| **System tray** | the icons of Discord, Steam and so on. Click one for its menu. Too many? *Fold other apps' icons behind an arrow* hides them until you click it. |
| **System monitor** | processor, memory, temperature and network speed. Off until you pick some in *Settings → Menu Bar → System Monitor*. |
| **Keyboard layout** | only if you have two or more. Click for the list, or scroll over it. |
| **Input method** | the fcitx5 icon. A keyboard means plain letters, **VI** is Vietnamese, **拼** is Pinyin (あ, 한, 中 … for others). It changes as soon as you press `Ctrl+Space`. Click to switch, right-click for fcitx's menu. |
| **Volume** | a slider, your outputs and inputs, and the volume of each app that plays something. You can also scroll over the icon. |
| **Phone** | only when a phone is plugged in and set to *File transfer*. *Import Photos* copies the new pictures and videos from its camera folder to `Pictures/<phone name>`, and fixes broken dates and wrong file endings. *Show in Files* opens the folder. |
| **AirPods** | the battery of each bud and the case, Noise Control and Conversation Awareness. You need [LibrePods](https://github.com/librepods-org/librepods) running. |
| **Bluetooth** | your devices and an on/off switch. No Bluetooth adapter, no icon. |
| **Wi-Fi and network** | networks you can join, *Forget* for the saved ones (click twice), or *Network Settings…* if your PC only has a cable. |
| **Spotlight** | the magnifier, opens [[Spotlight]]. |
| **Control Center** | opens the [[Control Center]]. |
| **Notifications** | opens Notification Center (see [[Notifications and Focus]]). |
| **Clock** | click it for the **calendar**. |

The right side always has the same order: what's running now, system monitor, tray icons, live wallpaper, input method, keyboard layout,
volume, phone, AirPods, Bluetooth, Wi-Fi, battery, notifications, Spotlight, Control Center, clock. The things that come and go are at the
left end, so the rest never moves away from your pointer.

You can turn off every part except the clock and the phone in *Settings → Menu Bar → Top Bar Widgets*.

## Workspace numbers

*Settings → Menu Bar → Top Bar Widgets → Workspace numbers*:

| Style | 1, 2, 3 … 10, 11 |
| --- | --- |
| **Han** (default) | 一 二 三 … 十, 十一 |
| **Japanese** | イチ ニ サン … ジュウ, ジュウイチ |
| **Korean** | 일 이 삼 … 십, 십일 |
| **Roman** | I II III … X, XI |
| **Numbers** | 1 2 3 … 10, 11 |
| **Match the language** | follows the interface language: Chinese → Han, Japanese → Japanese, Korean → Korean, any other → Numbers |

Long ones like ジュウキュウ or XVIII get more space. Only the text changes. For Hyprland and your shortcuts it's still 1, 2, 3.

## Clock and calendar

In *Settings → Menu Bar*:

- **24-hour clock** (the lock screen uses it too), **Show date**, **Show seconds**
- **Flash the time separators**: the `:` blinks, like on an old alarm clock
- **First day of the week**, from Sunday to Saturday. All calendars use it, the Calendar widget too.
- **Battery percentage** on laptops

## Size and look

| Setting | What it does |
| --- | --- |
| Menu Bar style | Liquid Glass bar, or a plain bar |
| Hide the menu bar automatically | the bar goes away until you push the pointer to the top edge |
| Menu Bar size | scales the bar, its menus and the Control Center together |
| Automatic scaling | shrinks the interface on screens smaller than 1920×1080 |
| UI scale | your own multiplier on top of automatic scaling |
| Bar background | a blurred background strip (needs the Hyprland layer rule `blur` on `yukibarbg`, which the rice sets) |
| Real-time glass / Animated wallpaper in glass | see [[Liquid Glass]] |

## How the menus behave

- They grow out of the icon you clicked, and then the content fades in.
- Click another icon and it goes straight to that menu. Click outside or press `Esc` to close it.
- When you point at something in the bar, a soft piece of glass shows up behind it.

See also: [[Settings Reference]] · [[Keybindings]]
