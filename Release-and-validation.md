# Release and validation

Current coordinated release: **2.5.0**. [Release notes and download packages](https://github.com/indipranisha/GhostKeys/releases/tag/v2.5.0).

The release includes SOURCE_COMMITS.json, CI_VERIFICATION.json, LOCAL_VERIFICATION.json, package/signing checks and SHA256SUMS.txt. These distinguish current native CI, local/simulator checks, reused unchanged-code results and older physical-device evidence. Never interpret a simulator build or artifact hash as full physical hardware certification.

[Version 2.5.0 changes and limits](Release-2.5.0) · [Installation chooser](Home) · [Troubleshooting](Help-and-error-codes).

Android APKs retain the original production certificate. iOS development-signed IPAs remain registered-device and expiring; publishing does not make them permanent or generally installable. Desktop packages are online/source installers; Mac setup PKGs are unsigned bootstrap packages. Follow the platform-specific guide and verify hashes.
