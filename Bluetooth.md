# Android Bluetooth HID sending

Only Android Sender currently offers Bluetooth mode. Choose Network/Bluetooth in Settings; switching mode retains each configuration. Grant Nearby Devices permissions, pair the target and confirm it accepts keyboard HID. The sender must keep its HID profile registered; some phone/host/OEM combinations reject it. Android emulator checks do not certify physical radio pairing.

The target sees a Bluetooth keyboard HID profile rather than a network GhostKeys Receiver. A receiver app, SSH password and token are not used for Bluetooth. Host keyboard layouts and OS input policy still apply; Bluetooth does not guarantee firmware/secure-login support. Network receiver-acknowledged delivery and Bluetooth report submission have different guarantees. Inspect text after a disconnect rather than replaying automatically.

No USB HID option is shipped. Other Sender platforms currently use Network (SSH); do not advertise Bluetooth for them.
