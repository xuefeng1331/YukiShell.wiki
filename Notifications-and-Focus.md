YukiShell shows your **notifications**. Apps send them, you see a banner, and they stay in Notification Center until you clear them. Only
one program can do this, so don't run mako, dunst, swaync or fnott next to it (see [[Compatibility]]).

## Banners and Notification Center

- A **banner** slides in at the top right for each notification, up to four at a time. Click it to open the app. Put the pointer on it and
  click the × to close it. If a menu is open there, the banners move below it.
- **Buttons and replies**: a banner shows the app's own buttons. If the app lets you answer, there's a *Reply* button too. Type, press
  `Return`, done. You don't even have to open the app and see the other 40 messages.
- **Notification Center** (`Super+,`, or the bell in the menu bar) has everything you haven't cleared yet. No judging.
- **Fill Code** shows up when a notification has a login code in it. It looks for 4 to 8 digits near a word like "code",
  "verification", "OTP", "PIN" or "mã xác thực". Click it, and the code is typed into the box you were in. It's copied too, but it stays
  out of your clipboard history.

*Settings → Notifications*:

| Setting | |
| --- | --- |
| Show notification banners | off: notifications go straight to Notification Center |
| Banner duration | how long a banner stays |
| Play sound for notifications | uses the alert sound from *Settings → Sound* |
| Screenshot notifications | a notification with a preview after each screenshot |
| Show on the lock screen | only the app and the time, never the message |
| Apps | turn notifications off per app (muted apps still collect in Notification Center). Apps appear here after their first notification. |
| Send Test Notification / Clear Notification Center | |

## Do Not Disturb and Focus

**Do Not Disturb** hides the banners and stops the sounds. Your notifications still go to Notification Center, so you don't lose any.
Turn it on with the **Focus** tile in the [[Control Center]].

*Settings → Focus* can turn it on for you:

| Setting | |
| --- | --- |
| On a schedule | *From* / *To*, e.g. 23:00 to 07:00 |
| While an app is fullscreen | games, videos, presentations |
| Let urgent notifications through | critical notifications still show while Do Not Disturb is on |

## From scripts

```sh
notify-send "Hello" "from a script"                    # any app can notify
qs -c YukiShell ipc call notifications open             # also close
qs -c YukiShell ipc call notifications clear
qs -c YukiShell ipc call notifications dismiss 42
```

See also: [[Lock Screen]] · [[Settings Reference]]
