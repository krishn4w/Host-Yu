# Host-Yu release checklist

## Repository

Keep private until the owner approves publication. Transfer the complete source and original screenshots from the launch kit; retain third-party notices. Choose a project license before describing the project as open source.

Description: Android localhost server and code workspace for HTML and Python.

Suggested topics: android, localhost, python, flask, code-editor, local-development.

## Build and sign

The complete local kit builds with JDK 17, Gradle 8.9, Android SDK 35, Build Tools 35.0.0 and Python 3.11. Run `gradle assembleRelease` after transferring the source. The release output is `app/build/outputs/apk/release/app-release-unsigned.apk`.

Sign the separately delivered aligned APK using your own release key with Android apksigner, then verify the signature and compute a new SHA-256 for the exact signed APK. Never commit keys, passwords or signing configuration. Back up the signing key securely.

## Phone checks

Install the signed production APK on an arm64 Android 8+ device. Test all themes, nested website imports, start/stop and response checks, Python console input/output, trusted Flask sample, workspace export, compatible file viewers, GitHub support and both policy pages. Test APK import rejection. The Host-Yu Files preview uses a different app ID; export its projects before replacing or uninstalling it.

## Publication

- [ ] Complete source, notices and HD screenshot gallery uploaded.
- [ ] Signed APK verified and installed.
- [ ] Physical phone acceptance checks completed.
- [ ] Owner approves public launch.
- [ ] Create release tag v1.0.0 and attach the signed Host-Yu-1.0.0-arm64.apk and its SHA256SUMS.txt.

Do not publish an unsigned APK, private network addresses, secrets or invented test results. No public tunneling or Java execution is offered.
