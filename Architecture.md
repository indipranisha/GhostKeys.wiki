# Architecture

Each of the ten branches contains one Sender or Receiver role for one OS. Desktop uses Python/Tk with platform input/tray/credential adapters; Android Sender uses Kotlin/Compose, Android Receiver native Kotlin/input-method/embedded SSH components; iOS uses SwiftUI/UIKit, native SSH client code for Sender and a custom keyboard plus trusted HTTPS relay for Receiver.

Network commands carry explicit client/session identities. Receiver heartbeats report availability/arming and acknowledged text counters. Receiver-paced bounded jobs preserve key order, Humanise timing and Stop/Disarm responsiveness; uncertain acknowledgements are never replayed automatically. Character mode remains available for compatible peers.

The shared UI contract and feature matrix describe parity and native differences. UI text metrics do not alter wire cursors, focus safeguards or authentication. iOS companion setup checks and actual selected-keyboard state are deliberately distinct.
