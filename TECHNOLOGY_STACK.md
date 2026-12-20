# Termiverma technology stack

**Version 0.6.19 · Direct for macOS and Linux**

Termiverma is a desktop terminal for network engineers. A React interface
displays terminal output and file listings. A native Rust backend manages the
connections, runs local processes and transfers files.

## Desktop and terminal

| Component | Technology | Role |
| --- | --- | --- |
| Desktop application | Tauri 2 | Creates native windows and connects the interface to Rust through a permission-controlled command API. |
| Interface | React 19, TypeScript, CSS, Lucide | Renders tabs, split workspaces, inventory, file panels and settings in the system WebView. |
| Terminal emulator | xterm.js with Fit, Search and Serialize add-ons | Displays terminal output, adjusts the grid to each pane, searches scrollback and preserves terminal content during window transfers. |
| Session management | Rust, Tokio, portable-pty | Handles asynchronous network I/O and connects local shells to pseudo-terminals. |
| Build tools | Cargo, Vite, Node.js and npm | Compile the native application and bundle the interface before distribution. |

## How connections and file transfers work

**SSH** uses the Rust library `russh`. Direct builds consult the system OpenSSH
client for supported configuration settings. Termiverma handles the handshake
and checks host keys against its own trust store. When an SSH connection goes
through a bastion, Termiverma verifies both the gateway and the destination.

**Files** opens a separate SSH connection for each SFTP panel. The built-in
SFTP v3 client needs no interactive shell on the server. When you copy a file
between two servers, the Rust backend streams it through your computer in
chunks. The transfer uses bandwidth on both connections and needs no full
local copy.

**Telnet** uses the system `telnet` client for manual direct sign-in and a
built-in client for direct sign-in with a saved account. With a bastion, the
gateway runs the Telnet client. The Telnet leg carries data in plaintext.

## Local data

- **SQLite** via `rusqlite` stores the device inventory, application settings,
  local snippets and connection history. Cached inventory and snippets remain
  available offline.
- **Vault** uses Argon2id for key derivation and XChaCha20-Poly1305 for
  authenticated encryption of saved secrets. Account names and usernames are
  stored separately. Keep passwords and tokens out of snippet text.
- **Terminal Logs** start disabled. When enabled, Termiverma encrypts recordings
  using a key managed by Vault. A recording can include sensitive text printed
  by the remote device. Exported text files are unencrypted.

## Integrations

| Feature | How it works |
| --- | --- |
| NetBox | A Rust HTTP client (`reqwest` with `rustls`) reads inventory from the NetBox API over HTTPS and refreshes a local cache. |
| Git snippets | The installed Git client fetches repositories over HTTPS. Termiverma reads YAML snippets and preserves their folder structure. |
| Factory (Pro) | A local job queue runs snippets over independent SSH connections or invokes an installed `ansible-playbook`. Supported Ansible transports include built-in SSH and Network CLI through libssh. |

## Distribution

The Tauri updater verifies signed updates for eligible Direct builds on macOS
and Linux. The separate Mac App Store build uses Apple's App Sandbox and its
own data container. Apple manages updates for that channel. The Store build
excludes Direct licensing and Factory.

[Download Termiverma](https://github.com/zaverma/termiverma-releases/releases/latest)
· [Third-party notices](THIRD_PARTY_NOTICES.txt)

Termiverma is proprietary software. Copyright © 2026 zaverma. All rights reserved.
