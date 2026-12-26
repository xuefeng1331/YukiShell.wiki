## Commands

`install.sh` puts these in `~/.local/bin`:

| Command | What it does |
| --- | --- |
| `yuki-start` | starts YukiShell for the session and keeps it running (restarts it after a crash, gives up after several crashes in a row). Hyprland runs it at login. |
| `yuki-restart` | restarts the shell cleanly. Use this (or `Super+Shift+R`), never `qs kill`. |
| `yukishell stats` | what the shell uses: CPU, RAM, GPU, video memory, helpers, caches. See [[Game Mode and Performance]]. |
| `yukishell sc` | snapshot clean-up for snapper: deletes them all after you confirm (the one you booted after a rollback stays, snapper can't delete it), then rebuilds the GRUB snapshot menu. `-n` only shows, `-k N` keeps the newest N (a before / after pair stays together), `--keep-id NUM` keeps one more, `--limit N` sets snapper's own limit, `-y` doesn't ask. Asks for your password through sudo. |
| `yukishell update` | downloads the latest version, installs anything new and restarts the shell |
| `yukishell version` | the installed version |
| `yuki-brightness` | brightness up / down for laptops and external monitors (DDC/CI) |

These are in `tools/` in the repo:

| Command | What it does |
| --- | --- |
| `tools/doctor` | checks your machine and lists what's missing and what that turns off (also `./install.sh --doctor`) |
| `tools/build-plugins` | builds the YukiVideo plugin (run again after a Qt update) |
| `tools/check` | lint + translation check before committing, see [[Development]] |

You also get some fish functions: `ll` and `cll` (nicer lists of files), and `warp on | off | status`, which starts Cloudflare WARP only
when you need it.

## Controlling the shell (IPC)

Everything here is `qs -c YukiShell ipc call <target> <function> [arguments]`. Put it on a key in `hypr/scripts/binds.lua` (see
[[Keybindings]]) or use it in a script. `qs -c YukiShell ipc show` lists all of them.

| Target | Functions |
| --- | --- |
| `spotlight` | `toggle`, `apps`, `clipboard`, `emoji` |
| `controlcenter` | `toggle`, `open`, `close` |
| `notifications` | `open`, `close`, `clear`, `dismiss <id>` |
| `settings` | `toggle`, `open`, `pane <id>` (pane ids in [[Settings Reference]]) |
| `wallpapers` | `toggle`, `open`, `close`, `set <path>`, `appearance <light\|dark\|dynamic>` |
| `widgets` | `gallery`, `edit <true\|false>`, `add <type> <style> <size>`, `span <index> <cols> <rows>`, `move <index> <x> <y>`, `remove <index>`, `refresh` |
| `gaming` | `toggle`, `on`, `off` |
| `screenshot` | `region`, `screen`, `window` |
| `actions` | `recording` (start / stop), `pickColor` |
| `hardware` | `volumeUp`, `volumeDown`, `mute`, `micMute`, `brightnessUp`, `brightnessDown` (with the on-screen indicator) |
| `switcher` | `next`, `prev`, `commit`, `cancel` (the `Alt+Tab` switcher) |
| `about` | `toggle`, `open`, `close` |
| `quicknote` | `toggle`, `open`, `close` |
| `stagemanager` | `toggle` |
| `clock` | `open`, `tab <name>`, `stop`, `snooze` |
| `forcequit` | `toggle` |
| `windows` | `desktop` (Show Desktop, and back), `raise <address>` (focus a window, bringing it back if minimised or hidden), `restore <minimized\|hidden>` (bring all of them back) |
| `glass` | `captures <true\|false>` (live window captures for the glass) |

The lock screen has its own:

| Command | |
| --- | --- |
| `qs -c YukiLock ipc call lockscreen lock` | lock (through the waiting instance) |
| `qs -c YukiLock ipc call lockscreen state` | `ready` or `busy` |
| `sh ~/.config/quickshell/YukiLock/lock-via-ipc.sh` | what `Super+L` runs: starts YukiLock if needed, then locks |

### Examples

```sh
# a key for the Wi-Fi settings
bind("SUPER + I", hl.dsp.exec_cmd("qs -c YukiShell ipc call settings pane wifi"), "Wi-Fi Settings")

# a random wallpaper from a folder
qs -c YukiShell ipc call wallpapers set "$(find ~/Pictures/Wallpapers -type f | shuf -n1)"

# turn Game Mode on while a game runs
qs -c YukiShell ipc call gaming on; mygame; qs -c YukiShell ipc call gaming off
```

## Helper scripts

These are linked to `~/.config/hypr-yukishell/scripts/`:

| Script | |
| --- | --- |
| `yukishell-setwall.sh` | sets a still or animated wallpaper |
| `yukishell-wallpause.sh <output\|all> <pause\|resume>` | pauses / resumes the animated wallpaper |
| `yukishell-dynwall.sh` | light / dark / dynamic wallpaper pairs |
| `yukishell-gaming.sh <on\|off\|status>` | Game Mode's system side |
| `yukishell-make-sounds.py` | generates the UI sounds |

And in `~/.config/hypr/bin/` there is `dashboard` (`Super+Alt+D`), `toggle-opacity` (`Super+Shift+Tab`), `hide-window` (`Super+Alt+S`) and
`float-chromium`.
