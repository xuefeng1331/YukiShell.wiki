## Where things are

```
hypr-yukishell/
├── install.sh                 symlinks everything into place
├── hypr/
│   ├── scripts/               Hyprland, in Lua
│   │   ├── theme.lua          palette
│   │   ├── monitor.lua        your screen
│   │   ├── look.lua           gaps, borders, blur, animations
│   │   ├── input.lua          keyboard, mouse, touchpad
│   │   ├── ime.lua            fcitx5
│   │   ├── keys.lua           the bind() helper behind Settings → Keyboard Shortcuts
│   │   ├── binds.lua          window and workspace keys
│   │   ├── rules.lua          window rules
│   │   └── shell.lua          starts YukiShell, its keys, the lock key
│   └── bin/                   dashboard, toggle-opacity, float-chromium, hide-window
├── shell/
│   ├── YukiShell/             the shell (Quickshell / QML)
│   │   ├── shell.qml          entry point, shared state ("hub"), IPC
│   │   ├── YukiBar.qml        menu bar, menus, Spotlight, Control Center, notifications
│   │   ├── YukiDock.qml       Dock and the Settings app
│   │   ├── YukiWidgets.qml    desktop widgets
│   │   ├── liquidglass.frag   the Liquid Glass shader
│   │   ├── lang/              translations
│   │   └── assets/            logo, fonts, credit pictures, small helpers
│   ├── YukiLock/              the lock screen
│   ├── plugins/               the YukiVideo plugin (C++)
│   ├── bin/                   yuki-start, yuki-restart, yuki-brightness, yukishell
│   ├── scripts/               wallpaper, Game Mode and sound helpers
│   └── env.example
├── kitty/  fish/  fastfetch/  btop/  cava/
├── gtk-3.0/  gtk-4.0/  qt/  chromium/
└── tools/                     doctor, check, build-plugins, i18n-check.py, make-logo.py
```

The configs on your PC are **links** into the repo. So if you edit a file in `~/hypr-yukishell`, you're editing the desktop you're using
right now. Have fun, be careful.

## Working on the shell

- **QML reloads by itself** a few seconds after you save. A small notice under the menu bar says *YukiShell reloaded*, or shows you the
  error. If you made a syntax error, the old version keeps running. The full log is in `qs log -c YukiShell` or
  `~/.local/state/hypr-yukishell/YukiShell.log`.
- **Language files are cached**, so restart the shell after you edit them.
- **Hyprland** reloads the Lua files when they change. `hyprctl configerrors` shows your mistakes.
- **The lock screen never reloads while it's locked.** Use `YUKILOCK_PREVIEW=1 qs -c YukiLock` to look at it in a window.
- **Shaders** (`*.frag`) come already built as `*.frag.qsb`. If you edit one, build it again with `qsb` from `qt6-shadertools`
  (`/usr/lib/qt6/bin/qsb --qt6 -o name.frag.qsb name.frag`) and commit both files. People without `qt6-shadertools` use the `.qsb`.
- `qs -c YukiShell ipc show` lists all the IPC functions. Useful for testing.
- CPU going crazy? `yukishell stats -w`.

## Before you commit

```sh
tools/check
```

It checks the syntax of the Lua, fish, shell, Python, JSON, JS and QML files, and tells you if a language is missing some text. It takes
about ten seconds. If you add text that people can see, it needs a translation in all six `lang/*.js` files.

## How commits look

[Conventional Commits](https://www.conventionalcommits.org), one line, lower case:

```
feat(widgets): clock gets an analog face in the hero size
fix(bar): calendar follows the blur setting
docs(readme): mention qt6ct
chore(release): v1.5
```

Scopes I use a lot: `bar`, `dock`, `settings`, `widgets`, `lock`, `glass`, `wallpaper`, `binds`, `rules`, `install`, `tools`, `i18n`.

## Releases

The version number is in `shell/YukiShell/Version.js`. For a release I make a commit `chore(release): vX.Y`, a tag `vX.Y` and a GitHub
release with notes (see the [[Changelog]]).

Issues and pull requests are welcome.
