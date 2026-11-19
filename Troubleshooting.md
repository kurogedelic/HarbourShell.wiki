# Troubleshooting

## The boot logo stays, or the screen is black after a reboot

The boot logo keeps the screen until the official launcher starts.
When Harbour is the boot launcher, run this once:

```sh
sudo sh /usr/share/harbour-shell/install_system.sh
```

It stops the boot logo as soon as Harbour is running.

## Harbour does not start

Check which launcher runs:

```sh
harbourctl status
```

Read the log:

```sh
journalctl --user -u harbour-shell.service
```

Try to start it again:

```sh
harbourctl try
```

If Harbour fails 3 times within 30 seconds, the official launcher starts instead.

## Go back to the official launcher

```sh
harbourctl official    # now
harbourctl disable     # at boot too
```

Or Settings > System > Official launcher. See [Back to the official launcher](Back-to-the-official-launcher).

## An app hangs

Hold Esc. After 1 second Harbour asks the app to stop. After 2.5 seconds it stops it by force and returns.
This needs the device keyboard to work.

The output of the last external app is in `~/.cache/harbour-shell/last-app.log`.

## Wi-Fi and Bluetooth

Settings uses `nmcli` for Wi-Fi and `bluetoothctl` for Bluetooth.
Wi-Fi connect and Bluetooth pairing from Settings are not verified on the device yet.
PIN-based Bluetooth pairing is not verified either.
If they do not work, use `nmcli` or `bluetoothctl` in the Terminal.

## Radio has no sound

Radio needs internet access, `curl` and `ffplay`.
Some stations use formats that `ffplay` cannot play.
A station in the list may be offline at the time.

## Japanese conversion gives only kana

The dictionary is not installed, or Harbour was not restarted after installing it.
Check with `harbourctl ime-status`. See [Japanese input](Japanese-input).
