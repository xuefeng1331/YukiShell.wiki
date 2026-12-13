Liquid Glass is YukiShell's look, always in its dark style: the menu bar's menus and popovers, the Dock, Spotlight, the Control Center, the widgets, the
window switcher, Settings' controls and the lock screen are glass that **bends, magnifies and blurs** what's behind it, with a bright
rim and a little colour fringing at the edges.

## What shows through

| Behind the glass | |
| --- | --- |
| **Your wallpaper** | always |
| **An animated wallpaper** | plays inside the glass in sync with the desktop (*Animated wallpaper in glass*) |
| **Windows** | live, at 60 fps, behind the Dock and the menus (*Real-time glass*; needs `grim`) |
| **See-through terminals** | stay see-through in the glass instead of turning into a dark block |

## Tuning it

*Settings → Appearance*:

| Setting | What it changes |
| --- | --- |
| **Blur** | how frosted the glass is. One slider for all the glass. |
| **Liquid strength** | refraction, magnification and colour fringing |
| **Real-time glass** | windows behind the glass show through live. Off is lighter on the GPU. |
| **Tint the interface** | panels, cards, the Control Center, Settings and the widgets take your accent colour, with white text |
| **Dock style** | Liquid Glass, or Normal Blur (a plain blur of the desktop) |
| **Accent color** | presets, a palette, or type a hex / RGB code |

*Settings → Desktop & Dock → App Switcher → Style* picks Opaque, Acrylic or Liquid Glass for the window switcher.

## When it turns itself off

- **[[Game Mode|Game Mode and Performance]]**: the glass drops to plain blur and live window captures stop.
- **The shader can't run** (a very old GPU, or `QT_QUICK_BACKEND=software`): Settings says *Liquid Glass couldn't start* and uses Normal Blur.
- While the wallpaper is still loading after a restart, so you never see a placeholder colour through the glass.

## How it works

The glass is a fragment shader, `liquidglass.frag`. The repo ships it ready-built (`liquidglass.frag.qsb`); if `qt6-shadertools` is
installed, the shell compiles its own copy at start-up instead, so an edited shader takes effect. Each glass panel gets a picture of
what's behind it (the wallpaper, the shared video frame and, for real-time glass, captures of the windows), blurs it, and the shader
bends it through a rounded "lens" with a bezel, thickness, dispersion and rim. One video decoder (the YukiVideo plugin) feeds every
panel the same animated-wallpaper frame.

Window pictures arrive from Hyprland drawn over black, so YukiShell keeps track of how transparent each window really is (kitty's
`background_opacity`, and what `Super+Shift+Tab` changed) and draws them back with that transparency.

See also: [[Wallpapers]] · [[Game Mode and Performance]]
