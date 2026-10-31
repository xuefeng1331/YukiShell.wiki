## Game Mode

Game Mode frees the GPU and CPU for games and puts everything back afterwards.

**Turn it on** with `Super+G`, the **Game Mode** tile in the [[Control Center]], or automatically for fullscreen games
(*Settings → Power → Game Mode → Turn on automatically for fullscreen games*).

While it's on:

- Hyprland's **blur, shadows and animations** are turned off (your exact settings are saved first).
- The **animated wallpaper is frozen** (mpvpaper is paused at the process level, so nothing is decoded).
- The **power profile** switches to *performance* (needs `power-profiles-daemon`).
- YukiShell's [[Liquid Glass]] drops to a plain blur and stops its live window captures.

Turning it off restores exactly what was saved. It's safe to toggle quickly; the last request always wins, so the wallpaper is never
left frozen.

```sh
qs -c YukiShell ipc call gaming toggle      # or on / off
~/.config/hypr-yukishell/scripts/yukishell-gaming.sh status
```

## How much does YukiShell use?

```sh
yukishell stats
```

lists every YukiShell process (the shell, the waiting lock screen, the wallpaper player) and the helpers it started, with **CPU**,
**RAM**, **GPU load** and **video memory** for each. The shell's CPU is split into rendering, QML and video decoding. It also lists the
programs it starts in the background, cache sizes, and any helpers an earlier session left behind.

| Option | |
| --- | --- |
| `-i 5` | sample for 5 seconds instead of 2 (steadier numbers) |
| `-w` | keep refreshing (`Ctrl+C` to stop) |
| `--json` | the same as JSON, for scripts |

CPU is "% of one CPU thread", like `top`. RAM is PSS: shared libraries are split between the processes that share them, so the numbers
add up. GPU numbers come from `nvidia-smi` on NVIDIA and from the kernel's per-process DRM statistics on AMD / Intel.

## Making it lighter

Try these in order and stop when it's fast enough:

1. **Press `Super+G`.** If everything is fast in Game Mode, the effects are the cost.
2. **Use a still wallpaper**, or turn on *Settings → Wallpaper → Pause behind windows*. An animated wallpaper costs the most.
3. **Turn off *Animated wallpaper in glass*** (*Settings → Wallpaper*): the glass shows a still frame.
4. **Turn off *Real-time glass*** (*Settings → Appearance*): windows no longer show through live.
5. **Set *Dock style* to Normal Blur.**
6. **Older GPU?** Put these in `~/.config/hypr-yukishell/env`, one at a time, then `yuki-restart`:

   ```sh
   export QSG_RHI_BACKEND=opengl        # use OpenGL, not Vulkan
   export QSG_RENDER_LOOP=basic         # simpler render loop
   export QT_QUICK_BACKEND=software     # last resort: software drawing, no Liquid Glass
   ```

Make sure the **YukiVideo** plugin is built (`tools/build-plugins`; run it again after a Qt update). Without it, every glass panel decodes
the animated wallpaper on its own.

See also: [[Liquid Glass]] · [[Troubleshooting]]
