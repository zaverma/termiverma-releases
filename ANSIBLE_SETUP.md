# Set up Ansible for Termiverma

English · [Українська](ANSIBLE_SETUP.uk.md)

For Termiverma **0.6.7** on macOS and Linux. Updated **26 November 2026**.

Factory runs the local `ansible-playbook` executable on the computer running
Termiverma. You need a Pro license with **Factory** enabled and network access
from that computer to your authorized lab devices.

[Install on macOS](#macos) · [Install on Linux](#linux) ·
[Verify the installation](#verify) · [Configure Factory](#termiverma) ·
[Run a first playbook](#playbook) · [Linux servers over SSH](#builtin-ssh) ·
[Troubleshooting](#troubleshooting)

<a id="compatibility"></a>
## Choose an Ansible environment

| Component | Termiverma 0.6.7 requirement |
| --- | --- |
| Controller Python | 3.11–3.13 |
| Ansible runtime | `ansible-core` 2.18.x or 2.19.x |
| Network devices | `ansible.netcommon.network_cli` with `ansible-pylibssh` 1.4.x |
| Cisco IOS | `ansible.netcommon` and `cisco.ios` collections, network OS `cisco.ios.ios` |
| Linux servers | `ansible.builtin.ssh`. Saved Vault passwords require core 2.19.x |

If you already have a compatible installation, verify it and select its absolute
path in Settings. Otherwise, the following Cisco IOS recipe creates a separate
virtual environment with the community package `ansible==11.5.0` and
`ansible-pylibssh==1.4.0`. The community package provides the Cisco collections
and resolves to a core **2.18.x** patch. The two version numbers are expected to
differ.

These version ranges describe Termiverma compatibility. Upstream's maintenance
schedule lists core 2.18 as end of life and core 2.19 reaching end of life in
November 2026. Use this environment for Factory and track the upstream support
status before using it for other workloads. [Ansible support matrix](https://docs.ansible.com/projects/ansible/latest/reference_appendices/release_and_maintenance.html#ansible-core-support-matrix).

<a id="macos"></a>
## Install on macOS

With [Homebrew](https://brew.sh/) installed, run:

```bash
brew install python@3.13 libssh
xcode-select -p
```

If `xcode-select -p` reports missing Command Line Tools, run
`xcode-select --install` and finish that installation first. The pylibssh 1.4.0
release has no native Apple Silicon wheel, so pip builds it using the C compiler
and **libssh** headers on Apple Silicon. [pylibssh 1.4.0 files](https://pypi.org/project/ansible-pylibssh/1.4.0/#files).

Run these commands in the same terminal:

```bash
TV_ANSIBLE_ENV="$HOME/.local/share/termiverma/ansible-factory"
TV_ANSIBLE_PYTHON="$(brew --prefix python@3.13)/bin/python3.13"
TV_LIBSSH_PREFIX="$(brew --prefix libssh)"

"$TV_ANSIBLE_PYTHON" -m venv "$TV_ANSIBLE_ENV"
ls "$TV_LIBSSH_PREFIX/include/libssh/libssh.h"

CFLAGS="-I${TV_LIBSSH_PREFIX}/include ${CFLAGS:-}" \
LDFLAGS="-L${TV_LIBSSH_PREFIX}/lib ${LDFLAGS:-}" \
"$TV_ANSIBLE_ENV/bin/python" -m pip install \
  "ansible==11.5.0" "ansible-pylibssh==1.4.0"
```

The `ls` command should show the header. The compiler flags point to Homebrew's
libssh for this install. Use a different environment directory if you already
have an installation there that you want to keep separate.

<a id="linux"></a>
## Install on Linux

Choose the commands for your distribution.

**Ubuntu 24.04:**

```bash
sudo apt update
sudo apt install python3.12 python3.12-venv python3.12-dev build-essential libssh-dev
TV_ANSIBLE_PYTHON="$(command -v python3.12)"
```

**Debian 13:**

```bash
sudo apt update
sudo apt install python3 python3-venv python3-dev build-essential libssh-dev
TV_ANSIBLE_PYTHON="$(command -v python3)"
```

On Ubuntu 22.04, use a separately installed Python 3.11–3.13 with its matching
venv support and headers. Set `TV_ANSIBLE_PYTHON` to that interpreter's absolute
path and keep the system Python in place. On other distributions, use the
equivalent Python, compiler and libssh development packages.

Then run:

```bash
"$TV_ANSIBLE_PYTHON" -c 'import sys; assert (3, 11) <= sys.version_info[:2] <= (3, 13), sys.version; print(sys.version)'
TV_ANSIBLE_ENV="$HOME/.local/share/termiverma/ansible-factory"
"$TV_ANSIBLE_PYTHON" -m venv "$TV_ANSIBLE_ENV"
"$TV_ANSIBLE_ENV/bin/python" -m pip install \
  "ansible==11.5.0" "ansible-pylibssh==1.4.0"
```

<a id="verify"></a>
## Verify the installation

Use the executables from the same environment you will select in Termiverma:

```bash
TV_ANSIBLE_ENV="$HOME/.local/share/termiverma/ansible-factory"
"$TV_ANSIBLE_ENV/bin/ansible-playbook" --version
"$TV_ANSIBLE_ENV/bin/python" -c 'from importlib.metadata import version; from pylibsshext import session; print(version("ansible-pylibssh")); print("libssh import OK")'
"$TV_ANSIBLE_ENV/bin/ansible-galaxy" collection list ansible.netcommon
"$TV_ANSIBLE_ENV/bin/ansible-galaxy" collection list cisco.ios
"$TV_ANSIBLE_ENV/bin/python" -m pip check
printf '%s\n' "$TV_ANSIBLE_ENV/bin/ansible-playbook"
```

For the Cisco recipe, look for core **2.18.x**, pylibssh **1.4.0**, a successful
libssh import, both collections and a successful `pip check`. The last line is
the absolute path for Settings. For an existing installation, locate it with
`command -v ansible-playbook` and use the Python shown by its version output.

Factory supplies its own Ansible configuration and clears inherited
`ANSIBLE_*` variables. Make collections available through the selected
installation's normal search paths. Multiple user-level copies can show up in
`collection list`. [Ansible collection installation](https://docs.ansible.com/projects/ansible/latest/collections_guide/collections_installing.html).

<a id="termiverma"></a>
## Configure Factory

1. Open **Settings → Factory**. Paste the absolute executable path into
   **ansible-playbook path**, or use **Choose executable…**. Paste its expanded
   path, such as `/home/demo/.local/share/termiverma/ansible-factory/bin/ansible-playbook`.
2. Click **Test Ansible**. A saved manual path takes priority over discovery.
   **Available** confirms that the executable returns its version. Verify
   collections, libssh and connectivity separately.
3. Under **Platform mapping**, click **Add platform mapping**. For a Cisco IOS
   host whose Inventory platform is `cisco_ios`, use the values below. Match the
   actual platform value exactly and click **Save execution settings**.
4. Assign the host's account in **Hosts** and unlock Vault if using a saved
   password. Connect in a regular SSH tab first and verify the device's host key
   against a trusted fingerprint. Factory uses Termiverma's HostTrust.

| Setting | Cisco IOS example |
| --- | --- |
| Inventory platform | `cisco_ios` |
| Connection plugin | `ansible.netcommon.network_cli` |
| Ansible network OS | `cisco.ios.ios` |
| Inventory groups | Leave empty for this example |

![Termiverma 0.6.7 device settings with platform cisco_ios and a fictional login](assets/screenshots/02-device-platform.jpg)

In **Hosts**, open the device inspector to find **Platform**. Use that value
under **Inventory platform** in Factory.

Factory supplies `termiverma.factory.network_cli` at run time. Use the official
plugin name in the mapping. Network CLI accepts a saved password or one
accessible unencrypted private-key file. Vault SSH identities, agent-only
Network CLI, interactive passphrases or MFA, `enable`/`become` and Ansible
through a bastion are outside the current Ansible executor's supported modes.

<a id="playbook"></a>
## Run a first playbook

Save this as `ios-readonly.yml`:

```yaml
---
- name: Check Cisco IOS version
  hosts: termiverma_selected
  gather_facts: false
  tasks:
    - name: Read the device version
      cisco.ios.ios_command:
        commands:
          - show version
```

To validate the file syntax without connecting, run from its directory:

```bash
TV_ANSIBLE_ENV="$HOME/.local/share/termiverma/ansible-factory"
TV_SYNTAX_INVENTORY="$(mktemp)"
printf '[termiverma_selected]\nsyntax_only ansible_connection=local\n' > "$TV_SYNTAX_INVENTORY"
"$TV_ANSIBLE_ENV/bin/ansible-playbook" --syntax-check \
  --inventory "$TV_SYNTAX_INVENTORY" ios-readonly.yml
```

The temporary inventory contains only a syntax-check placeholder. Factory builds
its own `termiverma_selected` group from your selection for a real run.

In **Factory → Ansible**, add the local playbook, select one authorized lab host
and click **Run**. Review the resource and targets, then click **Queue job**.
Factory supplies host addresses, usernames, credentials and mapping from
Inventory. Keep these values out of the playbook. Local playbooks execute with
your OS account's permissions and may run delegated or local tasks. Review the
code as well as the selected hosts.

<a id="builtin-ssh"></a>
## Linux servers over SSH

Set the server's platform mapping to `ansible.builtin.ssh` and leave **Ansible
network OS** empty. Use an authorized key file or agent in a compatible
environment. For a saved Vault password, create a separate core 2.19 environment:

```bash
TV_SSH_ENV="$HOME/.local/share/termiverma/ansible-ssh"
"$TV_ANSIBLE_PYTHON" -m venv "$TV_SSH_ENV"
"$TV_SSH_ENV/bin/python" -m pip install 'ansible-core>=2.19,<2.20'
"$TV_SSH_ENV/bin/ansible-playbook" --version
printf '%s\n' "$TV_SSH_ENV/bin/ansible-playbook"
```

Set `TV_ANSIBLE_PYTHON` first as shown for your operating system. Select the
printed executable in Factory Settings. This environment contains builtin
modules. Install any extra collections your playbook needs. [Ansible SSH connection documentation](https://docs.ansible.com/projects/ansible-core/2.19/collections/ansible/builtin/ssh_connection.html).

<a id="troubleshooting"></a>
## Troubleshooting

| Symptom | Check |
| --- | --- |
| `libssh/libssh.h file not found` | Install libssh headers. On macOS, use the Homebrew prefix and compiler flags above. |
| Unsupported core or pylibssh version | Confirm the exact saved executable and its Python. Factory accepts core 2.18/2.19 and its Network CLI adapter requires pylibssh 1.4.x. |
| Missing collection or unknown module | Run `ansible-galaxy collection list` in the selected environment and review duplicate versions. |
| No supported Ansible targets | Check exact platform mapping, direct SSH, account and verified host key for each selected host. |
| `hosts` is required | Use `hosts: termiverma_selected` in each play that should run against the selection. |
| Output or final statistics are missing | Select **Show all devices** and **All statuses** to see controller output and find the first error. |
| Unknown or changed SSH host key | Verify the expected fingerprint through a trusted channel and review the key in an ordinary SSH tab. |

If Ansible works in the Linux system terminal but Local in Termiverma reports
`No module named 'encodings'`, compare the version check with this diagnostic:

```bash
env -u LD_LIBRARY_PATH -u LD_PRELOAD -u PYTHONHOME -u PYTHONPATH \
  "$HOME/.local/share/termiverma/ansible-factory/bin/ansible-playbook" --version
```

Use the executable you configured if its path differs. This affects only the
diagnostic process. Linux AppImage builds from 0.6.5 onward apply that isolation
to Factory's Ansible subprocesses.
