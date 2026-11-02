# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [semantic versioning](https://semver.org/). Syncloom is a public preview until 1.0.

## [0.1.0] - 2026-11-02

First public preview.

### Added
- Command-line client (`syncloom`) with a daemon that keeps a folder in sync.
- GTK4 and libadwaita desktop app.

### Known limits
- Synced folder only; on-demand files through FUSE are not implemented.
- Authenticator apps and recovery codes only; no live stream yet.
- The GTK screens after sign-in have not been driven.
