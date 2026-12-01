# Synera releases

This repository hosts Windows installers for Synera. The first release is in preparation; no installer is advertised as available until it has been built and tested.

## Release channel

The installed browser checks `https://github.com/poopyscoopdy/synera-releases/releases/latest/download/release.json` for an increasing release sequence. Each published release must include `release.json`, `release.json.sig`, and `SyneraSetup-<sequence>.exe`. The manifest signature is checked with the publisher public key embedded in the installer; the installer length and SHA-256 must match. Publish the assets together after clean-machine testing. Do not publish private signing keys, provider credentials, browser profiles, or development backups.

## First release

The planned first Windows developer preview is based on V55. It is not a security-audited production release. Provide corresponding modified source, upstream revision, licensing notices and release notes with each binary distribution. Verify installation, account sign-in, Nyx, Gecko and Blink, and an update from one signed build to the next before inviting general users.

[Release downloads](https://github.com/poopyscoopdy/synera-releases/releases)
