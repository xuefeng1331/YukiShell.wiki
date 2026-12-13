**YukiLock** is the lock screen. It's a separate Quickshell config (`~/.config/quickshell/YukiLock`) and runs as its own process, so
a YukiShell crash can never take the lock down with it.

## Locking

- **`Super+L`**, *Lock Screen* in the logo menu, the Control Center or Spotlight.
- **Before sleep**: hypridle's `before_sleep_cmd` locks the session first. YukiShell sets this up when Hyprland starts
  (`enable-sleep-lock.sh`, which keeps your other hypridle settings and makes a backup once).
- **Settings → Lock Screen → Lock Screen Now** for a quick look.

Locking is instant: a warmed-up YukiLock waits in the background (idle, no CPU), so the lock appears in about a third of a second
with the animated wallpaper already playing. After you unlock, it starts a fresh one for next time.

Your password is checked through PAM with `/etc/pam.d/hyprlock`, the same stack hyprlock uses, so keep the `hyprlock` package
installed even though you don't run hyprlock itself.

## What's on it

- A big **clock** and the **date**, in your language.
- **Now Playing** with the album cover, controls and progress. Tap the cover to enlarge it (*artwork mode*); with *Album background*
  on, the cover's colours fill the screen. Spotify tracks can play their looping **Canvas** video there.
- **Notifications** (optional), showing only the app and the time, never the message.
- Your **picture** and name from *Settings → Users & Groups*: the *Nickname* there when you set one, otherwise your full name.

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

If the lock screen ever dies while locked, Hyprland keeps the session locked and the helper starts a new one that takes over.

## Don't

- Don't run **hyprlock** as your locker alongside it. Keep the package for its PAM file only.
- Don't remove `/etc/pam.d/hyprlock`: without it nothing can unlock.

See also: [[Notifications and Focus]] · [[Troubleshooting]]
