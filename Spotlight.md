Spotlight finds things and opens them. It's also a calculator, your clipboard history and an emoji picker. Open it with
**`Super+Space`** or the magnifier in the menu bar.

## Searching

Just type. It looks in these places:

| Source | Notes |
| --- | --- |
| **Apps** | installed desktop apps. Apps you open often show up first, under *Suggestions*. |
| **Open windows** | jump to a window, even on another workspace |
| **Calculator** | type a sum like `12*(3+4)`, or start with `=`. A dot is the decimal point and commas group thousands (`1,000`). `Return` copies the result. |
| **Help** | type `!help` for everything Spotlight understands and its keys. `Return` on a line with an example puts it in the search field. |
| **Unit conversion** | `<number> <unit> to <unit>` (or `in`): length, area, volume (cups and spoons too), mass, time, speed, temperature, data sizes, energy, power, pressure, angle and frequency, by symbol or long name (`km`, `inches`, `miles per hour`). E.g. `5 km in mi`, `100 f to c`. `Return` copies the result. |
| **Money** | `100 usd in vnd`. `$`, `€`, `100k` and names like *euros* work too. `Return` copies the result. The rates come from [exchangerate-api.com](https://www.exchangerate-api.com). It downloads the whole list, so your amount stays on your PC. |
| **English words** | `define serendipity`. This sends the word to [dictionaryapi.dev](https://dictionaryapi.dev), and only when you start with `define`. |
| **Settings pages** | type the name of a page, or a word for what's on it, and go straight there |
| **Files** | start with `file ` or `find ` (e.g. `find invoice`) to search your files, or use the **Files** section below |
| **Actions** | Show Desktop, Lock Screen, Sleep, System Settings…, Log Out, Restart, Shut Down (the last three ask to confirm) |

`↑` `↓` move, `Return` opens, `Esc` closes.

The buttons next to the search field open **Apps**, **Files**, **Actions**, **Clipboard** and **Emoji**. They all open in the same box
under the search field, and you can click from one to the next. What you type searches in the one that's open, and the grey text in the
field tells you which one that is. To go back, click the lit button again, or clear the text and press `Esc`.

**Files** shows the files you opened lately, newest first, with a preview next to them. Type to search all your files by name. `Return`
opens the file, `Ctrl+Return` shows it in its folder.

## Clipboard history

**`Super+V`** shows what you copied before, text and pictures (it needs `wl-clipboard` and `cliphist`). Pick one, and it's copied and
pasted into the app you were using. In a terminal it presses `Ctrl+Shift+V` for you. The **⋯** button has *Paste Automatically*,
*Delete Selected* and *Clear History*, for when you copied something you'd rather forget.

## Emoji

**`Super+.`** opens the emoji. Search by name. The ones you used lately come first. Pick one and it's typed into the app you were using
(needs `wtype`) and copied too.

## Using another launcher

If you like rofi, fuzzel or something else more, put it in `~/.config/hypr-yukishell/yukibar/settings.json`:

```json
{ "launcher": "fuzzel" }
```

Leave it empty (`""`) for Spotlight. If you add `"reduceMotion": true` to the same file, Spotlight opens without the pop and slide
animations.

## From scripts

```sh
qs -c YukiShell ipc call spotlight toggle
qs -c YukiShell ipc call spotlight apps        # the Applications panel
qs -c YukiShell ipc call spotlight clipboard
qs -c YukiShell ipc call spotlight emoji
```

See also: [[Commands and IPC]] · [[Keybindings]]
