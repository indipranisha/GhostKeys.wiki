# Getting started

# How to use GhostKeys Sender

1. Start a compatible Receiver in a supported focused text field. In Network mode its SSH host must be reachable and allow the loopback Receiver Port forward. Android Receiver supplies its own SSH account; iOS Receiver uses the Mac/Linux relay host account.
2. Open Settings, enter the receiver address, SSH username/password or supported key, receiver token and the actual ports, then Save. Confirm the host fingerprint/key through a trusted channel. Mobile QR import fills username/IP/token only; inspect ports and enter the SSH password separately. Cancel leaves the active settings intact.
3. Tap/click the **Network** oval to connect, then **Receiver** to arm. Green is shown only after success; grey unavailable disables arming. A connected SSH daemon alone does not prove Receiver availability.
4. Paste the exact text. Use Cut, Copy, Paste, Select all, Undo, Redo or Clear; counts update while editing. Do not send sensitive text to an unverified destination.
5. **Timing:** choose 1–800 WPM (standard five-character words) and a millisecond countdown. **Humanise:** configure fixed/random N-character intervals, millisecond pause bounds and corrected mistakes. **Batch:** choose Character or Batch and size 2–64. Batch retains saved Humanise values but editing them requires Character mode.
6. Focus the intended receiver editor and Start/Resume. Live highlight follows acknowledged text. Pause/Resume retains position; Stop ends this send. Review the target after any uncertain acknowledgement; the app never automatically replays it.
7. Check compact connection/acknowledged text statistics. Disarm/disconnect when finished. Desktop tray/menu-bar restoration uses the installed launcher or tray menu. iOS uses End session and the app switcher.

Bluetooth sending is currently Android-only. Configure it in Settings, select/pair a compatible host, and use its Bluetooth status oval. HID depends on the phone/profile/host and keyboard layout; it does not need a network Receiver app. [Platform matrix](https://github.com/indipranisha/GhostKeys/blob/sender-linux/FEATURE_MATRIX.md) · [troubleshooting](https://github.com/indipranisha/GhostKeys/blob/sender-linux/KNOWN_ISSUES.md).

# How to use GhostKeys Receiver

1. Complete [installation and permissions](https://github.com/indipranisha/GhostKeys/blob/receiver-macos/HOW_TO_INSTALL.md). Open the correct Receiver in the unlocked target session. Keep its token/QR private.
2. Desktop receivers use the host’s SSH account; Android Receiver uses its built-in app-specific SSH account. iOS Receiver requires the separate trusted HTTPS relay described in [transport setup](https://github.com/indipranisha/GhostKeys/blob/receiver-ios/TRANSPORT_SETUP.md).
3. On desktop/Android, copy the token or show the pairing QR. Copy/Refresh/View use icon buttons with tooltips/accessibility labels. Refresh rotates the token and invalidates the old connection; it does not rotate an OS SSH password. iOS relay tokens are managed on the relay host and imported into the selected keyboard; they cannot be rotated independently by the companion app.
4. Configure the Sender with the correct address, SSH/Receiver ports, account and token. Compare host-key fingerprints through a trusted channel. QR v1 does not include passwords or ports.
5. Use the Receiver oval to arm/disarm. The Network oval disconnects a current peer; it does not initiate a sender connection. Input requires a focused supported target; disarm/Stop cancels active work. An unavailable keyboard cannot receive.
6. Android must keep GhostKeys selected as its input method; start its built-in SSH server with the Built-in SSH oval. iOS must keep GhostKeys Keyboard selected, Full Access granted, and its Network oval connected to the relay. The iOS companion only checks relay setup; it does not claim the keyboard’s live connection/arming status.
7. Inspect sender-reported OS/device/version and acknowledged counters where supported. Desktop tray/menu-bar menus restore/minimize/quit; relaunching the installed shortcut restores the same instance. Mobile apps use their system lifecycle. Never assume keyboard state persists after OS process termination.

Tokens, input permissions and signing limits are described in [known issues](https://github.com/indipranisha/GhostKeys/blob/receiver-macos/KNOWN_ISSUES.md) and the [feature matrix](https://github.com/indipranisha/GhostKeys/blob/receiver-macos/FEATURE_MATRIX.md).
