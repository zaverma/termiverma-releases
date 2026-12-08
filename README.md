# Termiverma

**SSH, Telnet and local terminals for network engineers on macOS and Linux.**

[Download the latest release](https://github.com/zaverma/termiverma-releases/releases/latest)
· [All releases](https://github.com/zaverma/termiverma-releases/releases)
· [Website](https://zaverma.com)

Termiverma brings terminal sessions, device inventory, saved accounts and command
snippets into one desktop workspace. Split terminals, connect through an SSH
bastion, keep an offline inventory and reuse command libraries. **Factory for
Pro** runs snippets or local Ansible playbooks against selected devices, with a
queue, per-device results and cancellation.

**Source features covered: 0.6.12.**
Available installers and their release notes are listed on the
[release page](https://github.com/zaverma/termiverma-releases/releases/latest).

This repository distributes application binaries, update metadata and release
notes. Termiverma is proprietary commercial software by **zaverma**; its source
code is not distributed here.

## What's new in 0.6.12

- **Factory logs:** readable Ansible device names, more useful personal-log empty
  states and clear navigation between general and device output. Protected
  `no_log` details remain hidden, and ordinary command output avoids duplicates.
- **Factory preparation:** unlock Vault before reviewing or enqueueing jobs that
  need saved credentials. A later Vault lock requires a fresh review. Duplicate
  manual Refresh controls are removed; automatic updates continue.
- **Snippet trust:** an off-by-default, reviewed per-job choice can save unknown
  target SSH keys. Changed/revoked keys and trust-store failures remain blocking;
  bastions require prior trust and Ansible does not receive this choice.
- **Network CLI:** Compatible now offers group1-SHA1 after modern KEX and
  group14-SHA1. Strict excludes the legacy additions; host-key verification and
  explicit failure for unsupported libssh profiles remain required.
- **macOS interface:** consistent control/dialog/menu rounding and a shared
  New window / Lock capsule. This stage changes shapes only; glass effects
  remain planned. Vault lock reasons move to an icon tooltip available by hover
  or keyboard focus. Unexpected Vault locking remains under investigation.

Shared Factory and Vault changes cover macOS and Linux. Linux retains its
existing shapes and toolbar placement; its Local GLib/GIO/AppImage investigation
is still planned. Installers are built separately for each platform and are
available only when listed in Releases. Source validation and visual snapshots
do not replace native/device acceptance. Minicom losing output after a
terminal/Snippets resize remains deferred.

## At a glance

| Feature | What you can do |
| --- | --- |
| **Terminals** | Connect over SSH or Telnet, open local shells, search output and manage separate Connections / Local tab groups. |
| **Workspaces** | Combine up to four terminals in columns, rows or a 2×2 grid; resize, detach and move live sessions between windows. |
| **SSH bastion** | Assign an inventory host as a gateway and save SSH/Telnet routes per device or choose a gateway in Quick Connect. |
| **Hosts and NetBox** | Search local devices and an offline NetBox cache, filter and group inventory, customize role colors and save your table layout. |
| **Accounts** | Reuse password or SSH-identity accounts; keep secret material in encrypted Vault and non-secret definitions independently. |
| **Forgot password** | Reset managed secrets after explicit confirmation while retaining available names, logins, links and configuration. |
| **Snippets** | Organize commands in nested folders or sync multiple read-only Git libraries, with optional background refresh. |
| **Factory — Pro** | Run reviewed SSH snippet jobs or local Ansible playbooks, track progress and search saved device results. |
| **Terminal Logs** | Opt in to local session recording and read-only playback, with configurable retention. Recording starts **off**. |
| **Application logs** | Enable optional Debug Mode for bounded local diagnostics and lock reasons, separate from terminal output. |
| **Appearance** | Use English or Ukrainian, Light / Dark / System appearance, adjustable terminal text size, palettes and custom word highlighting. |
| **Updates** | Check for signed in-app updates on supported macOS bundles and Linux AppImages. |

## Screenshots

Screenshots from Termiverma **0.6.7** on macOS use a separate demonstration
profile with fictional devices and login names. IP addresses come from ranges
reserved for documentation.

![Hosts catalogue showing fictional device names, addresses, usernames and statuses](assets/screenshots/01-hosts.jpg)

| Quick Connect | Device settings |
| --- | --- |
| ![Quick Connect with a demonstration SSH address and username](assets/screenshots/04-quick-connect.jpg) | ![Cisco IOS device settings with the Inventory platform used by Ansible](assets/screenshots/02-device-platform.jpg) |
| **Snippets library** | **Custom highlighting** |
| ![Read-only diagnostic snippets organized in folders](assets/screenshots/03-snippets.jpg) | ![The dl-sw rule using Whole fragment highlighting](assets/screenshots/05-highlighting.jpg) |

<details>
<summary>Український інтерфейс</summary>

![Каталог демонстраційних пристроїв українською](assets/screenshots/01-hosts-uk.jpg)

![Налаштування демонстраційного пристрою Cisco IOS українською](assets/screenshots/02-device-platform-uk.jpg)

</details>

## Features in detail

### Connections and Workspaces

- Connect from Quick Connect, Hosts or connection history. Typed addresses are
  used as entered, with an IP's CIDR suffix removed before connecting. Inventory
  suggestions are selected explicitly; they never replace your address silently.
- SSH negotiates modern algorithms first and includes compatibility support for
  supported older network equipment. Host-key verification is mandatory: first
  use asks for trust, and changed keys require review of both fingerprints and
  explicit acceptance before authentication.
- Use password, keyboard-interactive, saved SSH identities, supported local
  identity-file or SSH-agent authentication. Import OpenSSH Ed25519/RSA/ECDSA
  keys, including encrypted OpenSSH, or unencrypted PEM in **Accounts → SSH
  identities**, then select an identity in an account. One identity can serve
  multiple usernames. A rejected selected key never silently falls back to
  another key, agent or password.
- Mark an inventory host as an **SSH jump host / bastion** and assign it to
  other hosts, or choose a gateway in Quick Connect. A route uses one SSH gateway;
  the destination keeps its own SSH/Telnet protocol, port and account.
- Select a saved password account for direct or routed Telnet. The confirmation
  names the destination and warns that the Telnet leg is unencrypted. Manual
  sign-in is available for devices that use custom prompts.
- Drag a tab onto another terminal's edge to create a Workspace. Hold the active
  tab over a different tab to reveal its terminal before dropping. Up to four
  panes support columns, rows and a **2×2** grid. Resize boundaries, detach a pane
  into an ordinary tab or move individual terminals between application windows
  while retaining the live connection and output.
- Reorder or rename tabs, duplicate a connection from its context menu, choose
  remote-tab title formats, search output and reconnect ended sessions.
  Duplicate opens an independent session. Local terminals open a shell in your
  home directory.
  Switching Connections / Local retains running sessions. Closing a window ends
  its sessions; sessions in other windows continue.
- Customize terminal palettes and highlighting for network addresses, URLs and
  hostnames. Add literal word, phrase and symbol rules with custom colors, case
  sensitivity and priority. Choose **Match** for literal text or **Whole fragment**
  to color the entire non-whitespace fragment containing the rule, including
  punctuation and port names. Existing rules default to Match; phrases with
  spaces use Match. Changes apply to open terminals and refresh while scrolling
  through history. Unusually long fragments whose match lies outside the
  bounded inspected context may remain unhighlighted in the visible area.
- Set terminal text size from **8 to 32 px** in **Settings → Terminal**, with a
  preview and reset. Open terminals and Workspace panes update without reconnecting.
  Keep independent palettes or enable **Follow application theme** and select
  Light/Solarized Light and Dark/Solarized Dark profiles, including custom colors.
- Tab indicators show **green** for a ready terminal, **orange** for connection,
  required action or an ended session offering Reconnect/Restart, and **red** for
  a connection failure. Tooltip text explains the state. Workspace status gives
  errors priority, then waiting panes, and turns green when all panes are ready.
- macOS uses rounded tabs with small close buttons shown on hover or keyboard
  focus and a neutral circular background under the close pointer. Inactive tab
  hover changes the background without adding an outline. Controls, dialogs and
  menus have consistent rounding; New window and Lock share a compact capsule.
  Glass/transparency effects remain planned. Linux provides
  minimize, maximize/restore and close controls, plus mouse-wheel and horizontal
  trackpad scrolling for overflowing tab lists.
- Choose the preferred browser for NetBox pages and external links in Settings.
  Connection errors can be expanded and copied for troubleshooting.

### Hosts and read-only NetBox inventory

- Search, filter, group and sort devices; inspect their details in a side panel.
  Resize the Inspector from the transparent gap beside the table, or focus its
  separator and use the arrow keys.
  Expand filters and grouping from **Filters**, choose visible **Columns** and
  switch between Compact / Comfortable density. Column order, manually resized
  widths and density are remembered. Automatic columns fit displayed content
  and share unused width evenly.
- Sync one NetBox source using Primary IP, with role/status filters, an address
  preference and available Site Group / Region hierarchy. Keep the last complete
  cache available offline. Refreshes preserve local connection and account
  overrides and never write inventory changes back to NetBox.
- See the saved role filter and use **Load roles** or **Refresh roles** to fetch
  available roles. Saved role names are available offline. Resume manual Sync
  after Vault unlock. Optional background refresh starts disabled, pauses while
  the app or Vault is locked, and preserves the cache if a refresh fails.
- Choose a default account, select an account per device or sign in manually.
- Assign local display colors to device roles. Colors appear in role badges,
  groups and Device Inspector without changing the role name or NetBox data.

### Encrypted Vault and command snippets

- Store account passwords, imported SSH private keys/passphrases and integration
  tokens in a locally encrypted Vault. Non-secret account/identity definitions
  are stored independently in a private local catalogue. Application lock and
  Vault have configurable inactivity timeouts.
  Turning off the UI lock keeps Vault encrypted at rest.
  The persistent header lock uses an open/closed icon for its current action;
  it opens the existing unlock flow and offers Vault setup on a new installation.
  Unlock screens expose the most recent lock reason/time through the lock icon's
  hover or keyboard-focus tooltip.
- Imported keys keep their original bytes and encryption inside Vault; the
  original file is unchanged. Passphrases are requested when needed unless
  explicitly saved. Shared identity replacement retains account references;
  an identity cannot be deleted while an account still references it.
- **Forgot password?** is available on the startup lock screen, in Unlock Vault
  and in **Settings → Security**. Native verification uses macOS Touch ID/system
  password, Windows Hello desktop interop on Windows 11+, or the current user's
  Linux Polkit authentication. Only actual unavailability offers a separately
  labelled option with two confirmations. Cancel, denial and errors do not
  silently authorize reset. Termiverma does not collect an OS password, run as
  root or install a privileged helper.
- Reset deletes all Termiverma-managed passwords, integration tokens, imported
  private keys and saved key passphrases. Available account/identity names,
  usernames and links, inventory/groups, integration URLs/configuration, offline
  caches, history, snippets, trusted host keys and preferences remain. Accounts
  are marked as needing credentials; external key files and system Git credentials
  are untouched. Active/queued Factory work and pending credential operations
  stop; established interactive terminals stay open.
- Unlock a legacy v1–v3 Vault once to migrate its encrypted definitions to v4.
  Without that unlock, unknown account names/logins cannot be reconstructed;
  the reset warning explains this limitation. Older applications cannot open
  v4. Backups need both `credentials.vault` and `credential-catalog.sqlite` from
  the Vault directory. Reset is irreversible and creates no automatic secret backup.
- Create local snippets in nested folders or sync multiple public/private HTTPS
  Git repositories. Git credentials or a Vault-stored access token can be used.
  Repository directory structure and the offline cache are preserved. Removing
  a repository from Termiverma does not delete its remote repository.
- Enable optional background Git refresh with a saved timer in **Settings →
  Integrations → Git Sync**. It starts disabled, pauses while the application is
  locked and waits for Vault unlock when a saved repository token is needed.
- Run a command explicitly from the library or the resizable Snippets panel.
  Library **Run in terminal / Copy** actions sit above the command preview and
  scroll normally with it, without covering commands.
  **Protected** snippets require confirmation of the target and final command
  before each run. Syncing or selecting a snippet does not execute it. Git sync
  is read-only; publishing snippets from the app is outside its scope.

### Factory — Pro automation

- Select Inventory devices and an existing snippet or local YAML playbook.
  Review the exact commands/resource, targets and execution settings before
  confirming the run. Factory requires a valid Pro license with **Factory** access.
  Compact selection/resource cards open full selection and read-only previews;
  execution uses a device-status workspace with a separate Live log.
  When saved target/bastion credentials are needed, unlock Vault before native
  preparation and enqueue. Locking after review requires a fresh review and
  confirmation; cancelling unlock does not create a job.
- By default, first connect to each target interactively to review and trust its
  SSH host key. Snippet jobs offer **Trust unknown SSH host keys**, off by default
  and frozen into each job's review. It may atomically save only an unknown target
  key from the live handshake before requesting credentials. Changed/revoked
  keys and trust-store failures remain blocking. Bastions require prior trust;
  Ansible does not support this choice. A saved first key remains trusted after
  a later authentication failure or cancellation.
- Jobs use an application-wide FIFO queue, with one active job at a time.
  Configure concurrent devices and Ansible forks from **1 to 20** (default **5**),
  connection/command timeouts and the Ansible job timeout in Settings.
- Snippet jobs create **independent SSH connections**, leaving your interactive
  terminals available. Supported CLI profiles include Cisco IOS / IOS XE /
  NX-OS / ASA and MikroTik RouterOS. One inventory SSH bastion is supported for
  snippet jobs.
- Snippet jobs support Vault SSH identities. Encrypted keys require a remembered
  passphrase because background jobs do not open an interactive passphrase prompt.
- Commands run in order with prompt-based completion. A command and its following
  blank rows are sent together as explicit Enter input before waiting for the
  next prompt. Ordinary CLI errors stop the target by default. Explicitly choose
  **Continue after CLI errors** before review to send the remaining commands;
  any observed error still results in failure. Paging, access/connection failures,
  additional credentials, timeouts and insufficient input still stop the target;
  the app does not invent confirmation responses. This choice does not change
  Ansible's execution rules.
- Ansible runs on your computer using an installed **`ansible-playbook`**.
  Settings can detect it or use an explicit executable path. Map each inventory
  platform to a supported connection plugin; Network CLI also requires an
  explicit Ansible network OS, such as `cisco.ios.ios`.
- Supported Ansible connections are **`ansible.builtin.ssh`** and
  **`ansible.netcommon.network_cli` through libssh**. Network CLI saved passwords
  work with ansible-core **2.18 / 2.19**; builtin SSH saved passwords require
  **2.19**. Network CLI also supports one unencrypted identity file, but not
  agent-only authentication, encrypted-key passphrases, MFA or `enable`/`become`.
  Ansible routes through a bastion are not supported.
  Imported Vault key accounts are currently rejected explicitly by Ansible;
  its supported external unencrypted identity-file path remains separate.
- Factory Network CLI follows the application's SSH policy. **Compatible**
  prefers modern algorithms, followed by group14-SHA1 then group1-SHA1, with
  `ssh-rsa` and HMAC-SHA1 for supported older devices. **Strict** excludes these
  legacy additions. Both profiles exclude CBC, MD5 and 3DES; verification of the
  device key remains required. Unsupported libssh profiles fail explicitly
  without a weaker retry or alternate authentication/plugin fallback.
- For Cisco IOS playbooks, install **`ansible.netcommon`**, **`cisco.ios`** and
  **`ansible-pylibssh 1.4.x`** in the environment used by the selected Ansible
  executable. Termiverma does not install Ansible, collections or Python packages
  automatically. See local Ansible setup in [English](ANSIBLE_SETUP.md) or
  [Ukrainian](ANSIBLE_SETUP.ua.md) for macOS/Linux installation, verification
  and a first Cisco playbook.
- View progress, connection results, readable device output and cancellation
  from Factory or its activity indicator. Ansible output uses readable names and
  addresses from the reviewed job; unknown/controller output stays general.
  **View log** and **Show all devices** clear device/status filters and open the
  general log; selecting a device opens its personal log with a visible scope.
  Empty personal logs explain the device's state, suppressed or omitted output.
  `no_log` task details remain protected. Jobs continue when you navigate to
  another page or close an individual window. Quitting the application ends
  execution; already accepted remote commands cannot be rolled back. Hide all
  job notifications to remove the header indicator; a new visible job restores
  it. Hiding a notification does not cancel its job.

**Logs → Factory history** stores searchable summaries and device outcomes for
up to 30 days, with limits of 100 runs and 100,000 device results. Clearing the
completed jobs list leaves their history available. Live command output is kept
in memory for the current app session, and truncation is marked in the interface.
Exports and scheduling remain planned. Local playbooks run with your user
permissions; selecting Inventory targets is not a sandbox for playbook code.

### Free, Pro and Team

- **Free** includes SSH/Telnet and Local terminals, Workspaces, Hosts, accounts,
  ordinary snippets, Git/NetBox integration, highlighting and optional terminal
  Logs. Licensing adds no host or tab limits to these existing features.
- **Pro** adds Factory execution. In **Settings → License**, export an activation
  request, send it to `termi@zaverma.com` and import the signed `.lic` file.
  Licenses are time-limited and bound to the installation; verification works
  offline. The license must include Factory access; an older Pro license may
  need to be reissued.
- When Pro expires, existing Free features and user data remain available.
  Accepted jobs can finish; while the app is unlocked, you can still inspect
  their results and cancel ongoing jobs. New runs and queued-job dispatch need
  a valid license. Without Factory access, its empty jobs section is hidden;
  already admitted jobs remain visible.
- **Team** is planned: employee license management, shared inventory/snippets,
  connection audits and permission-controlled server-side execution. These
  services and online activation are not part of version 0.6.12.

### Terminal Logs

- **Logs**, above Settings in the sidebar, lists recorded terminal sessions with
  their time and SSH connection result. Local terminals have no connection status;
  Telnet reports client startup without claiming a verified connection or login.
- Double-click a session, press Enter or use View to open its output read-only,
  with recorded ANSI colors and terminal size changes. Viewing a log does not
  reconnect or send commands to a device.
- Recording is **off by default**. Enable **Settings → Logs → Record terminal
  sessions**, choose retention from **1 to 365 days** (default **30**), then open a
  new terminal. Disabling stops current recordings and keeps existing history
  until expiry. Earlier sessions cannot be recovered retroactively.
- Expired records are deleted automatically; individual deletion and Clear are
  available. Recording is limited to 16 MiB per session and marks incomplete
  records if the limit or recording backpressure is reached. The viewer also
  bounds its retained scrollback and labels any display limit.
- Output is stored locally **without encryption** and may contain sensitive text
  printed by a device. Hidden password input, credential-provider secrets and
  application authentication challenges are not recorded. Journals are not
  uploaded to Git or NetBox.

### Application logs and Debug Mode

Debug Mode starts **off**. Enable it in **Settings → Logs**, choose retention
from **1 to 30 days** (default **7**) and save. **Logs → Application logs** then
shows bounded diagnostic events, with page copying as JSON and confirmed
clearing. Turning Debug Mode off stops collection and hides the application-log
tab; retained events still follow the selected retention.

These local, unencrypted diagnostics use fixed event/reason codes and exclude
credentials, device names/addresses, commands and terminal input/output. They
are separate from terminal recording and Factory execution results and are not
uploaded as telemetry. Hover or focus the lock icon on Vault unlock/application
lock screens to inspect the most recent protective lock reason and time. This
helps investigate unexpected locking with both timers set to zero; its underlying
cause is not yet declared resolved. Enable diagnostics before trying to reproduce it.

## Installation

Download assets only from the [release page](https://github.com/zaverma/termiverma-releases/releases/latest)
and choose the package for your operating system and CPU architecture. Packages
are listed on each release; a format or architecture mentioned here is not a
promise that it is available in every release.

### macOS — Apple Silicon

1. Download the `.dmg`, open it and drag **Termiverma.app** into **Applications**.
2. Eject the disk image and launch Termiverma from Applications.

The current macOS distribution targets Apple Silicon. It uses ad-hoc application
signing and is not Apple-notarized; macOS may restrict the first launch. If you
choose to allow it, use the per-application approval in **System Settings →
Privacy & Security** after the blocked launch. Availability of that approval can
depend on the Mac's security policy. The updater's signature is separate from
Apple Developer ID signing and notarization. See
[Apple's guidance on opening downloaded apps](https://support.apple.com/en-us/102445).

### Linux — AppImage

Download the AppImage for your architecture, place it in a permanent location,
make it executable and run it. For example, in the download directory:

```sh
chmod +x ./Termiverma_*.AppImage
```

Launch the downloaded AppImage from your file manager. After unlocking, its
first launch offers **Create shortcut / Not now** for the application menu and
remembers the choice. No launcher is added automatically. You can also use
**Settings → About → Application shortcut** to create, restore, update or remove
the app-managed shortcut. If you move the AppImage, update its shortcut there.
Existing package/custom launchers are preserved. Once created, pin Termiverma
using your desktop environment's normal dock/favorites action.

In-app Linux installation of updates applies to **AppImage**. If a release also
provides `.deb` or `.rpm` packages, install and update those using the relevant
package tools; they do not use the AppImage update path. Linux builds are
prepared separately, and compatibility can vary with the distribution and
desktop environment.

For native **Forgot password** identity confirmation, `.deb`/`.rpm` packages
include the dedicated noncached Polkit policy through normal package installation.
AppImage does not install system rules automatically. Without an already
registered official policy or an available desktop authentication agent, its
reset screen offers the explicit double-confirmation alternative and explains
that the OS did not verify identity. No root permission is needed to delete the
user's Vault, and Termiverma does not launch a privileged helper.

Git synchronization requires an installed `git` client. Manual direct Telnet
uses a local `telnet` client. Telnet through a bastion uses the client on the
gateway. Direct Telnet with saved credentials uses the built-in client. Factory
playbooks require a compatible local Ansible environment as described above.

## Keyboard shortcuts

| Action | macOS | Linux |
| --- | --- | --- |
| New tab in the selected Connections / Local group | ⌘T | Ctrl+T |
| Close the active tab or Workspace pane | ⌘W | Ctrl+W |
| New application window | ⌘Shift+N | Ctrl+Shift+N |
| Open / close Snippets for the active terminal | ⌘Shift+S | Ctrl+Shift+S |
| Switch the active Workspace pane | ⌘Option+Arrow | Ctrl+Alt+Arrow |
| Search the active terminal output | ⌘F | Ctrl+F |
| Next / previous search match, from the search input | Enter / Shift+Enter | Enter / Shift+Enter |
| Close terminal search or Snippets, with focus inside the panel | Escape | Escape |
| Rename a focused tab | F2 | F2 |
| Open the focused tab's context menu | Shift+F10 | Shift+F10 |
| Copy selected terminal output | ⌘C | Ctrl+Shift+C, or Ctrl+C with a selection |

On Linux, Ctrl+C without a selection retains its normal terminal interrupt
behavior. In a Workspace, Close acts on the active pane. Tab shortcuts act on
the current window and group; the permanent Quick Connect home is not closed
by Close tab. A tab can also be renamed by
double-clicking it or using its context menu. macOS additionally offers **File →
New Window** and **New Window** in the Dock menu.

**Settings → Keyboard shortcuts** shows the combinations for your current
platform. The Snippets shortcut acts on the active terminal and is unavailable
while application content is locked or an approval dialog is open.

## Updates and download files

Use **Settings → Updates** to check for a newer version. Installation requires an
eligible packaged build and a published update for its platform. An update does
not restart the application without your choice; restarting ends open sessions
across all Termiverma windows and waits for Factory shutdown and cleanup.

The updater signing key changed in **0.6.10**. Installations using the older
key need a one-time manual replacement with an official macOS DMG or Linux
AppImage. Quit Termiverma first and retain its application data. Version 0.6.12
continues using the 0.6.10 key; it does not require another rotation.

Version 0.6.6 and newer allow up to 30 minutes for a download. Earlier 0.6.4/0.6.5
applications still use their five-minute limit until the binary is updated;
download the installer manually if that limit prevents an in-app update.

Release assets may include `.sig`, `latest.json` and `SHA256SUMS` alongside the
installers. Signature and manifest files support the in-app updater; they are
not applications to open. `SHA256SUMS` lets you compare downloaded files with the
published checksums. Signature verification remains mandatory before an in-app
update is installed.

## Scope and ownership

Version **0.6.12** does not include serial/USB console access, SCP/SFTP transfers,
configuration comparison, general data import/export, KeePassXC integration or
server-side jobs. Encrypted terminal journals, terminal-log export and
Factory history export remain planned. Factory's current local execution is available
with Pro; it is distinct from these planned extensions.
Glass/transparency effects and Linux Local GLib/GIO/AppImage fixes are also
planned; version 0.6.12 does not claim to deliver them.

Network CLI checks use local synthetic SSH/Ansible fixtures; they do not establish
compatibility with every physical device or collection version. Native GUI,
distribution-specific Linux behavior and the reported macOS Dock duplication
after an update still require platform-specific qualification. The new Linux
header, GNOME/KDE shortcut behavior and affected Wayland AppImage startup remain
native platform acceptance checks. Whole-fragment controls, themes and multiple
windows, Linux storage ACLs, access from another user, packaged migration and
slow-link updates also retain separate native acceptance checks. Real native
OS-authentication success/cancel/denial and packaged Vault migration/reset require
platform verification. Windows method-signature cross-compilation does not establish
Windows runtime qualification. Native platform bindings were added for reset;
outstanding findings from the separate dependency analysis remain separate work.

Product information and contact: [zaverma.com](https://zaverma.com).

Copyright © 2026 zaverma. All rights reserved. Termiverma is proprietary software;
public access to release files does not grant a license to its source code.
Third-party components retain their respective licenses and notices.
See [Third-party notices](THIRD_PARTY_NOTICES.txt).
