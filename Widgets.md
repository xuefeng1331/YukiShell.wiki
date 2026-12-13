Desktop widgets sit on the wallpaper, under your windows. They're drawn in [[Liquid Glass]] that bends the wallpaper (and an
animated wallpaper plays inside them).

A fresh install starts with **Now Playing** (2×2) in the top-left corner and a large **Weather** (2×2) in the top-right.

## The widgets

| Widget | Shows |
| --- | --- |
| **Weather** | the current weather, hourly forecast and the week ahead (from [Open-Meteo](https://open-meteo.com)) |
| **Calendar** | today, this week or this month |
| **Clock** | digital, flip-style, analog or a sweeping seconds bar, depending on the shape |
| **Now Playing** | the song playing in any MPRIS player, with cover, controls, progress and a visualizer |
| **Image** | your own picture (you choose the file) |

## Adding, moving and resizing

*Settings → Widgets*:

- **Add a Widget** picks the widget and its look (*Liquid Glass*, *Normal*, *Light* or *Dark*); it appears on the desktop.
- **On Your Desktop** lists them, with *Remove* and *Remove All*.
- **Arrange widgets** (*Edit on Desktop*) starts edit mode:
  - **drag** a widget to move it; it snaps to the grid,
  - **drag its corner** to resize it in grid cells, from **1×1 up to 4×4**. It turns red where it would overlap another widget or run off
    the screen, and springs back if you let go there.
- **Widget size** makes every widget's grid cells smaller or larger.

### Every shape has its own design

A widget isn't just scaled up. Tall cards (one column), strips (4×1) and wide "hero" cards (four columns, two or more rows) each lay
the information out differently:

| Widget | Tall | Strip (4×1) | Hero (4×2 and up) |
| --- | --- | --- | --- |
| **Now Playing** | portrait card | one-line player | big cover with a "Now Playing" column |
| **Weather** | hourly list | the week with temperature range bars | big "now" panel with hours and days |
| **Calendar** | this week as a list | a two-week row | today next to this month and the next |
| **Clock** | flip-style tiles | a sweeping seconds bar | an analog face beside the digital time |

## The Now Playing widget

It follows the player you're using (Spotify, a browser, mpv, …). The animated wallpaper is never treated as a player.

- **Long titles** hold still for 7.5 s, roll to their end, rest there for 3.3 s, then start over (only while playing).
- **Paused**: the cover, title and controls stay while the player is still open.
- **Nothing open**: it shows *No Music Playing* with a plain note.
- **mpv** needs the `mpv-mpris` plugin to show up (mpv has no MPRIS support of its own).

Settings in *Settings → Widgets → Music Widget*:

| Setting | |
| --- | --- |
| Cover glow | the album art lights the card in its own colours |
| Living artwork | the cover settles back when paused and springs forward when the music starts (off with Reduce Motion) |
| Progress bar | Slim or Bold |
| Audio visualizer | bars that move with the music, needs `cava`. **Placement**: *Ambient* (a glow along the bottom) or *Strip* (behind the controls). **Color**: white (the default), the album art's colour, or your accent colour. **Height**, **Columns** (up to 128) and **Bar width**. It freezes while the song is paused. |
| Also in the Control Center | the visualizer next to the cover in the Control Center's Now Playing tile |

## Weather

*Settings → Widgets → Weather*:

- **Temperature unit**: °C or °F.
- **Location**: *Automatic* finds you from your IP address; or type a **City** (e.g. *London*).

The last forecast is kept in `~/.cache/yukishell/weather.json`, so the widget shows it right away after a restart and refreshes in the
background.

## From scripts

```sh
qs -c YukiShell ipc call widgets edit true             # start / stop edit mode
qs -c YukiShell ipc call widgets add clock liquid small
qs -c YukiShell ipc call widgets span 0 4 2            # make widget 0 (the first one placed) cover 4 × 2 cells
qs -c YukiShell ipc call widgets move 0 40 60          # move it to the free spot nearest x 40, y 60
qs -c YukiShell ipc call widgets remove 2
qs -c YukiShell ipc call widgets refresh
```

`add` takes a type (`weather`, `calendar`, `clock`, `player`), a style (`liquid`, `normal`, `light`, `dark`) and a size (`small`,
`medium`, `large`).

See also: [[Wallpapers]] · [[Commands and IPC]]
