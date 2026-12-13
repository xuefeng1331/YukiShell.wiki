## Repo layout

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

Because the configs are **symlinks** into the repo, editing a file in `~/hypr-yukishell` changes your running desktop.

## Working on the shell

- **QML hot-reloads** a few seconds after you save; a notice under the menu bar says *YukiShell reloaded*, or shows the error.
  A syntax error keeps the old version running. The full log:
  `qs log -c YukiShell` or `~/.local/state/hypr-yukishell/YukiShell.log`.
- **Language files are cached**: restart the shell after editing them.
- **Hyprland** reloads the Lua files when they change; `hyprctl configerrors` shows mistakes.
- **The lock screen never hot-reloads** while locked. Use `YUKILOCK_PREVIEW=1 qs -c YukiLock` to see it in a window.
- **Shaders** (`*.frag`) ship ready-built as `*.frag.qsb`. After editing one, rebuild it with `qsb` from `qt6-shadertools`
  (`/usr/lib/qt6/bin/qsb --qt6 -o name.frag.qsb name.frag`) and commit both files; users without `qt6-shadertools` get the `.qsb`.
- `qs -c YukiShell ipc show` lists the IPC functions, handy for testing.
- What's the shell spending CPU on? `yukishell stats -w`.

## Before committing

```sh
tools/check
```

It syntax-checks the Lua, fish, shell, Python, JSON, JS and QML, and lists any interface text a language is missing. It takes about ten
seconds. Every new string the user can see needs a translation in all six `lang/*.js` files.

## Commit style

[Conventional Commits](https://www.conventionalcommits.org), one line, lower case:

```
feat(widgets): clock gets an analog face in the hero size
fix(bar): calendar follows the blur setting
docs(readme): mention qt6ct
chore(release): v1.5
```

Common scopes: `bar`, `dock`, `settings`, `widgets`, `lock`, `glass`, `wallpaper`, `binds`, `rules`, `install`, `tools`, `i18n`.

## Releases

Version numbers live in `shell/YukiShell/Version.js`. A release is a commit `chore(release): vX.Y`, a tag `vX.Y`, and a GitHub release
with notes grouped by area (see the [[Changelog]]).

Issues and pull requests are welcome.
