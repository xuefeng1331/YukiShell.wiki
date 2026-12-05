YukiShell is your **notification server**: apps send their notifications to it, it shows them as banners and keeps them in
Notification Center. Only one program can be the server, so don't run mako, dunst, swaync or fnott alongside it (see [[Compatibility]]).

## Banners and Notification Center

- A **banner** slides in at the top right, under the menu bar, for each notification (up to four at a time). Click it to open the
  app; hover it for the × to dismiss it. When a menu is open there, the banners move down below it.
- **Notification Center** (`Super+,`, or the bell in the menu bar) lists everything you haven't cleared.
- **Fill Code**: when a notification carries a one-time code (a 4 to 8 digit number near a word like "code", "verification",
  "OTP", "PIN" or "mã xác thực"), its banner and card get a *Fill Code* button. It types the code into the text box you were
  typing in and copies it too, marked sensitive so clipboard history doesn't keep it.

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

**Do Not Disturb** silences banners and sounds; notifications still collect in Notification Center. Toggle it with the **Focus** tile in
the [[Control Center]].

*Settings → Focus* turns it on by itself:

| Setting | |
| --- | --- |
| On a schedule | *From* / *To*, e.g. 23:00 to 07:00 |
| While an app is fullscreen | games, videos, presentations |
| Let urgent notifications through | critical notifications still show while Do Not Disturb is on |
| Keep Awake | stop the PC from sleeping or locking (also a Control Center tile) |

## From scripts

```sh
notify-send "Hello" "from a script"                    # any app can notify
qs -c YukiShell ipc call notifications open             # also close
qs -c YukiShell ipc call notifications clear
qs -c YukiShell ipc call notifications dismiss 42
```

See also: [[Lock Screen]] · [[Settings Reference]]
