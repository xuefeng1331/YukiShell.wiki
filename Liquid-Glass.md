Liquid Glass is the look of YukiShell. The menus, the Dock, Spotlight, the Control Center, the widgets, the window switcher, the buttons
in Settings and the lock screen are all glass. It **bends, zooms and blurs** what's behind it, with a bright edge and a little rainbow
at the border. There is only the dark style.

Is it needed? No. Is it pretty? Yes.

## What you can see through it

| Behind the glass | |
| --- | --- |
| **Your wallpaper** | always |
| **An animated wallpaper** | plays inside the glass in sync with the desktop (*Animated wallpaper in glass*) |
| **Windows** | live, at 60 fps, behind the Dock and the menus (*Real-time glass*; needs `grim`) |
| **See-through terminals** | stay see-through in the glass instead of turning into a dark block |

## Changing it

In *Settings → Appearance*:

| Setting | What it changes |
| --- | --- |
| **Blur** | how frosted the glass is. One slider for all the glass. |
| **Liquid strength** | refraction, magnification and colour fringing |
| **Real-time glass** | windows behind the glass show through live. Off is lighter on the GPU. |
| **Tint the interface** | panels, cards, the Control Center, Settings and the widgets take your accent colour, with white text |
| **Dock style** | Liquid Glass, or Normal Blur (a plain blur of the desktop) |
| **Accent color** | presets, a palette, or type a hex / RGB code |

*Settings → Desktop & Dock → App Switcher → Style* is for the window switcher: Opaque, Acrylic or Liquid Glass.

## When it turns off

- **[[Game Mode|Game Mode and Performance]]** changes it to a plain blur and stops the live window pictures.
- **Your GPU can't run the shader** (a very old GPU, or `QT_QUICK_BACKEND=software`). Settings says *Liquid Glass couldn't start* and
  uses Normal Blur.
- For a moment after a restart, while the wallpaper loads. If it didn't wait, you'd see a wrong colour through the glass.

## How it works (for nerds)

The glass is a shader called `liquidglass.frag`. The repo has it already built (`liquidglass.frag.qsb`). If you have
`qt6-shadertools`, the shell builds its own copy when it starts, so you can edit the shader and see what happens.

Every glass panel gets a picture of what's behind it: the wallpaper, the current video frame, and with real-time glass also the windows.
It blurs that picture, and then the shader bends it like a thick lens with round corners. One video decoder (the YukiVideo plugin) gives
the same wallpaper frame to all the panels.

There is one annoying part. Hyprland gives us window pictures on a black background, so a see-through terminal would look like a black
box. YukiShell remembers how see-through each window really is (kitty's `background_opacity`, and what you changed with
`Super+Shift+Tab`) and draws it that way.

See also: [[Wallpapers]] · [[Game Mode and Performance]]
