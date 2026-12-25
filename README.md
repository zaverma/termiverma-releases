# Termiverma

**SSH, Telnet, serial consoles and file transfers for network engineers on macOS and Linux.**

[Download the latest release](https://github.com/zaverma/termiverma-releases/releases/latest)
· [All releases](https://github.com/zaverma/termiverma-releases/releases)
· [Technology stack](TECHNOLOGY_STACK.md)
· [Website](https://zaverma.com)

Termiverma brings terminals, device inventory, saved accounts, snippets and file
transfers into one desktop workspace. Connect through an SSH bastion, compare
output in split terminals and copy files over SFTP or SCP while your sessions
keep running. **Factory for Pro** runs snippets or local Ansible playbooks against
selected devices, with a queue, per-device results and cancellation.

This guide covers **Termiverma 0.7 Direct** for macOS and Linux.
Available installers and their release notes are listed on the
[release page](https://github.com/zaverma/termiverma-releases/releases/latest).

This repository distributes application binaries, update metadata and release
notes. Termiverma is proprietary commercial software by **zaverma**. Its source
code is not distributed here.

## What's new in 0.7

- **[SCP transfers](#scp-transfers).** Upload or download a single file on
  equipment that supports classic SCP. Files now uses the same account picker
  as Quick Connect.
- **[File history](#file-operation-history).** Optionally record encrypted
  transfer details and see where a failed transfer stopped.
- **[Serial consoles](#serial-consoles-pro) for Pro.** Open a USB or serial
  console alongside your SSH sessions in a Workspace.
- **[Insert password](#insert-a-saved-password).** Choose which accounts
  appear in the terminal menu. Confirm each insertion and press Enter yourself.
- **Hosts and snippets.** Select a page of devices, then extend the selection
  to every match. Renamed Git snippets now refresh in the terminal context menu.
- **macOS.** The sidebar, tabs and search bar blend into the window, and the
  toolbar adapts to light and dark terminal backgrounds.
- **Linux.** Local shells launched from an AppImage now use the system's GIO
  modules, avoiding startup errors caused by bundled library paths.

## At a glance

| Feature | What you can do |
| --- | --- |
| **Terminals** | Open SSH, Telnet and local shells in the same tab bar and search their output. |
| **Workspaces** | Mix up to four local and remote terminals in columns, rows or a 2×2 grid. Resize, detach and move live sessions between windows. |
| **SSH bastion** | Assign an inventory host as a gateway and save SSH/Telnet routes per device or choose a gateway in Quick Connect. |
| **Hosts and NetBox** | Search and group devices, edit selections in bulk, transfer local hosts by CSV and browse an offline NetBox cache. |
| **Accounts** | Organize password and SSH identity accounts in folders. Vault encrypts secrets separately from account names and logins. |
| **Forgot password** | Reset managed secrets after explicit confirmation while retaining available names, logins, links and configuration. |
| **Snippets** | Organize local commands, sync read-only Git libraries and pin frequently used commands to the terminal context menu. |
| **Files** | Browse local folders and SFTP servers, transfer individual files over SCP and opt in to encrypted file history. |
| **Serial — Pro** | Open a serial or USB console in a terminal tab and reconnect after restoring the adapter. |
| **Factory — Pro** | Run reviewed SSH snippet jobs or local Ansible playbooks, track progress, search past runs and export device results. |
| **Terminal Logs** | Opt in to encrypted session recordings, read-only playback and explicit text export, with configurable retention. Recording starts **off**. |
| **Application logs** | Enable optional Debug Mode for bounded local diagnostics and lock reasons, separate from terminal output. |
| **Appearance** | Use English or Ukrainian, Light / Dark / System appearance, a choice of monospace fonts and sizes, palettes and custom word highlighting. |
| **Updates** | Check for signed in-app updates on supported macOS bundles and Linux AppImages. |

## Screenshots

These macOS screenshots use fictional devices and login names. IP addresses
come from ranges reserved for documentation. [Browse all screenshots](assets/screenshots/).

![Two switch consoles side by side in a Termiverma Workspace](assets/screenshots/09-workspaces.png)

![Hosts catalogue showing fictional device names, addresses, usernames and statuses](assets/screenshots/01-hosts.png)

| Quick Connect | Device settings |
| --- | --- |
| ![Quick Connect with a demonstration SSH address and username](assets/screenshots/04-quick-connect.png) | ![Cisco IOS device settings with the Inventory platform used by Ansible](assets/screenshots/02-device-platform.png) |
| **Snippets library** | **Custom highlighting** |
| ![Local diagnostic snippets organized in folders](assets/screenshots/03-snippets.png) | ![The dl-sw rule using Whole fragment highlighting](assets/screenshots/05-highlighting.png) |
| **Quick Snippets in dark mode** | **Session history** |
| ![Quick Snippets in the terminal context menu](assets/screenshots/07-quick-snippets-dark.png) | ![Recorded terminal sessions in Logs](assets/screenshots/04-logs.png) |

<details>
<summary>Український інтерфейс</summary>

![Термінал із відкритою панеллю сніпетів](assets/screenshots/02-terminal-uk.png)

![Каталог демонстраційних пристроїв українською](assets/screenshots/01-hosts-uk.png)

![Налаштування демонстраційного пристрою Cisco IOS українською](assets/screenshots/02-device-platform-uk.png)

</details>

## Features in detail

### Connections and Workspaces

- Connect from Quick Connect, Hosts or connection history. Typed addresses are
  used as entered, with an IP's CIDR suffix removed before connecting. Inventory
  suggestions never replace your address unless you select one.
- SSH prefers modern algorithms and supports selected older network equipment.
  On the first connection, verify and approve the host key. If the key changes,
  review both fingerprints and explicitly accept the change before authentication.
- Use password, keyboard-interactive, saved SSH identities, supported local
  identity-file or SSH-agent authentication. Import OpenSSH Ed25519/RSA/ECDSA
  keys, including encrypted OpenSSH, or unencrypted PEM in **Accounts → SSH
  identities**, then select an identity in an account. One identity can serve
  multiple usernames. A rejected selected key never silently falls back to
  another key, agent or password.
- Organize saved accounts into folders in **Accounts**. In **Quick Connect**,
  browse folders or search by account name or username. Moving an account
  keeps its host assignments and default status.
- Mark an inventory host as an **SSH jump host / bastion** and assign it to
  other hosts, or choose a gateway in Quick Connect. A route uses one SSH gateway.
  The destination keeps its own SSH/Telnet protocol, port and account.
- Select a saved password account for direct or routed Telnet. The confirmation
  names the destination and warns that the Telnet leg is unencrypted. Manual
  sign-in is available for devices that use custom prompts.
- Choose **Local terminal** on the Quick Connect home page to open a new tab.
  The shell starts in your home directory. Select **Terminal** again in the
  sidebar to return to the home page.
- Use **+**, **⌘T** on macOS or **Ctrl+T** on Linux to open a blank Quick
  Connect tab. In that tab, **Local terminal** and **Connect** both replace
  the form in place, keeping the tab's position and any custom title.
- Drag a local, SSH or Telnet tab onto another terminal's edge to create a Workspace.
  Hover over a different tab during the drag to reveal its terminal. Up to four
  panes support columns, rows and a **2×2** grid. Resize boundaries, detach a pane
  into an ordinary tab or move individual terminals between application windows
  while retaining the live connection and output. To transfer a tab between
  windows, hold Command on macOS or Ctrl on Linux when starting the drag.
- Reorder or rename tabs, duplicate a connection from its context menu, choose
  remote-tab title formats, search output and reconnect ended sessions.
  Duplicate opens an independent session. Switching tabs keeps the other
  terminals running. Closing a window ends only the sessions in that window.
- Press **⌘F** on macOS or **Ctrl+F** on Linux to search the active terminal.
  Press Enter or Shift+Enter in the search field to step through matches.
  Click the terminal to resume typing with the search still visible. On macOS,
  open the search menu to choose **Contains**, **Match case**, **Whole words**
  or **Regular expression**.
- Customize terminal palettes and highlighting for network addresses, URLs and
  hostnames. Add literal word, phrase and symbol rules with custom colors, case
  sensitivity and priority. Choose **Match** for literal text or **Whole fragment**
  to color the entire non-whitespace fragment containing the rule, including
  punctuation and port names. Existing rules default to Match. Phrases with
  spaces use Match. Changes apply to open terminals and refresh while scrolling
  through history. Unusually long fragments whose match lies outside the
  bounded inspected context may remain unhighlighted in the visible area.
- Choose an installed monospace font and a size from **8 to 32 px** in
  **Settings → Terminal**. Open terminals and Workspace panes update without
  reconnecting. Use **Refresh fonts** after installing a font. If the selected
  font is missing, Termiverma keeps your preference and uses the default fonts
  until it returns.
  Keep independent palettes or enable **Follow application theme** and select
  Light/Solarized Light and Dark/Solarized Dark profiles, including custom colors.
- Set typography per display in **Settings → Appearance**. Choose Standard,
  Enhanced for larger text, or Automatic to use the display scale as a hint.
- Tab indicators show **green** for a ready terminal, **orange** for connection,
  required action or an ended session offering Reconnect/Restart, and **red** for
  a connection failure. Tooltip text explains the state. Workspace status gives
  errors priority, then waiting panes, and turns green when all panes are ready.
- macOS uses rounded tabs with small close buttons shown on hover or keyboard
  focus and a neutral circular background under the close pointer. Inactive tab
  hover changes the background without adding an outline. Hiding and reopening
  the sidebar keeps its scroll position and respects Reduce Motion.
- Linux provides minimize, maximize/restore and close controls, plus mouse-wheel
  and horizontal trackpad scrolling for overflowing tab lists.
- Choose the preferred browser for NetBox pages and external links in Settings.
  Connection errors can be expanded and copied for troubleshooting.

#### Open Quick Connect from a link

Use a link like `termiverma://connect?host=router.example.org&protocol=ssh&port=2222`
in a runbook or inventory tool. Supply a hostname or IP address and a protocol
(`ssh` or `telnet`). The optional port defaults to 22 for SSH and 23 for Telnet.
Keep credentials and commands out of links.

The link opens a new Quick Connect tab. If the app is locked, the request waits
for you to unlock it. Review the destination and press **Connect**. The usual
Vault, route and SSH host key checks apply. The macOS app declares the link
handler. On Linux, open **Settings → About → Application shortcut**. For AppImage,
create or update the shortcut first if prompted. Choose **Use for termiverma://
links** to open links with this installation of Termiverma (AppImage, DEB or RPM).

### Hosts and read-only NetBox inventory

- Search, filter, group and sort devices. Select a row to inspect its details.
  Choose **Filters → Platform** to narrow the results to a device platform.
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

#### Edit multiple devices

Select rows individually, Shift-click a range or use the header checkbox for the
current page. Once the page is selected, a second checkbox above the table shows
the total across all pages. Check it to select every matching device. Clear
filters and search first to select the entire inventory. Changing a filter or
search clears the selection. Sorting and paging preserve it.

Choose **Edit selected** and check only the fields you want to change. Accounts,
protocols, ports, SSH bastions and local tags apply to both local and NetBox
hosts. You can also hide and restore NetBox tags locally. These choices survive
the next sync. Role, site, site group, region, platform and status are editable
only for local devices.

Choose **Review changes**, check the affected devices, then **Apply changes**.
Open sessions keep their current settings. **Undo last bulk edit** is available
until you quit or apply another batch. Undo stops if a newer change to an
affected record would be lost.

#### Transfer local hosts by CSV

Open **Hosts → Import / export CSV**. Choose **Save CSV template…** for the
supported columns or start with this example.

```csv
address,name,role,tags
192.0.2.10,Lab router,Router,"lab,edge"
switch.example.org,Access switch,Switch,lab
```

Use UTF-8, commas and an `address` column. Files can contain up to 30,000
devices and be up to 8 MiB. Click **Choose CSV…** to preview rows. Confirm
the account for new hosts. **Update matching local hosts** applies nonempty
fields to a unique match by address, protocol and port. Termiverma skips
conflicts and NetBox matches. Fix any errors before importing.

Choose **Export local hosts…**, review the counts and select **Save CSV…**.
The unencrypted file includes device names, addresses and inventory details.
Keep it private. Export omits NetBox hosts, SSH bastions, hosts routed through
bastions, account references, usernames, passwords, keys and tokens. Keep
secrets out of inventory fields. Check the default account when importing the
file on another computer.

### Encrypted Vault and command snippets

- Store account passwords, imported SSH private keys/passphrases and integration
  tokens in a locally encrypted Vault. Non-secret account/identity definitions
  are stored independently in a private local catalogue. Application lock and
  Vault have configurable inactivity timeouts.
  Turning off the UI lock keeps Vault encrypted at rest.
  The lock icon in the header opens the unlock prompt or offers Vault setup
  on a new installation.
  To investigate unexpected locks, enable Debug Mode in **Settings → Logs**.
- **Touch ID** is off by default and requires a compatible Mac and a build
  signed for Keychain access. Unlock Vault, turn on **Settings → Security →
  Touch ID**, confirm your master password and follow the macOS prompt.
  Choose **Unlock with Touch ID** the next time the app or Vault locks.
  Termiverma saves the Vault key in Keychain on this Mac only. Keep your
  master password available for manual unlock. Set up Touch ID again after
  adding or removing fingerprints or changing or resetting the master password.
- Imported keys keep their original bytes and encryption inside Vault. The
  original file is unchanged. Passphrases are requested when needed unless
  explicitly saved. Replacing a shared identity keeps account references.
  An identity cannot be deleted while an account still references it.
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
  are marked as needing credentials. External key files and system Git credentials
  are untouched. Active/queued Factory work and pending credential operations
  stop. Established interactive terminals stay open.
- Unlock a legacy v1–v3 Vault once to migrate its encrypted definitions to v4.
  Without that unlock, unknown account names/logins cannot be reconstructed.
  The reset warning explains this limitation. Older applications cannot open
  v4. Backups need both `credentials.vault` and `credential-catalog.sqlite` from
  the Vault directory. Reset is irreversible and creates no automatic secret backup.
- Create local snippets in nested folders or sync multiple public/private HTTPS
  Git repositories. Git credentials or a Vault-stored access token can be used.
  Repository directory structure and the offline cache are preserved. Removing
  a repository from Termiverma does not delete its remote repository.
- Enable optional background Git refresh with a saved timer in **Settings →
  Integrations → Git Sync**. It starts disabled, pauses while the application is
  locked and waits for Vault unlock when a saved repository token is needed.
- Run a command from the library or the resizable Snippets panel. In SSH and
  Telnet the panel opens over the terminal. Closing it reveals the covered
  output without changing the remote session's rows or columns.
  Library **Run in terminal / Copy** actions sit above the command preview and
  scroll normally with it, without covering commands.
  **Protected** snippets require confirmation of the target and final command
  before each run. Browsing the library and syncing Git leave commands unexecuted.
- To pin a local or Git snippet, enable **Show in terminal context menu** in
  its preview. SSH and Telnet are selected initially. Enable **Local terminal**
  separately. These choices stay on this computer.
  Right-click in a terminal and select a command to run it with Enter, just
  like **Run**. Press Escape to dismiss the menu. Terminal programs that
  capture mouse events keep control of the mouse.

#### Insert a saved password

In **Accounts**, edit a password account, enable **Show this account in the
terminal’s Insert password menu** and save. At a trusted hidden password
prompt in an SSH, Telnet or local session, right-click, choose the account
under **Insert password** and confirm the destination. Termiverma sends the
password without using the clipboard or pressing Enter.

Check the actual recipient yourself, especially in a nested connection.
An ordinary command prompt may display the password or save it in shell
history. Telnet can transmit it in plaintext. If recording is active,
confirming stops recording for the rest of that session before sending the
password. Earlier output stays available.

### Files and SFTP

Open **Files** in the sidebar below **Snippets**. On first use, both panels
start empty.

1. Choose **Open local folder** or **Connect via SFTP** in each panel.
   For SFTP, enter a server address or select a host from your inventory.
   Browse accounts by folder, search by name or username, or sign in manually.
   Unlock Vault directly from the account picker. You can route the connection
   through one SSH bastion. Verify the SSH fingerprints when prompted.
2. Double-click a folder to open it. For a local panel, the folder you chose
   is the top level. Use **Show hidden files** to include dotfiles.
3. Select one or more files with the checkboxes, then choose **Copy right**
   or **Copy left**. You can also drag files to the other panel. If a name
   already exists, choose **Replace**, **Skip** or **Cancel**.

Transfers continue when you switch back to Terminal. Each SFTP panel has its
own connection. Disconnecting it leaves terminal tabs open. Direct remembers
the last accessible local folder on each side. For remote locations, choose a
recent server and confirm the connection to revisit its last folder.

You can create folders, rename items and permanently delete a file or an empty
folder after confirmation. Select individual files for copying. To copy a
folder's contents, open it and select the files inside. Files can display
folders with up to 20,000 entries. Transfers between servers stream through
Termiverma without saving a full local copy.

The server must support SFTP v3. Replacing a remote file requires the
`posix-rename@openssh.com` extension and may change the file's owner or
permissions. An interrupted connection can leave a temporary `.part` file
on the server.

#### SCP transfers

Open a local folder in one Files panel. In the other, choose **Connect via SCP**,
select a device and account, then click **Continue**. Choose **Upload** or
**Download** and enter the remote path including the filename, for example
`/test.txt`. For uploads, select one local file. For downloads, use **Save as**
to change the local filename.

Classic SCP transfers one file at a time without listing remote directories.
Each transfer opens a fresh SSH connection. Check the destination before
confirming an upload. SCP cannot check whether the remote file already exists,
and an interrupted upload can leave a partial file on the device.

### Serial consoles (Pro)

In **Serial**, select a port and match the device's baud rate, data bits, parity,
stop bits and flow control. Defaults are 9600 baud, 8 data bits, no parity,
1 stop bit and no flow control. Choose **Connect** to open a terminal tab.
Termiverma remembers the last successful line settings. You choose the port
each time.

After unplugging an adapter, verify its port before using **Reconnect**.
If the port name changed, select the new port in **Serial**. Serial sessions
do not use saved account passwords or terminal recording.

### Factory — Pro automation

- Select Inventory devices and an existing snippet or local YAML playbook.
  Use the platform filter to select compatible devices for the job.
  Review the exact commands/resource, targets and execution settings before
  confirming the run. Factory requires a valid Pro license with **Factory** access.
  Open a selection card to review devices or preview the snippet or playbook.
  During a run, follow each device's status and the live log.
  When saved target/bastion credentials are needed, unlock Vault before native
  preparation and enqueue. Locking after review requires a fresh review and
  confirmation. Cancelling unlock does not create a job.
- By default, first connect to each target interactively to review and trust its
  SSH host key. Snippet and Ansible jobs each offer a **Trust unknown SSH host
  keys** option, off by default and confirmed per job. It can save an unknown
  target key from the live handshake before authentication. Changed or revoked
  keys and trust-store failures still block the target. Snippet bastions require
  prior trust. A saved first key stays trusted if authentication later fails or
  the job is cancelled.
- Jobs use an application-wide FIFO queue, with one active job at a time.
  Configure concurrent devices and Ansible forks from **1 to 100** (default **5**),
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
  **Continue after CLI errors** before review to send the remaining commands.
  Any observed error still results in failure. Paging, access/connection failures,
  additional credentials, timeouts and insufficient input still stop the target.
  The app does not invent confirmation responses. This choice does not change
  Ansible's execution rules.
- Ansible runs on your computer using an installed **`ansible-playbook`**.
  Settings can detect it or use an explicit executable path. Map each inventory
  platform to a supported connection plugin. Network CLI also requires an
  explicit Ansible network OS, such as `cisco.ios.ios`.
- Supported Ansible connections are **`ansible.builtin.ssh`** and
  **`ansible.netcommon.network_cli` through libssh**. Network CLI saved passwords
  work with ansible-core **2.18 / 2.19**. Built-in SSH saved passwords require
  **2.19**. Network CLI also supports one unencrypted identity file, but not
  agent-only authentication, encrypted-key passphrases, MFA or `enable`/`become`.
  Ansible routes through a bastion are not supported.
  Ansible cannot use imported Vault key accounts. Use an external unencrypted
  identity file for key-based authentication.
- Factory Network CLI uses AES-GCM and AES-CTR in both profiles, with
  full-length SHA-2 HMACs for AES-CTR. **Compatible** also supports group14-SHA1,
  group1-SHA1, `ssh-rsa`, HMAC-SHA1 and AES-CBC for selected older devices.
  Both profiles require device key verification and report an error if libssh
  cannot apply the selected profile.
- For Cisco IOS playbooks, install **`ansible.netcommon`**, **`cisco.ios`** and
  **`ansible-pylibssh 1.4.x`** in the environment used by the selected Ansible
  executable. Termiverma does not install Ansible, collections or Python packages
  automatically. See local Ansible setup in [English](ANSIBLE_SETUP.md) or
  [Ukrainian](ANSIBLE_SETUP.ua.md) for macOS/Linux installation, verification
  and a first Cisco playbook.
- View progress, connection results, readable device output and cancellation
  from Factory or its activity indicator. Ansible output uses readable names and
  addresses from the reviewed job. Controller output and messages without a
  device match stay in the general log.
  **View log** and **Show all devices** clear device/status filters and open the
  general log. Select a device to open its individual log.
  Return to Factory in the same window to resume the selected job and filter.
  When Auto-scroll is off, the log resumes at the previous reading position.
  Empty personal logs explain the device's state, suppressed or omitted output.
  `no_log` task details remain protected. Jobs continue when you navigate to
  another page or close an individual window. Quitting the application ends
  execution. Remote commands already accepted cannot be rolled back. Hide all
  job notifications to remove the header indicator until a new job appears.
  Hiding a notification does not cancel its job.

**Logs → Factory history** stores searchable summaries and device outcomes for
up to 30 days, with limits of 100 runs and 100,000 device results. Clearing the
completed jobs list leaves their history available. Live command output is kept
in memory for the current app session, and truncation is marked in the interface.
Open a saved job and choose **Export results** to save a CSV spreadsheet, an
offline HTML report with color-coded statuses or a JSON file for automation.
Select all devices or every match for the current status across all pages.
Reports contain unencrypted device names, addresses and results. They exclude
command output. Scheduling remains planned. Local playbooks run with your
user permissions and can access resources beyond the selected Inventory targets.

### Free, Pro and Team

- **Free** includes SSH/Telnet and local terminals, Workspaces, Hosts, accounts,
  snippets, Files with SFTP and SCP, Git/NetBox integration, highlighting and optional
  terminal and file logs. Licensing adds no host or tab limits to these features.
- **Pro** adds Factory execution and serial consoles. In **Settings → License**, export an activation
  request, send it to `support@termiverma.com` and import the signed `.lic` file.
  Standard Pro licenses have an expiration date. Verification works offline
  and the license is bound to the installation. Factory and Serial each
  require their corresponding feature in the signed license.
- **Founder's Edition** includes lifetime Pro access and future Pro updates.
  Use the same offline activation process. **Settings → License** shows your
  Founding Member number and lifetime status. Existing Pro licenses keep their
  original expiration dates.
- When Pro expires, existing Free features and user data remain available.
  Accepted jobs can finish. While the app is unlocked, you can still inspect
  their results and cancel ongoing jobs. New runs and queued-job dispatch need
  a valid license. Without Factory access, the jobs section remains visible
  only if it contains jobs.
- **Team** plans include employee license management, shared inventory/snippets,
  connection audits and permission-controlled server-side execution. These
  services and online activation remain planned.

### Terminal Logs

- **Logs**, above Settings in the sidebar, lists recorded terminal sessions with
  their time and SSH connection result. Local terminals have no connection status.
  Telnet reports client startup without claiming a verified connection or login.
- Double-click a session, press Enter or use View to open its output read-only,
  with recorded ANSI colors and terminal size changes. Viewing a log does not
  reconnect or send commands to a device.
- Recording is **off by default**. Enable **Settings → Logs → Record terminal
  sessions**, choose retention from **1 to 365 days** (default **30**), unlock
  Vault and open a new terminal. Locking Vault or disabling recording ends
  current recordings. Live terminal sessions continue.
- Expired records are deleted automatically. You can also delete one recording
  or clear the list. Recording is limited to 16 MiB per session and marks incomplete
  records if the limit or recording backpressure is reached. The viewer also
  bounds its retained scrollback and labels any display limit.
- Output and connection details are encrypted locally with a key in Vault.
  Existing recordings are encrypted after the first unlock. Changing the master
  password keeps the key. Resetting Vault makes recordings encrypted with the
  previous key unreadable.
- Open a recording and select **Export text** to save an unencrypted UTF-8
  transcript after confirmation. Output printed by a device can contain
  sensitive data. Hidden password input, provider secrets and application
  authentication challenges are excluded from recording.

### File operation history

Unlock Vault, enable **Settings → Logs → Record file operations** and choose
**Save log settings**. Recording starts off and is independent of terminal
recording. In **Logs → Files**, review local, SFTP and SCP operations, including
full paths, device addresses, timing, available byte counts, results and the
stage and reason for a failure when available.

Vault protects paths and addresses with local encryption. Locking it hides the
history and pauses recording. Operations that span a lock are omitted. The log
excludes file contents, passwords, keys and raw server responses. File and
terminal logs share the retention period. **Clear file logs** removes only
file history.

### Application logs and Debug Mode

Debug Mode starts **off**. Enable it in **Settings → Logs**, choose retention
from **1 to 30 days** (default **7**) and save. **Logs → Application logs** then
shows bounded diagnostic events, with page copying as JSON and confirmed
clearing. Turning Debug Mode off stops collection and hides the application-log
tab. Retained events still follow the selected retention.

These local, unencrypted diagnostics use fixed event/reason codes and exclude
credentials, device names/addresses, commands and terminal input/output. They
are separate from terminal recording and Factory execution results and are not
uploaded as telemetry. If Vault locks unexpectedly while diagnostics are
enabled, open **Logs → Application logs** and look for `vault_locked` to see
the time, reason and operation that triggered the lock.

## Installation

Download assets only from the [release page](https://github.com/zaverma/termiverma-releases/releases/latest)
and choose the package for your operating system and CPU architecture.
Available formats and architectures vary by release.

### macOS — Apple Silicon

1. Download the `.dmg`, open it and drag **Termiverma.app** into **Applications**.
2. Eject the disk image and launch Termiverma from Applications.

The macOS distribution targets Apple Silicon. First-launch checks depend on the
package and your Mac's security policy. The updater verifies its own signature
before installing an update.

### Linux — AppImage

Download the AppImage for your architecture and place it in a permanent
location. Run this command in that directory to make the file executable.

```sh
chmod +x ./Termiverma_*.AppImage
```

Launch the downloaded AppImage from your file manager. After unlocking, its
first launch offers **Create shortcut / Not now** for the application menu and
remembers the choice. No launcher is added automatically. You can also use
**Settings → About → Application shortcut** to create, restore, update or remove
the app-managed shortcut. If you move the AppImage, update its shortcut there.
After an in-place update, Termiverma can add link support to its existing
shortcut for that AppImage. It preserves custom and package launchers and
your default link handler. Pin Termiverma using your desktop environment's
usual dock or favorites action.

AppImage supports signed in-app updates. Linux compatibility can vary with
the distribution and desktop environment.

When switching to DEB or RPM, quit the AppImage, unpin its old icon, then
launch `/usr/bin/termiverma` and pin that window. You can keep the AppImage
and its application menu shortcut.

### Linux — DEB (amd64)

If the release includes the `amd64` DEB, download it, quit Termiverma and
install it with APT from the directory where you saved it. Replace the
filename in this command if your download has a different name.

```sh
sudo apt install ./Termiverma_0.7.0_amd64.deb
```

Use the same procedure to install a newer DEB over your current version.
Native in-app DEB updates are still undergoing Linux acceptance testing.

### Linux — RPM (x86_64)

On Fedora, download the `x86_64` RPM from the release, quit Termiverma and run
the following command from the download directory. Use the filename of your
downloaded package.

```sh
sudo dnf install ./Termiverma-0.7.0-1.x86_64.rpm
```

To update your RPM installation, download the newer package and install it with
the same command.

### Linux package notes

For native **Forgot password** identity confirmation, `.deb`/`.rpm` packages
include the dedicated noncached Polkit policy through normal package installation.
AppImage does not install system rules automatically. Without an already
registered official policy or an available desktop authentication agent, its
reset screen offers the explicit double-confirmation alternative and explains
that the OS did not verify identity. Vault reset runs with the privileges of the
signed-in user.

Git synchronization requires an installed `git` client. Manual direct Telnet
uses a local `telnet` client. Telnet through a bastion uses the client on the
gateway. Direct Telnet with saved credentials uses the built-in client. Factory
playbooks require a compatible local Ansible environment as described above.

## Keyboard shortcuts

| Action | macOS | Linux |
| --- | --- | --- |
| New Quick Connect tab | ⌘T | Ctrl+T |
| Close the active tab or Workspace pane | ⌘W | Ctrl+W |
| New application window | ⌘Shift+N | Ctrl+Shift+N |
| Open / close Snippets for the active terminal | ⌘Shift+S | Ctrl+Shift+S |
| Switch the active Workspace pane | ⌘Option+Arrow | Ctrl+Alt+Arrow |
| Search the active terminal output | ⌘F | Ctrl+F |
| Next search match, from the search input | Enter or ⌘G | Enter |
| Previous search match, from the search input | Shift+Enter or ⌘Shift+G | Shift+Enter |
| Close terminal search or Snippets, with focus inside the panel | Escape | Escape |
| Rename a focused tab | F2 | F2 |
| Open the focused tab's context menu | Shift+F10 | Shift+F10 |
| Copy selected terminal output | ⌘C | Ctrl+Shift+C, or Ctrl+C with a selection |

On Linux, Ctrl+C without a selection retains its normal terminal interrupt
behavior. In a Workspace, Close acts on the active pane. Tab shortcuts apply
to the current window. The Quick Connect home page stays available when you
close a tab. A tab can also be renamed by
double-clicking it or using its context menu. macOS additionally offers **File →
New Window** and **New Window** in the Dock menu.

**Settings → Keyboard shortcuts** shows the combinations for your current
platform. The Snippets shortcut acts on the active terminal and is unavailable
while application content is locked or an approval dialog is open.

## Updates and download files

Use **Settings → Updates** to check for a newer version. Installation requires an
eligible packaged build and a published update for its platform. You choose when
to restart the application. Restarting ends open sessions
across all Termiverma windows and waits for Factory shutdown and cleanup.

On macOS, in-app updates started from **0.6.15** wait for Termiverma to exit
before reopening the installed bundle. The **0.6.14 → 0.6.15** transition
still used the restart mechanism in 0.6.14.

The updater signing key changed in **0.6.10**. Installations using the older
key need a one-time manual replacement with an official macOS DMG or Linux
AppImage. Quit Termiverma first and retain its application data. Version 0.7
uses the updater key introduced in 0.6.10.

Termiverma checks [updates.termiverma.com](https://updates.termiverma.com/latest.json)
first, with GitHub Releases as a backup. Downloads have a 30-second inactivity
timeout and can continue past 30 minutes while data keeps arriving. If the
primary transfer fails, Termiverma can restart it from GitHub for the same
version, platform, package format and signature. A failed signature check
stops the update.

When upgrading **to 0.7**, the installed version handles the download.
Versions **0.6.19 and 0.6.20** support the current Cloudflare paths and GitHub fallback.
Versions **0.6.17 and 0.6.18** use GitHub for this upgrade because they
reject the corrected Cloudflare package paths. Older versions use GitHub
only. Versions 0.6.6 through 0.6.16 allow 30 minutes in total. Versions
0.6.4 and 0.6.5 allow five minutes. If the download times out, get the
installer from the [release page](https://github.com/zaverma/termiverma-releases/releases/latest).

To check which source supplied a package, enable **Settings → Logs →
Debug Mode** before downloading. In **Logs → Application logs**, look for
**Update source** on the `updater_signature_verified` event.

Release assets may include `.sig`, `latest.json` and `SHA256SUMS` alongside the
installers. The in-app updater reads the signature and manifest files.
`SHA256SUMS` lets you compare downloaded files with the
published checksums. Signature verification remains mandatory before an in-app
update is installed.

## Scope and ownership

Configuration comparison, full application data transfer, KeePassXC integration
and server-side jobs remain planned. Factory runs local jobs with Pro.

Linux integration can vary by distribution and desktop environment. Test Factory
jobs with a small group of lab devices before using a new device platform or
Ansible collection version.

Visit [zaverma.com](https://zaverma.com) for product information and contact details.

Copyright © 2026 zaverma. All rights reserved. Termiverma is proprietary software.
Public access to release files does not grant a license to its source code.
Third-party components retain their respective licenses and notices.
See [Third-party notices](THIRD_PARTY_NOTICES.txt).
