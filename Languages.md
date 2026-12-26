## Languages in the shell

*Settings → General → Language* changes the whole shell right away, no restart:

| | |
| --- | --- |
| English | `en` |
| 简体中文 | `zh_CN` |
| 繁體中文 | `zh_TW` |
| 日本語 | `ja` |
| 한국어 | `ko` |
| Tiếng Việt | `vi` |
| Русский | `ru` |

Dates change too, also on the lock screen. The workspace numbers in the menu bar can follow your language if you set
*Settings → Menu Bar → Workspace numbers* to *Match the language* (see [[Menu Bar]]).

## Typing in other languages

fcitx5 starts when you log in (`hypr/scripts/ime.lua`). If you add *Fcitx 5* to *Settings → Applications → Open at Login*, the switch there decides. **`Ctrl+Space`** turns it on and off:

- **Vietnamese** with Telex (`fcitx5-bamboo`): `chaof` → `chào`
- **Chinese** with Pinyin (`fcitx5-chinese-addons`)

You need `fcitx5`, `fcitx5-bamboo` and `fcitx5-chinese-addons`. The input method icon in the menu bar shows which one is on.

## Adding your language

1. Copy `shell/YukiShell/lang/vi.js` to `lang/<code>.js` and translate the right side of every line.
2. Add the language to `shell/YukiShell/I18n.js`.
3. Add a small block for the lock screen to `shell/YukiLock/I18n.js`.
4. Run `tools/i18n-check.py` (or `tools/check`). It shows every line you missed.
5. Restart the shell, because language files are cached.

If you add new text to the shell itself, add it to **all six** translation files, or `tools/check` will complain.

New languages and fixes are very welcome. If something sounds funny in your language, please tell me.
