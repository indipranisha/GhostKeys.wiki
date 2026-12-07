# Fix Network connection errors

[All videos](Video-Library) · [Project website](https://ghostkeys.prateekdubey.in/)

**28 seconds** · illustrated walkthrough

[Watch/download MP4](https://raw.githubusercontent.com/indipranisha/GhostKeys/6cf276bcf1d0fa936aa58a65bc62dde7172cdf62/docs/video-library/07-network-errors/07-network-errors.mp4) · [GIF](https://raw.githubusercontent.com/indipranisha/GhostKeys/6cf276bcf1d0fa936aa58a65bc62dde7172cdf62/docs/video-library/07-network-errors/07-network-errors.gif) · [Captions (SRT)](https://raw.githubusercontent.com/indipranisha/GhostKeys/6cf276bcf1d0fa936aa58a65bc62dde7172cdf62/docs/video-library/07-network-errors/07-network-errors.srt) · [Captions (VTT)](https://raw.githubusercontent.com/indipranisha/GhostKeys/6cf276bcf1d0fa936aa58a65bc62dde7172cdf62/docs/video-library/07-network-errors/07-network-errors.vtt)

![Fix Network connection errors](https://raw.githubusercontent.com/indipranisha/GhostKeys/6cf276bcf1d0fa936aa58a65bc62dde7172cdf62/docs/video-library/07-network-errors/07-network-errors.gif)

## Instructions

Identify reachability, SSH and Receiver forwarding separately.

## 1. Timeout or No route to host

- Confirm the receiver’s current IP.
- Check that the local network is reachable.
- Review VPN, guest Wi-Fi and isolation.

Check local access without disabling all protection.

## 2. Connection refused

- Check the SSH service is running.
- Check the actual listening SSH port.
- Check the host’s specific firewall rule.

Common examples: desktop 22, Android built-in 8022.

## 3. SSH works, Receiver unavailable

- SSH Port and Receiver Port differ.
- Keep the Receiver app running.
- Check its loopback forwarding destination.

The Receiver Port commonly uses 8765.

## 4. Administratively prohibited

- Inspect the SSH forwarding policy.
- Allow only the needed loopback service.
- Keep SSH host-key verification enabled.

Do not enable unrestricted forwarding as a shortcut.

**Find the failing layer first.** A successful ping does not prove SSH is reachable.
