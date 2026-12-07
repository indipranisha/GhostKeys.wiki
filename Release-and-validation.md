# Release and validation

Current coordinated version: **2.4.0**, mobile build **2004000**. [Release packages and checksums](https://github.com/indipranisha/GhostKeys/releases/tag/v2.4.0). Source and tests are scoped per role; documentation-only changes may reuse unchanged code tests with the tested and release revisions recorded; see SOURCE_COMMITS.json and CI_VERIFICATION.json attached to the release. Prior 2.3.1 results are historical and reused only where code/dependencies/conditions remain valid.

New checks cover editor/count/rate parity, desktop clipboard/UI controls, Android Receiver telemetry, iOS release discovery, relay protocol/local arming, builds/lint and role installation/document links. Simulator/CI evidence is not a claim of all physical hardware passing. Newly changed 2.4.0 iOS UI requires fresh physical coverage; core prior typing evidence remains documented separately. Desktop online/source packages, signed Android APKs and registered-device iOS development IPAs have different distribution guarantees.

[Release workflow](https://github.com/indipranisha/GhostKeys/blob/sender-linux/RELEASE_WORKFLOW.md) · [Latest role test report](https://github.com/indipranisha/GhostKeys/blob/sender-linux/TEST_REPORT.md).
