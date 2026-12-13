# Release and validation

**iOS Sender and Receiver 2.5.1 are hardware-tested for the documented exact-text workflows** on an iPhone 16 Pro (11 December 2026). See [iOS hardware validation](iOS-Hardware-Validation) for evidence, transport boundaries, cleanup and remaining limitations. Development signing restrictions and expiry still apply.

Current coordinated release: **2.6.0**. [Release notes and download packages](https://github.com/indipranisha/GhostKeys/releases/tag/v2.6.0).

The release includes SOURCE_COMMITS.json, CI_VERIFICATION.json, LOCAL_VERIFICATION.json, package/signing checks and SHA256SUMS.txt. These distinguish current native CI, local/simulator checks, reused unchanged-code results and older physical-device evidence. Never interpret a simulator build or artifact hash as full physical hardware certification.

[Version 2.6.0 changes and limits](Release-2.6.0) · [Installation chooser](Home) · [Troubleshooting](Help-and-error-codes).

Android APKs retain the original production certificate. iOS development-signed IPAs remain registered-device and expiring; publishing does not make them permanent or generally installable. Desktop packages are online/source installers; Mac setup PKGs are unsigned bootstrap packages. Follow the platform-specific guide and verify hashes.

Version 2.6.0 adds CLI distributions and refreshes coordinated versions. Earlier iOS 2.5.1 physical results retain their date and scope; no new physical-device certification is implied. See the release execution report for fresh CI, package/signature verification, measured CLI tests and remaining limits.

[Post-release verification receipt — immutable release](Release-2.6.0-Verification)
