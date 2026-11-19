# Install

Run this on the Cardputer Zero, as your normal user (not root):

```sh
curl -fsSL https://raw.githubusercontent.com/kurogedelic/HarbourShell/main/install.sh | sh
```

The device needs an internet connection. `sudo` asks for your password once.

## What the script does

1. Checks the device: aarch64, Debian with `apt`, `curl` and `sha256sum`.
2. Finds the latest release on GitHub Releases.
3. Downloads `harbour-shell_<version>_arm64.deb` and its `.sha256` file.
4. Checks the SHA-256. If it does not match, it stops.
5. Installs the package with `apt`. This also pulls in the SDL2 libraries.
6. Asks if you want the optional Japanese input dictionary. The default is No. See [Japanese input](Japanese-input).
7. Starts Harbour Shell once with `harbourctl try`.

Nothing is made permanent. The next boot still uses the official launcher.

To install a given version instead of the latest:

```sh
HARBOUR_VERSION=0.1.0 sh install.sh
```

## If you prefer not to pipe to sh

Download the script, read it, then run it:

```sh
curl -fsSL -o install.sh https://raw.githubusercontent.com/kurogedelic/HarbourShell/main/install.sh
less install.sh
sh install.sh
```

## Make it the launcher at boot

```sh
harbourctl enable
```

Then, once:

```sh
sudo sh /usr/share/harbour-shell/install_system.sh
```

Without this step, the boot logo stays in front of Harbour after a reboot.
The script stops the boot logo as soon as Harbour is running.
It also shows Harbour's own boot picture from the next boot on.
To get the built-in boot logo back:

```sh
sudo sh /usr/share/harbour-shell/install_system.sh uninstall-splash
```

## Update

Run the same line again:

```sh
curl -fsSL https://raw.githubusercontent.com/kurogedelic/HarbourShell/main/install.sh | sh
```

`harbourctl try` does not restart a Harbour that is already running.
To use the new version right away, restart it:

```sh
systemctl --user restart harbour-shell.service
```

## Remove

If Harbour starts at boot, first switch the boot launcher back:

```sh
harbourctl disable
```

Then remove the package:

```sh
sudo apt remove harbour-shell
```

Your data in `~/.config/harbour` and `~/.local/share/harbour` is not removed.

## harbourctl

| Command | Does |
|---|---|
| `harbourctl status` | Shows which launcher runs now and which starts at boot. |
| `harbourctl try` | Runs Harbour now. The next boot still uses the official launcher. |
| `harbourctl official` | Runs the official launcher now. |
| `harbourctl enable` | Makes Harbour the launcher at boot, and starts it now. |
| `harbourctl disable` | Makes the official launcher the launcher at boot, and starts it now. |
| `harbourctl ime-install` | Asks, then downloads and converts the Japanese dictionary. |
| `harbourctl ime-remove` | Deletes the dictionary. |
| `harbourctl ime-forget` | Deletes the learning history. |
| `harbourctl ime-status` | Shows whether the dictionary is installed. |

`harbourctl` works over SSH too.
