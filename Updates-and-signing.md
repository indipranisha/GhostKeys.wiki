# Updates and signing

About checks public GitHub for updates; a confirmed newer version adds a dot. A check does not install files. Desktop updates fetch an official isolated role snapshot while preserving edited source, untracked files and local commits. An older updater can require the fresh role installer once. Windows/Linux/macOS click installers create a new source cache.

Android official upgrades must keep the package ID and original signing certificate; APK digest/version/package/signature checks precede the system installation confirmation. Preview identities are separate and do not migrate automatically. Owner private keys/passwords are never distributed.

The iOS GitHub IPAs use Apple Development/Personal Team signing for registered test hardware. Free Personal Team profiles expire seven days after issuance; see each package’s embedded profile and SIGNED_INSTALL.md for its exact expiry. GitHub hosting does not extend it. Paid development profiles also expire; TestFlight builds last up to 90 days. App Store distribution avoids development-profile refresh for installed apps but requires Apple review. There is no silent GitHub self-replacement on iOS.

[Apple Personal Team rules](https://developer.apple.com/help/account/basics/about-your-developer-account) · [Provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles) · [TestFlight](https://developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers)

Before installing, verify SHA256SUMS.txt and read the release’s SOURCE_COMMITS/CI_VERIFICATION evidence. Native vendor signing/notarization is not claimed for desktop online setup packages.
