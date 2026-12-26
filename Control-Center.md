The Control Center has your quick switches and sliders. Open it with **`Super+A`** or the switches icon in the menu bar.

## What's in it

| Control | What it does |
| --- | --- |
| **Wi-Fi** | on / off; the tile opens the network list. Greyed out ("No Wi-Fi adapter") without one. |
| **Bluetooth** | on / off and devices |
| **Airplane Mode** | turns every radio off (needs `rfkill`) |
| **Focus** | Do Not Disturb on / off, see [[Notifications and Focus]] |
| **Night Shift** | warmer colours (needs `hyprsunset`) |
| **Keep Awake** | stops the PC from sleeping or locking; on in a new install |
| **Game Mode** | see [[Game Mode and Performance]] |
| **Screen Recording** | start / stop recording the screen |
| **Now Playing** | the current song with controls, cover and visualizer |
| **Display** | brightness slider |
| **Sound** | volume slider; click the speaker icon to mute |
| **Microphone** | input volume slider; click the microphone icon to mute |
| **Lock Screen**, **Screenshot**, **Color Picker**, **Wallpapers**, **System Settings** | one-click buttons |
| **Power Mode** | power-saver / balanced / performance (needs `power-profiles-daemon`) |

If your PC has no Wi-Fi or Bluetooth, you don't get those controls (Airplane Mode needs at least one of them). They're not in the
*Add Controls* list, and in *Settings → Control Center* they're grey (*Not available on this computer*). Plug the hardware in and they
come back.

## Moving things around

Click **Edit Controls** at the bottom:

- **Drag** a control to any place on the grid.
- **Drag its corner** to resize it. Most can be 1×1, 2×1, 4×1 or 2×2. Sliders are 2 to 4 cells wide. Now Playing is 2×2 or 4×2.
- Add controls from the list, or remove the ones you don't use.
- **Save** keeps it. **Cancel** (or closing the Control Center) puts everything back, so go wild.

In *Settings → Control Center*:

| Setting | |
| --- | --- |
| Tile size | how tall each row is |
| Spacing | gap between controls |
| Highlight color | the colour a switched-on control turns (sliders use the accent color) |
| Tidy Up | packs the controls together without gaps |
| Reset Control Center | back to the default controls, sizes and looks |

## From scripts

```sh
qs -c YukiShell ipc call controlcenter toggle    # or open / close
```

See also: [[Menu Bar]] · [[Settings Reference]]
