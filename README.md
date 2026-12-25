# Grillad Cabin releases

This public repository publishes Windows installers for Grillad Cabin.

It contains only this README and a disabled cloud workflow. Application source stays in the private Origin repository.

Each stable GitHub Release contains:

- `GrilladCabinSetup.exe`
- `GrilladCabinSetup.exe.sha256`
- `release-metadata.json`
- release notes

The installed app checks `https://api.github.com/repos/fredrikgrill/grillad-cabin-releases/releases/latest` with no token.

Releases are built on Windows and published with GitHub CLI. Do not upload source code, private keys, credentials, or development files.

Do not publish ordinary development commits. Only stable `MAJOR.MINOR.PATCH` versions may be published.
