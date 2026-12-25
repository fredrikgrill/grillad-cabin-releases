# Grillad Cabin releases

This public repository publishes Windows installers for Grillad Cabin.

It contains only the release workflow and this README. Application source stays in the private Origin repository.

Each stable GitHub Release contains:

- `GrilladCabinSetup.exe`
- `GrilladCabinSetup.exe.sha256`
- `release-metadata.json`
- release notes

The installed app checks `https://api.github.com/repos/fredrikgrill/grillad-cabin-releases/releases/latest` with no token.

The workflow reads the private source with a short-lived Origin installation token. It does not store that token. The required GitHub Actions secrets are `ORIGIN_APP_ID`, `ORIGIN_INSTALLATION_ID`, and `ORIGIN_APP_PRIVATE_KEY`.

Do not publish ordinary development commits. Only stable `vMAJOR.MINOR.PATCH` tags, or the manual workflow with a stable version, may publish a release.
