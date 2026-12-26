**YukiLock** is the lock screen. It has its own Quickshell config (`~/.config/quickshell/YukiLock`) and runs on its own. If YukiShell
crashes, your PC stays locked.

## Locking

- Press **`Super+L`**, or use *Lock Screen* in the logo menu, the Control Center or Spotlight.
- **Before sleep** it locks by itself. YukiShell sets this up with hypridle's `before_sleep_cmd` when Hyprland starts
  (`enable-sleep-lock.sh`). It keeps your other hypridle settings and makes a backup once.
- **Settings → Lock Screen → Lock Screen Now** if you only want a quick look.

It's fast. A YukiLock is always waiting in the background, using no CPU, so the lock shows up in about a third of a second with your
moving wallpaper already playing. After you unlock, a new one starts waiting. Very patient program.

Your password is checked by PAM with `/etc/pam.d/login`, the same file your system uses when you log in on the text console. You don't need
the `hyprlock` package.

## What you see

- A big **clock** and the **date**, in your language.
- **Now Playing** with the cover, buttons and progress. Click the cover to make it big (*artwork mode*). With *Album background* on, its
  colours fill the screen. Spotify songs can play their looping **Canvas** video there.
- **Notifications**, if you want them. You only see the app and the time, never the message, so nobody can read your chats over your
  shoulder.
- Your **picture** and your name from *Settings → Users & Groups*. If you set a *Nickname* there, you see that instead of your full name.

## Settings

*Settings → Lock Screen*:

| Setting | |
| --- | --- |
| Wallpaper | its own wallpaper, or *Use Desktop Wallpaper* |
| Now Playing position | where the player sits (above the password field by default, or under the clock); you can also drag it on the lock screen |
| Lock automatically | after this long without input; *Never* by default, waits while Keep Awake or Game Mode is on |
| Turn display off | the same, for the display: after 5 minutes by default, while Keep Awake is off; any key or mouse movement wakes it |
| Album background when the cover is enlarged | |
| Show notifications | |
| 24-hour clock | shared with the menu bar |
| Clock: Font, Weight, Style, Color | *Solid* takes a hint of the wallpaper; *Glass* is Liquid Glass |
| Date | show or hide |
| Preview | see your changes without locking |

## From scripts

```sh
sh ~/.config/quickshell/YukiLock/lock-via-ipc.sh     # what Super+L runs: starts YukiLock if needed, then locks
qs -c YukiLock ipc call lockscreen lock              # lock through a running instance
qs -c YukiLock ipc call lockscreen state             # ready | busy
YUKILOCK_PREVIEW=1 qs -c YukiLock                    # draw it in a window instead of locking (for tweaking)
```

If the lock screen ever dies while the PC is locked, Hyprland keeps it locked and the helper starts a new one.

## Please don't

- Don't use **hyprlock** next to it. One lock is enough.
- Don't delete `/etc/pam.d/login`. Without it YukiLock can't check your password. Not even if it's the right one.

See also: [[Notifications and Focus]] · [[Troubleshooting]]
