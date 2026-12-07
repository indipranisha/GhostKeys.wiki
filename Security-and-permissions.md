# Security and permissions

## Linux Receiver

Use an X11/Xorg session; the XTest/xdotool receiver cannot inject arbitrary input under Wayland. Run in the unlocked desktop session. Install/enable OpenSSH (`sudo systemctl enable --now ssh`) and restrict the firewall to trusted LAN SSH. Do not run the GUI as root.

## macOS Receiver

Enable System Settings → General → Sharing → Remote Login for the intended account. Grant Accessibility to the receiver’s actual Python/GUI runtime under Privacy & Security → Accessibility, then restart Receiver. Keep that runtime path stable. Allow local network access if prompted; do not expose its loopback Receiver Port publicly.

## Windows Receiver

Install/enable Windows OpenSSH Server, start sshd and allow its SSH port only on the intended private network. Run Receiver in the unlocked interactive desktop. Windows secure/UAC desktops and some elevated apps reject normal-user input; do not solve this by permanently running the app elevated.

## Android Receiver

Open header Settings → SSH account settings; choose your own app-specific username/password (12–256 characters) and SSH port (normally 8022). Save, then use the Built-in SSH oval to start the foreground server. Allow notifications and Local Network if requested. Under header Settings, enable/select GhostKeys Receiver as an input method; read Android’s keyboard warning. No root, Accessibility Service or Termux is required. Arm only for the intended target field.

## iOS Receiver

Add GhostKeys Keyboard under Settings → General → Keyboard → Keyboards and enable Allow Full Access for its network transport. Configure a trusted HTTPS relay on your Mac/Linux SSH host, allow Local Network after the foreground relay check, copy the keyboard relay settings, select the keyboard in a target field, then use Paste relay and its Network oval. Its Receiver oval controls local arming. The iPhone does not run SSH and cannot receive into secure fields or apps blocking custom keyboards.

## Linux Sender

Use a graphical session. Secret Service/gnome-keyring must be available and unlocked to remember secrets; choose memory-only credentials if unavailable. Sender does not require receiver input-injection permission.

## macOS Sender

Allow ordinary network access. Sender does not need Accessibility input permission. Verify the remote SSH host key before entering/using destination credentials; remembered secrets use Keychain.

## Windows Sender

Allow ordinary outbound SSH access. Remembered secrets use Windows Credential Manager. Keep first-host fingerprint verification enabled; use the normal desktop account.

## Android Sender

For Network, configure the receiver’s SSH account/password and token and verify its host key. For QR scanning, allow the native scanner flow if requested; manual entry always works. For Bluetooth, grant Nearby Devices/Bluetooth permissions and pair a host supporting keyboard HID. Bluetooth works without a GhostKeys Receiver app. Transport settings remain saved when modes change.

## iOS Sender

Allow Local Network for LAN receivers, Camera for QR scanning if supported, and iOS paste access only when deliberately pasting. Enter and verify the complete receiver SSH host public key through a trusted channel. Secrets use This Device Only Keychain; keep the app foreground for sending.

## Secrets and trust

Tokens/QR codes are secrets. QR never includes an SSH password. Use strong app-specific passwords, private credential stores, verified SSH host keys and valid HTTPS certificates. Do not commit passwords, signing keys, tokens or generated relay token files. No GitHub access token is required for public installation/update checks.

Disarm/Stop/input focus safeguards remain active. The iOS keyboard requires deliberate Full Access and relay import; its companion app cannot claim the keyboard’s live state. Android receiving uses its selected input method, not an Accessibility Service or root. Desktop GUIs run in the interactive normal-user session.
