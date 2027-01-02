# syncloom-linux

The GTK4/libadwaita desktop app for Linux (`syncloom-gtk`). The command-line client lives in [syncloom-cli](https://github.com/Syncloom/syncloom-cli); the [Linux download](https://github.com/Syncloom/syncloom-linux/releases/latest) contains both. The app syncs the folder when you press Sync; for continuous sync, run `syncloom daemon`. FUSE on-demand files are not implemented yet.

Part of [Syncloom](https://github.com/Syncloom), a self-hosted, end-to-end encrypted file sync and key/value store. Status: **public preview**.

To build the app, clone `syncloom-core`, `syncloom-cli` and `syncloom-linux` side by side, then run `cargo build --release --features gtk` in `syncloom-linux` (needs GTK 4.12 and libadwaita 1.5 development packages).

## Working with the other repositories

The Syncloom repositories reference each other by relative path. Clone the ones you need **side by side in one folder**, for example `syncloom-core`, `syncloom-server` and `syncloom-web` next to each other.

## License

Apache License 2.0, see [LICENSE](LICENSE).
