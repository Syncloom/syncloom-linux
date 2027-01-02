# syncloom-linux

The Linux client: a sync daemon, a command-line client (`syncloom`) and a GTK4/libadwaita app. The synced folder uses an inotify watcher. FUSE on-demand files are not implemented yet.

Part of [Syncloom](https://github.com/Syncloom), a self-hosted, end-to-end encrypted file sync and key/value store. Status: **public preview (0.1)**.

Downloads are on the [releases page](https://github.com/Syncloom/syncloom-linux/releases/latest); for macOS see [syncloom-macos](https://github.com/Syncloom/syncloom-macos/releases/latest). To build the command-line client from source (Linux or macOS):

```bash
git clone https://github.com/Syncloom/syncloom-core.git
git clone https://github.com/Syncloom/syncloom-linux.git
cargo install --path syncloom-linux --bin syncloom
syncloom login https://your-domain you
syncloom daemon
```
The build needs `syncloom-core` next to `syncloom-linux`.

## Working with the other repositories

The Syncloom repositories reference each other by relative path. Clone the ones you need **side by side in one folder**, for example `syncloom-core`, `syncloom-server` and `syncloom-web` next to each other.

## License

Apache License 2.0, see [LICENSE](LICENSE).
