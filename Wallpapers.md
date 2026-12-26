Normal wallpapers use `awww`, moving ones (videos) use `mpvpaper`. You can see your wallpaper through all the [[Liquid Glass]] too, and
videos play in there in sync with the desktop.

## Choosing a wallpaper

- **`Ctrl+Alt+W`** opens the quick picker.
- **Settings → Wallpaper** has the big one, with search, an *Animated* filter, favourites and your folders.
- The **Wallpapers** button in the [[Control Center]] opens the picker too.
- With two monitors you get **Both**, **Left** and **Right**. With three or more you get **All** and their names. A wallpaper you set on
  one monitor stays there until you choose one for *Both*.

### Folders

Add as many folders as you want in *Settings → Wallpaper → Wallpaper folders* (*Add Folder…*). New files show up by themselves if you
have `inotify-tools`. Without it, the folders are checked now and then while a picker is open.

*Remove* takes a folder off the list, even the last one (then the picker is just empty). If you have the same video in more than one folder, it's only encoded once.

## Moving wallpapers

Any video file works. It uses your GPU to decode it (NVDEC if you only have an NVIDIA GPU). It plays at its own frame rate, up to 60 fps,
and gets smoothed to match your monitor, so it doesn't stutter at 100 or 144 Hz.

- The **picture frame button** in the menu bar pauses it. You only see the button when your wallpaper is a video.
- **Pause behind windows** (*Settings → Wallpaper*) stops the video when windows cover the desktop. Turn this on if you have a laptop
  and like having battery.
- **[[Game Mode|Game Mode and Performance]]** freezes it while you play.
- **Animated wallpaper in glass** (*Settings → Wallpaper*, also in *Menu Bar*) plays the video inside the glass. If it's off, the glass
  shows one still frame, which is lighter. Under it there is **Full resolution**. That plays the video a second time at full size for
  sharper glass, and it needs hardware video decoding.

All the glass shares one video decoder (the YukiVideo plugin). After it starts, it needs a few seconds to catch up with the desktop.

mpvpaper runs without mpv's scripts, so your wallpaper won't show up as a song in Now Playing.

## Light and dark pairs

Put two files called `<name>-Light.<ext>` and `<name>-Dark.<ext>` in the same folder. The picker shows them as one wallpaper with an
**Appearance** setting:

| Appearance | |
| --- | --- |
| Light / Dark | always that one (Dark is the default) |
| Dynamic | light in the day, dark at night. Around sunrise and sunset it slowly mixes from one to the other (about 75 minutes), like on a Mac |

## Lock screen wallpaper

The lock screen can have its own: *Settings → Lock Screen → Wallpaper*. Or use *Use Desktop Wallpaper*. See [[Lock Screen]].

## From scripts

```sh
qs -c YukiShell ipc call wallpapers set ~/Pictures/Wallpapers/forest.png
qs -c YukiShell ipc call wallpapers open           # the picker; also toggle / close
qs -c YukiShell ipc call wallpapers appearance dynamic   # light | dark | dynamic
```

See also: [[Liquid Glass]] · [[Game Mode and Performance]]
