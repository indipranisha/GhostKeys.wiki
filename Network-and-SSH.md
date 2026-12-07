# Network and SSH

Use a trusted LAN. Sender → SSH host authenticates a real SSH account and verified host key, forwards only the configured loopback Receiver Port, then authenticates GhostKeys with a separate receiver token. SSH Port, local tunnel port and Receiver Port are distinct. Desktop SSH commonly uses 22; Android’s built-in server defaults to 8022; GhostKeys Receiver usually uses 8765. Match the values actually displayed in each app. Never expose the loopback receiver HTTP service publicly.

For desktop receivers, use the OS SSH account. Android Receiver has a built-in SSH server with an app-specific username/password configured under Settings → SSH account settings; Termux is unnecessary. iOS Receiver uses the SSH account on a separate trusted Mac/Linux HTTPS relay host, not an iPhone SSH account.

A hotspot can isolate clients even when both devices show the same SSID. Guest Wi-Fi, VPN kill switches and per-app Local Network permissions may prevent access. Establish reachability and test the SSH port before changing GhostKeys credentials. Do not weaken host-key, TLS or forwarding restrictions to fix a routing problem.

QR v1 imports only IPv4/username/token. It does not contain passwords or ports; check SSH/Receiver ports manually after importing. Desktop Receivers provide a QR IPv4 override when automatic discovery is ambiguous.

A normal USB cable between laptop host ports is not a USB HID keyboard. A USB debugging port-forward is a developer transport, not Wi-Fi or USB keyboard emulation.
