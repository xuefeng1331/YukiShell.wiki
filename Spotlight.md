Spotlight is the search box, launcher, calculator, clipboard history and emoji picker in one. Open it with **`Super+Space`**
or the magnifier in the menu bar.

## Searching

Start typing. Results come from:

| Source | Notes |
| --- | --- |
| **Apps** | installed desktop apps. Apps you open often show up first, under *Suggestions*. |
| **Open windows** | jump to a window, even on another workspace |
| **Calculator** | type a sum like `12*(3+4)`, or start with `=`. A dot is the decimal point and commas group thousands (`1,000`). `Return` copies the result. |
| **Help** | type `!help` for everything Spotlight understands and its keys. `Return` on a line with an example puts it in the search field. |
| **Unit conversion** | `<number> <unit> to <unit>` (or `in`): length, area, volume (cups and spoons too), mass, time, speed, temperature, data sizes, energy, power, pressure, angle and frequency, by symbol or long name (`km`, `inches`, `miles per hour`). E.g. `5 km in mi`, `100 f to c`. `Return` copies the result. |
| **Files** | start with `file ` or `find ` (e.g. `find invoice`) to search your files, or use the **Files** section below |
| **Actions** | Lock Screen, Sleep, System Settings…, Log Out, Restart, Shut Down (the last three ask to confirm) |

`↑` `↓` move, `Return` opens, `Esc` closes.

The buttons next to the search field open the **Apps**, **Files**, **Actions**, **Clipboard** and **Emoji** sections in one
box under the search field, which stays where it is. Click from one section straight to another; the search field searches
the open section, and its placeholder says which one. Click the lit button again, or press `Esc` (after clearing the text),
to go back.

**Files** lists the files you opened lately (from the desktop's recently-used list), newest first, with Quick Look beside
them. Type to search your files by name. `Return` opens, `Ctrl+Return` shows the file in its folder.

## Clipboard history

**`Super+V`** opens Spotlight on the clipboard panel. It keeps text and pictures you copied, with thumbnails for pictures (needs `wl-clipboard` and `cliphist`).
Picking an entry copies it and pastes it into the app you were in (terminals get `Ctrl+Shift+V`). The **⋯** button holds
*Paste Automatically*, *Delete Selected* and *Clear History*.

## Emoji

**`Super+.`** opens the emoji panel. Search by name; recently used emoji come first. Picking one types it into the app you were in
(needs `wtype`) and copies it.

## Using another launcher

To use rofi, fuzzel or another launcher instead, set it in `~/.config/hypr-yukishell/yukibar/settings.json`:

```json
{ "launcher": "fuzzel" }
```

Leave it empty (`""`) for Spotlight. With `"reduceMotion": true` in the same file, Spotlight opens without its pop and slide animations.

## From scripts

```sh
qs -c YukiShell ipc call spotlight toggle
qs -c YukiShell ipc call spotlight apps        # the Applications panel
qs -c YukiShell ipc call spotlight clipboard
qs -c YukiShell ipc call spotlight emoji
```

See also: [[Commands and IPC]] · [[Keybindings]]
