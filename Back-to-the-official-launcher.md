# Back to the official launcher

The official launcher is never removed. You can go back at any time.

## For now

```sh
harbourctl official
```

This starts the official launcher and stops Harbour.
If Harbour was enabled at boot, it stays enabled.

From Harbour itself: **Settings > System > Official launcher**.

## At boot too

```sh
harbourctl disable
```

The official launcher starts at boot again, and it starts now.
To make Harbour the boot launcher again later: `harbourctl enable`.

## Check

```sh
harbourctl status
```

## Automatic fallback

Only one launcher runs at a time. Starting one stops the other.

If Harbour fails to start 3 times within 30 seconds, the system starts the official launcher instead.
It does the same if Harbour does not stop within 3 seconds.

If you only used `harbourctl try`, the official launcher is still the boot launcher.
A reboot brings it back.
