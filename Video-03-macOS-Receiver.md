# Set up the macOS Receiver

[All videos](Video-Library) · [Project website](https://ghostkeys.prateekdubey.in/)

**28 seconds** · illustrated walkthrough

[Watch/download MP4](https://raw.githubusercontent.com/indipranisha/GhostKeys/6cf276bcf1d0fa936aa58a65bc62dde7172cdf62/docs/video-library/03-macos-receiver/03-macos-receiver.mp4) · [GIF](https://raw.githubusercontent.com/indipranisha/GhostKeys/6cf276bcf1d0fa936aa58a65bc62dde7172cdf62/docs/video-library/03-macos-receiver/03-macos-receiver.gif) · [Captions (SRT)](https://raw.githubusercontent.com/indipranisha/GhostKeys/6cf276bcf1d0fa936aa58a65bc62dde7172cdf62/docs/video-library/03-macos-receiver/03-macos-receiver.srt) · [Captions (VTT)](https://raw.githubusercontent.com/indipranisha/GhostKeys/6cf276bcf1d0fa936aa58a65bc62dde7172cdf62/docs/video-library/03-macos-receiver/03-macos-receiver.vtt)

![Set up the macOS Receiver](https://raw.githubusercontent.com/indipranisha/GhostKeys/6cf276bcf1d0fa936aa58a65bc62dde7172cdf62/docs/video-library/03-macos-receiver/03-macos-receiver.gif)

## Instructions

Remote Login, Accessibility and the correct focused app.

## 1. Enable Remote Login

- Open System Settings → General → Sharing.
- Enable Remote Login for your account.
- Use that account on the Sender.

Use the SSH port your Mac is actually listening on.

## 2. Grant Accessibility

- Open Privacy & Security → Accessibility.
- Allow the Receiver’s actual GUI runtime.
- Restart GhostKeys Receiver afterward.

The Python / GUI runtime may need the permission.

## 3. Focus a supported text field

- Keep the Mac unlocked.
- Focus a plain editor for the first test.
- Arm the Receiver for that target.

Secure login and firmware screens are unsupported.

## 4. Check the exact output

- Send repeated spaces and two lines.
- Compare source and received text.
- Review autocorrect if the text changes.

Host autocorrect and formatting can transform input.

**Allow access. Restart. Focus.** Keep the Receiver runtime path stable.
