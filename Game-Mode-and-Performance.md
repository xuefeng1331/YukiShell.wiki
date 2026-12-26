## Game Mode

Game Mode turns off the pretty stuff so your game gets the GPU and CPU. When you're done, everything comes back.

**Turn it on** with `Super+G`, or the **Game Mode** tile in the [[Control Center]]. It can also start by itself for fullscreen games
(*Settings → Power → Game Mode → Turn on automatically for fullscreen games*).

While it's on:

- Hyprland's **blur, shadows and animations** are off. Your own settings are saved first.
- A **moving wallpaper is frozen**. mpvpaper is really paused, so it uses nothing.
- The **power profile** is set to *performance* (needs `power-profiles-daemon`).
- The [[Liquid Glass]] becomes a plain blur and stops taking live pictures of your windows.

Turn it off and you get back exactly what you had. You can also smash the button, only the last press counts.

```sh
qs -c YukiShell ipc call gaming toggle      # or on / off
~/.config/hypr-yukishell/scripts/yukishell-gaming.sh status
```

## How much does YukiShell use?

```sh
yukishell stats
```

This shows **CPU**, **RAM**, **GPU load** and **video memory** for everything YukiShell runs: the shell, the waiting lock screen, the
wallpaper player and the small helpers. For the shell you also see how much CPU goes to rendering, QML and video. Under that you get the
programs it runs in the background, the cache sizes, and helpers left over from an old session.

| Option | |
| --- | --- |
| `-i 5` | sample for 5 seconds instead of 2 (steadier numbers) |
| `-w` | keep refreshing (`Ctrl+C` to stop) |
| `--json` | the same as JSON, for scripts |

CPU is "% of one CPU thread", like in `top`. RAM is PSS, so memory that is shared between programs isn't counted twice and you can add the
numbers up. The GPU numbers come from `nvidia-smi` on NVIDIA, and from the kernel on AMD / Intel.

## Making it lighter

Go down this list and stop when it feels fast enough:

1. **Press `Super+G`.** If it's fast now, the effects are the problem.
2. **Use a normal wallpaper**, or turn on *Settings → Wallpaper → Pause behind windows*. A moving wallpaper costs the most.
3. **Turn off *Animated wallpaper in glass*** (*Settings → Wallpaper*). The glass shows a still frame.
4. **Turn off *Real-time glass*** (*Settings → Appearance*). You don't see windows live through the glass anymore.
5. **Set *Dock style* to Normal Blur.**
6. **Old GPU?** Put these in `~/.config/hypr-yukishell/env`, one at a time, then run `yuki-restart`:

   ```sh
   export QSG_RHI_BACKEND=opengl        # use OpenGL, not Vulkan
   export QSG_RENDER_LOOP=basic         # simpler render loop
   export QT_QUICK_BACKEND=software     # last resort: software drawing, no Liquid Glass
   ```

Make sure you have the **YukiVideo** plugin (`tools/build-plugins`, and run it again after a Qt update). Without it, every piece of glass
decodes the moving wallpaper by itself, and your PC becomes a heater.

See also: [[Liquid Glass]] · [[Troubleshooting]]
