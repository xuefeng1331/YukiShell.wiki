## Interface languages

*Settings → General → Language* switches the whole shell live, no restart:

| | |
| --- | --- |
| English | `en` |
| 简体中文 | `zh_CN` |
| 繁體中文 | `zh_TW` |
| 日本語 | `ja` |
| 한국어 | `ko` |
| Tiếng Việt | `vi` |
| Русский | `ru` |

Dates follow the language too, including on the lock screen. The menu bar's workspace numbers can follow the language too: set
*Settings → Menu Bar → Workspace numbers* to *Match the language* (see [[Menu Bar]]).

## Typing in other languages

fcitx5 starts with the session (`hypr/scripts/ime.lua`). **`Ctrl+Space`** turns the input method on and off:

- **Vietnamese** with Telex (`fcitx5-bamboo`): `chaof` → `chào`
- **Chinese** Pinyin (`fcitx5-chinese-addons`)

Install `fcitx5`, `fcitx5-bamboo` and `fcitx5-chinese-addons`. The keyboard-layout item in the menu bar shows the current one.

## Adding a translation

1. Copy `shell/YukiShell/lang/vi.js` to `lang/<code>.js` and translate the right-hand side of every line.
2. Register the language in `shell/YukiShell/I18n.js`.
3. Add a small block for the lock screen to `shell/YukiLock/I18n.js`.
4. Run `tools/i18n-check.py` (or `tools/check`): it lists every string your language is missing.
5. Restart the shell (language files are cached).

When you add new interface text to the shell, add it to **all six** translation files; `tools/check` fails otherwise.

Pull requests with new languages or fixes are welcome.
