# CUSTORY Releases

This repository contains CUSTORY release assets and electron-updater metadata only.

- Windows installer assets are published through GitHub Releases.
- Do not commit source code, customer data, databases, logs, credentials, or signing certificates.
- Releases must be signed and verified before enabling automatic updates.
- The current application keeps automatic update checks disabled by default.

## Release asset contract

Each Windows release must include:

- `CUSTORY-<version>-Setup.exe`
- `latest.yml`
- The corresponding `.blockmap` when generated

The release must not be a draft when it is intended for client update checks.
