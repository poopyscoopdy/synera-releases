# Synera Windows release channel

This repository hosts public, tested Synera Windows installers only. The V53 release builder and Cloud Activation Kit provide the publisher tools. No release is active until a real installer and its signed manifest have been published and tested.

## Release assets

For sequence N, publish a GitHub Release tagged `vN` with exactly these update assets:

- `SyneraSetup-N.exe`
- `release.json`
- `release.json.sig`

The stable updater manifest URL is `https://github.com/poopyscoopdy/synera-releases/releases/latest/download/release.json`. Use an increasing sequence and keep the same offline RSA signing key and repository. Do not overwrite previously published releases. Prefer the Cloud Activation Kit's `publish_release.py` to manually uploading files; it checks the configured repository, key and installer sequence metadata before publishing. A new installer must already include the update configuration and GitHub redirect-compatible updater.

## Privacy and safety

Never upload a personal profile, browser history, cookies, passwords, API keys, Firebase Admin credentials, publisher private signing keys, or development folders. Only distribute installers built by the release builder from clean staged application files. Keep user data outside the program directory, in `%LOCALAPPDATA%\SyneraPreview\GeckoProfile`. Do not delete or reset that directory during normal updates. The updater checks RSA signatures, SHA-256, length and sequence, and waits until installed browser processes close. It uses full installers; automatic rollback and differential updates are not implemented. Authenticode signing is separate. Use a disposable Windows profile or VM to test first installation, a second real release, profile persistence, tampered downloads, and failed installations before public distribution.

Do not upload an unsigned manifest or publish placeholder binaries. The GitHub repository is public; the private cloud backend belongs in the separate synera-cloud repository.
