YukiShell sets still wallpapers with `awww` and animated (video) wallpapers with `mpvpaper`. Whatever is on the desktop also shows
through all the [[Liquid Glass]], video included, in sync.

## Picking a wallpaper

- **`Ctrl+Alt+W`** opens the quick wallpaper picker.
- **Settings → Wallpaper** has the full picker: search, an *Animated* filter, favourites, and your wallpaper folders.
- The **Wallpapers** button in the [[Control Center]] opens the picker too.
- With two monitors the picker has **Both**, **Left** and **Right** (with three or more, **All** and their names): a wallpaper for
  one monitor stays until you pick one for *Both*, which replaces it.

### Wallpaper folders

Add as many folders as you like in *Settings → Wallpaper → Wallpaper folders* (*Add Folder…*). New files show up by themselves
(needs `inotify-tools`; without it the folders are re-read now and then while a picker is open). *Remove* takes any folder off
the list, even the last one; with none left, the picker no longer falls back to `~/Pictures/Wallpapers`. Copies of the same video
in several folders share one set of encoded files.

## Animated wallpapers

Any video file works. It plays with hardware decoding (NVDEC on a PC with only an NVIDIA GPU) at the clip's own frame rate, up to 60 fps, and is smoothed up to your monitor's
refresh rate so it doesn't stutter on a 100 or 144 Hz screen.

- The **picture-frame button** in the menu bar pauses and resumes it (only shown while the wallpaper is a video).
- **Pause behind windows** (*Settings → Wallpaper*) stops the video while windows cover the desktop. Good on a laptop.
- **[[Game Mode|Game Mode and Performance]]** freezes it completely while you play.
- **Animated wallpaper in glass** (*Settings → Wallpaper*, also in *Menu Bar*) plays the video inside the glass. Off, the glass shows a
  still frame, which is lighter. Its **Full resolution** plays the video a second time at full size for sharper glass (it needs
  hardware video decoding).

Inside the glass, the video comes from one shared decoder (the YukiVideo plugin), not one per window. It catches up with the desktop
within a couple of seconds after it starts.

mpvpaper runs with mpv's scripts turned off, so the wallpaper never appears as a media player in the Now Playing widget.

## Light and dark pairs

Name two files `<name>-Light.<ext>` and `<name>-Dark.<ext>` in the same folder and the picker treats them as one wallpaper with an
**Appearance** setting:

| Appearance | |
| --- | --- |
| Light / Dark | always that one (Dark is the default) |
| Dynamic | light during the day, dark at night, and around sunrise and sunset it steps through blended images (about 75 minutes from light to dark), like macOS's time-of-day wallpapers |

## Lock screen wallpaper

The lock screen can have its own wallpaper: *Settings → Lock Screen → Wallpaper*, or *Use Desktop Wallpaper*. See [[Lock Screen]].

## From scripts

```sh
qs -c YukiShell ipc call wallpapers set ~/Pictures/Wallpapers/forest.png
qs -c YukiShell ipc call wallpapers open           # the picker; also toggle / close
qs -c YukiShell ipc call wallpapers appearance dynamic   # light | dark | dynamic
```

See also: [[Liquid Glass]] · [[Game Mode and Performance]]
