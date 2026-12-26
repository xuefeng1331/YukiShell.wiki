Widgets sit on your wallpaper, under your windows. They're made of [[Liquid Glass]], so they bend the wallpaper behind them. If it's a
moving one, it moves in there too.

On a new install you get **Now Playing** (2×2) at the top left and a big **Weather** (2×2) at the top right.

## The widgets

| Widget | Shows |
| --- | --- |
| **Weather** | the current weather, hourly forecast and the week ahead (from [Open-Meteo](https://open-meteo.com)) |
| **Calendar** | today, this week or this month |
| **Clock** | digital, flip-style, analog or a sweeping seconds bar, depending on the shape |
| **Now Playing** | the song playing in any MPRIS player, with cover, controls, progress and a visualizer |
| **Image** | your own picture (you choose the file) |
| **Photos** | pictures from your `Pictures` folder |
| **Notes** | a note you can type in, right on the desktop. It's saved in `~/.config/hypr-yukishell/yukiwidgets/notes.md`. |
| **Reminders** | a list you can tick off, saved in `reminders.md` in the same folder |
| **Alarms** | your alarms from the Clock |
| **Batteries** | your laptop, mouse, headphones and whatever else tells your PC its battery level |
| **Stocks** | Apple, NVIDIA, the S&P 500 and Bitcoin, from Yahoo Finance. Looking at it doesn't make it go up. I'm sorry. |

## Adding, moving and resizing

Right-click the desktop and choose *Edit Widgets…*. The **Widget Gallery** opens. Pick a widget, look at the live preview, choose a size and
a look, and add it. While it's open you can also drag the widgets around.

In *Settings → Widgets*:

- **Add a Widget** opens the same gallery.
- **On Your Desktop** lists the ones you have, with *Remove* and *Remove All*.
- **Arrange widgets** (*Edit on Desktop*) lets you move them:
  - **drag** a widget and it snaps to the grid,
  - **drag its corner** to resize it, from **1×1 up to 4×4**. If it turns red, it doesn't fit there. Let go and it jumps back.
- **Widget size** makes all of them smaller or bigger.

### Different shapes, different layouts

A bigger widget is not just the small one with a zoom. The layout changes with the shape:

| Widget | Tall | Strip (4×1) | Hero (4×2 and up) |
| --- | --- | --- | --- |
| **Now Playing** | portrait card | one-line player | big cover with a "Now Playing" column |
| **Weather** | hourly list | the week with temperature range bars | big "now" panel with hours and days |
| **Calendar** | this week as a list | a two-week row | today next to this month and the next |
| **Clock** | flip-style tiles | a sweeping seconds bar | an analog face beside the digital time |

## The Now Playing widget

It follows the player you're using (Spotify, a browser, mpv, …). Your moving wallpaper doesn't count as a player.

- **Long titles** wait 7.5 s, roll to the end, wait 3.3 s, then start again. Only while the song is playing.
- **Paused**: the cover, title and buttons stay as long as the player is open.
- **Nothing open**: it says *No Music Playing* and shows a note. A bit sad, really. Put something on.
- **mpv** only shows up if you install `mpv-mpris`.

The settings are in *Settings → Widgets → Music Widget*:

| Setting | |
| --- | --- |
| Cover glow | the album art lights the card in its own colours |
| Living artwork | the cover settles back when paused and springs forward when the music starts (off with Reduce Motion) |
| Progress bar | Slim or Bold |
| Audio visualizer | bars that move with the music, needs `cava`. **Placement**: *Ambient* (a glow along the bottom) or *Strip* (behind the controls). **Color**: white (the default), the album art's colour, or your accent colour. **Height**, **Columns** (up to 128) and **Bar width**. It freezes while the song is paused. |
| Also in the Control Center | the visualizer next to the cover in the Control Center's Now Playing tile |

## Weather

In *Settings → Widgets → Weather*:

- **Temperature unit**: °C or °F.
- **Location**: *Automatic* guesses it from your IP address. You can also type a **City** (like *London*).

The last forecast is saved in `~/.cache/yukishell/weather.json`. So after a restart you see the weather right away, and it updates in the
background.

## From scripts

```sh
qs -c YukiShell ipc call widgets gallery               # open the Widget Gallery
qs -c YukiShell ipc call widgets edit true             # start / stop edit mode
qs -c YukiShell ipc call widgets add clock liquid small
qs -c YukiShell ipc call widgets span 0 4 2            # make widget 0 (the first one placed) cover 4 × 2 cells
qs -c YukiShell ipc call widgets move 0 40 60          # move it to the free spot nearest x 40, y 60
qs -c YukiShell ipc call widgets remove 2
qs -c YukiShell ipc call widgets refresh
```

`add` wants a type (`weather`, `calendar`, `clock`, `player`, `image`, `photos`, `notes`, `reminders`, `alarms`, `batteries`, `stocks`), a
style (`liquid`, `normal`, `light`, `dark`) and a size (`small`, `medium`, `large`).

See also: [[Wallpapers]] · [[Commands and IPC]]
