# Command-line Sender and Receiver — 2.6.0

Two separate branches provide Python terminal applications for Windows, macOS and Linux: [cli-sender](https://github.com/indipranisha/GhostKeys/tree/cli-sender) and [cli-receiver](https://github.com/indipranisha/GhostKeys/tree/cli-receiver). They use the compatible GhostKeys authenticated protocol; GUI settings and private CLI settings are isolated.

## Install

Use Python 3.11+ and Git. Create a virtual environment (or use pipx), then run the relevant command on each machine:

```sh
python -m pip install "git+https://github.com/indipranisha/GhostKeys.git@cli-sender"
# On the destination:
python -m pip install "git+https://github.com/indipranisha/GhostKeys.git@cli-receiver"
```

For a source checkout, `python install.py` creates a dedicated environment and launcher; Windows also supports `py -3.13 install.py`. Source click/standalone executable packaging is not implied by a Python wheel. [Sender prerequisites and permissions](https://github.com/indipranisha/GhostKeys/blob/cli-sender/HOW_TO_INSTALL.md) · [Receiver prerequisites and permissions](https://github.com/indipranisha/GhostKeys/blob/cli-receiver/HOW_TO_INSTALL.md).

## Configure Receiver

Enable your operating system's SSH service using its normal account; the desktop CLI does not embed a new SSH server. Run `ghostkeys-receiver doctor`, configure the Receiver Port and SSH username, then `ghostkeys-receiver run`. Use `token copy` or `pairing --ip YOUR_LAN_IPV4 --qr` privately. Arm only when ready. The receiver binds its authenticated service to loopback; the sender reaches it through the SSH tunnel.

## Configure Sender

Run `ghostkeys-sender configure host=RECEIVER_IP username=OS_SSH_USER receiver_port=8765`, then `ghostkeys-sender`. Use `connect`, verify the host fingerprint independently, provide credentials through the hidden prompts, then `arm`, `load text.txt`, `send`. The countdown allows time to focus a disposable destination. `pause`, `resume`, `stop`, `disarm`, `disconnect`, `status` and `quit` are available. For unattended execution see [full commands](https://github.com/indipranisha/GhostKeys/blob/cli-sender/COMMANDS.md).

## Features and limits

Character or receiver-paced Batch 2–128/default16; configured 1–800 WPM; millisecond countdown, random pauses, corrected mistakes; editor selection/Cut/Copy/Paste/Undo/Redo/Clear, acknowledged statistics, profiles, protected optional secrets, QR export/JSON import, coded diagnostics, offline help and guarded updates. No automatic replay follows an uncertain acknowledgement. No telemetry collection or CLI Bluetooth/USB HID mode is added.

Linux Receiver requires X11 and xdotool/python-xlib; Wayland and displayless input injection are unsupported. macOS Receiver needs Accessibility permission. Windows input cannot bypass elevated/secure desktops. No firmware/UEFI input is provided. Native Mac exact-text evidence, current real-SSH recording checks and hosted CI are documented separately from unverified native Windows and physical Linux application-text acceptance. [Test report](https://github.com/indipranisha/GhostKeys/blob/cli-sender/TEST_REPORT.md).
