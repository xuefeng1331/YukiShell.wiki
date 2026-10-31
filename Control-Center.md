The Control Center holds quick switches and sliders. Open it with **`Super+A`** or the switches icon in the menu bar.

## Controls

| Control | What it does |
| --- | --- |
| **Wi-Fi** | on / off; the tile opens the network list. Greyed out ("No Wi-Fi adapter") without one. |
| **Bluetooth** | on / off and devices |
| **Airplane Mode** | turns every radio off (needs `rfkill`) |
| **Focus** | Do Not Disturb on / off, see [[Notifications and Focus]] |
| **Night Shift** | warmer colours (needs `hyprsunset`) |
| **Keep Awake** | stops the PC from sleeping or locking |
| **Dark Mode** | switches the shell between light and dark, and tells GTK / portal apps (`color-scheme`) to follow |
| **Game Mode** | see [[Game Mode and Performance]] |
| **Screen Recording** | start / stop recording the screen |
| **Now Playing** | the current song with controls, cover and visualizer |
| **Display** | brightness slider |
| **Sound** | volume slider |
| **Microphone** | input volume slider and mute |
| **Lock Screen**, **Screenshot**, **Color Picker**, **Wallpapers**, **System Settings** | one-click buttons |
| **Power Mode** | power-saver / balanced / performance (needs `power-profiles-daemon`) |

Hardware you don't have isn't offered.

## Rearranging it

Click **Edit Controls** at the bottom:

- **Drag** a control anywhere on the grid.
- **Drag its corner** to resize it. Most controls can be 1×1, 2×1, 4×1 or 2×2; sliders 2 to 4 cells wide; Now Playing 2×2 or 4×2.
- Add controls from the list, or remove them.

In *Settings → Control Center*:

| Setting | |
| --- | --- |
| Tile size | how tall each row is |
| Spacing | gap between controls |
| Highlight color | the colour a switched-on control turns |
| Tidy Up | packs the controls together without gaps |
| Reset Control Center | back to the default controls, sizes and looks |

## From scripts

```sh
qs -c YukiShell ipc call controlcenter toggle    # or open / close
```

See also: [[Menu Bar]] · [[Settings Reference]]
