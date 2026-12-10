# GhostKeys Help and error codes

Read the code and stop uncertain typing before reconnecting. Never replay unacknowledged text blindly. Keep passwords, tokens, QR images and editor contents out of public reports.


# GhostKeys Help and Knowledgebase

GhostKeys 2.5.0. Consult the release verification record for measured coverage and platform limits.

- [Start here](start-here.md)
- [Connect and pair](connect-and-pair.md)
- [Safe typing](safe-typing.md)
- [Timing, Humanise and Batch](timing-humanise-and-batch.md)
- [Named connection profiles](named-connection-profiles.md)
- [Text editing and counters](text-editing-and-counters.md)
- [Permissions and platform limits](permissions-and-platform-limits.md)
- [Troubleshooting workflow](troubleshooting-workflow.md)
- [Privacy and diagnostics](privacy-and-diagnostics.md)
- [Updates and testing](updates-and-testing.md)
- [Keyboard shortcuts](keyboard-shortcuts.md)
- [GK-NET-1001 · Connection unreachable](gk-net-1001-connection-unreachable.md)
- [GK-AUTH-1002 · SSH authentication failed](gk-auth-1002-ssh-authentication-failed.md)
- [GK-NET-1003 · Forwarding refused](gk-net-1003-forwarding-refused.md)
- [GK-PORT-1004 · Local port occupied](gk-port-1004-local-port-occupied.md)
- [GK-TOKEN-1005 · Receiver token rejected](gk-token-1005-receiver-token-rejected.md)
- [GK-FOCUS-1006 · Typing destination unavailable](gk-focus-1006-typing-destination-unavailable.md)
- [GK-BATCH-1007 · Uncertain typing acknowledgement](gk-batch-1007-uncertain-typing-acknowledgement.md)
- [GK-UPDATE-1008 · Update blocked](gk-update-1008-update-blocked.md)
- [GK-STORE-1009 · Protected storage unavailable](gk-store-1009-protected-storage-unavailable.md)
- [GK-INPUT-1010 · Invalid settings](gk-input-1010-invalid-settings.md)
- [GK-PROFILE-1011 · Connection profile unavailable](gk-profile-1011-connection-profile-unavailable.md)
- [GK-SESSION-1012 · Typing session already active](gk-session-1012-typing-session-already-active.md)
- [GK-SESSION-1013 · Typing session ended](gk-session-1013-typing-session-ended.md)
- [GK-INTERNAL-1099 · Unexpected application error](gk-internal-1099-unexpected-application-error.md)


# Connect and pair

Start the receiver and its SSH service. Copy its current IP, SSH port, receiver port, SSH username and token to Sender Settings, or scan a supported pairing QR. Enter the SSH password privately. Confirm the host-key fingerprint against the destination. A connected indicator changes only after acknowledgement.


# GK-AUTH-1002 · SSH authentication failed

Verify the SSH username and password or key for this destination. Do not share secrets in screenshots.


# GK-BATCH-1007 · Uncertain typing acknowledgement

Stop and compare the destination with the acknowledged highlight. Never automatically resend an uncertain batch.


# GK-FOCUS-1006 · Typing destination unavailable

Select a disposable editable field. Grant the platform typing permission and check focus before resuming.


# GK-INPUT-1010 · Invalid settings

Use an IPv4 receiver address. Check whole-number limits: WPM 1–800, batch 2–128, ports 1–65535. Saved preferences are not replaced until Save.


# GK-INTERNAL-1099 · Unexpected application error

Stop typing, copy the redacted diagnostic code, and report the platform and reproduction steps. Do not include tokens or text to send.


# GK-NET-1001 · Connection unreachable

Check the receiver address, Wi-Fi, VPN local-network rules and SSH port. Test SSH separately before changing credentials.


# GK-NET-1003 · Forwarding refused

Start the receiver on its configured port. The SSH service must allow forwarding to that loopback port. Do not enable unrestricted forwarding.


# GK-PORT-1004 · Local port occupied

Stop the other sender or select an unused Local Port. The Receiver Port is a separate destination setting.


# GK-PROFILE-1011 · Connection profile unavailable

Use a unique alias. Unlock protected storage, then retry. Removing a profile removes its saved secrets, not an operating-system account.


# GK-SESSION-1012 · Typing session already active

Stop or disconnect the sender before starting another send. Do not create a second session or replay text.


# GK-SESSION-1013 · Typing session ended

Stop and inspect the last acknowledged text. Reconnect, reselect the target and arm before explicitly starting a new session.


# GK-STORE-1009 · Protected storage unavailable

Unlock the OS credential store or install its supported backend. GhostKeys will not save secrets as plaintext.


# GK-TOKEN-1005 · Receiver token rejected

Copy the current receiver token privately, save the sender settings, and reconnect. Refreshing a token invalidates old clients.


# GK-UPDATE-1008 · Update blocked

Disconnect and stop typing. Preserve local edits and verify the checkout role. Never discard local changes to force an update.


# Keyboard shortcuts

Desktop uses Command on macOS and Ctrl on Windows/Linux.
,: Settings
i: About
Shift-H: Help
q: Quit
k: Connect
Shift-K: Disconnect
r: Arm
Shift-R: Disarm
x: Cut
c: Copy
v: Paste
a: Select all
z: Undo
Shift-Z: Redo
Shift-BackSpace: Clear
1: Timing
2: Humanise
3: Batch
Return: Start / Resume
p: Pause
period: Stop
Escape cancels the front dialog; in the main Sender it stops playback. Mobile uses its on-screen controls.


# Named connection profiles

Open Settings → Profiles. A profile alias identifies a saved connection; it does not create an OS account. Save stores endpoints and usernames as metadata and supported secrets in protected storage. Selection fills a draft. Desktop and Sender Settings Save applies it; Android Receiver asks for explicit Apply after its services are stopped. Cancel leaves active settings unchanged. Reveal shows app-stored secrets; a receiver cannot recover system passwords or turn a password hash into plaintext. Delete removes the named copy, not a server account or separately saved active credentials.


# Permissions and platform limits

macOS Receiver needs Accessibility permission for its installed application/runtime. Linux typing depends on the supported session/backend; Wayland may require its documented input permissions. Windows secure desktops are restricted. Android requires selecting GhostKeys Keyboard and local-network access where requested. iOS Keyboard requires Full Access for its relay; secure fields and apps can reject third-party keyboards. Network mode is not a firmware USB HID device.


# Privacy and diagnostics

Usage metrics are opt-in and best-effort. Offline collection must not delay typing or display analytics errors. Typed text, clipboard, passwords, tokens, host addresses and raw exception messages are excluded. Copy a diagnostic code rather than secrets. Never publish a QR/token or disable host-key verification to troubleshoot.


# Safe typing

Open a blank disposable field, arm the receiver, paste text in the sender, choose the countdown, then Start. Green highlighting is acknowledged text. Pause retains the cursor; Resume continues that session. Stop or Disarm interrupts playback. After a lost acknowledgement inspect the destination before restarting; do not replay blindly.


# Start here

Install the Sender on the machine containing your text, and the Receiver on the typing destination. Both must be running. Use a trusted reachable network. Keep tokens private. Desktop SSH is provided by the OS; Android Receiver includes its own SSH service. iOS Receiver uses its documented relay and keyboard extension, not an unrestricted system keyboard.


# Text editing and counters

Cut, Copy, Paste, Select all, Undo, Redo and Clear operate on the editor. Editing is blocked while playback owns a snapshot. Counts describe the editor, while transfer statistics describe acknowledged output. A correction backspace is not counted as final source text. Compare line breaks, repeated spaces and Unicode as well as word counts.


# Timing, Humanise and Batch

WPM uses five characters per word. Timing controls speed 1–800 WPM and countdown in milliseconds. Humanise controls pauses and corrected mistakes. Interval 0 disables pauses. Batch size defaults to 16 and accepts 2–128. The receiver applies pacing and Humanise without a network round trip per character. Older receivers advertising only the earlier feature remain capped at 64. Humanise values are retained when their editing controls are disabled in Batch mode.


# Troubleshooting workflow

First check reachability and IP, then the SSH port, login, forwarding destination, token and finally the typing permission/focus. A successful SSH login does not prove the receiver HTTP port is running. A VPN, client-isolated hotspot or stale IP can block local traffic. Address already in use refers to the sender local port; stop duplicate applications before changing server settings.


# Updates and testing

Save editor text, stop and disconnect before an update. Keep local source changes; do not discard them to force an update. Test exact text, pause/resume, Stop, Disarm, reconnect and profile persistence on each affected platform. Consult the current release verification record for platform-specific validation and known limits.


## GK-HOSTKEY-1014 — iOS host public key

QR v1 does not import SSH trust. Verify the SSH host public key directly on the receiver machine; enter the complete public-key line in iOS Sender Settings. A SHA256 fingerprint alone is not the public key. Missing or changed trust is separate from a bad Receiver token. Never disable host-key checking or paste a private key.
