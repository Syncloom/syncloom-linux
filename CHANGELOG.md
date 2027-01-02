# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [semantic versioning](https://semver.org/). Syncloom is a public preview until 1.0.

## [0.8.0] - 2027-01-02

- `syncloom daemon` watches the sync folder: local changes upload within seconds.

### Changed
- The command-line client moved to `syncloom-cli`. The Linux download still contains it.

## [0.6.2] - 2027-01-01

### Changed
- Downloads are many times faster where the server is not close: 16 parts of a file are fetched at once (core 0.6.2).

## [0.6.1] - 2027-01-01

### Added
- Public downloads report their progress to the link's owner (core 0.6.1).

## [0.6.0] - 2026-12-31

### Fixed
- A top-level folder shared while the client is running can be opened without restarting it.

## [0.5.0] - 2026-12-31

### Changed
- The installed version number is shown in the app.

## [0.4.2] - 2026-12-31

### Changed
- Built with core 0.4.2.

## [0.4.1] - 2026-12-31

### Changed
- Uploads are much faster: several pieces are sent at once.

## [0.4.0] - 2026-12-31

### Changed
- Built with core 0.4.0: a retried upload continues the unfinished file, and names are unique within a folder.

## [0.2.0] - 2026-12-15

### Added
- Release workflow: GitHub Actions builds the CLI and the GTK app for x86_64 and arm64 and attaches them to the release.
- Sharing uses the core's hybrid post-quantum (X25519 + ML-KEM-768) sealed box.

## [0.1.0] - 2026-11-02

First public preview.

### Added
- Command-line client (`syncloom`) with a daemon that keeps a folder in sync.
- GTK4 and libadwaita desktop app.

### Known limits
- Synced folder only; on-demand files through FUSE are not implemented.
- Authenticator apps and recovery codes only; no live stream yet.
- The GTK screens after sign-in have not been driven.
