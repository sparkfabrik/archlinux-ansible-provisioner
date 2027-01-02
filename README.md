# README for Archlinux Ansible Provisioner

Welcome to the Archlinux Ansible Provisioner repository.

This project provides a comprehensive guide and a set of Ansible roles specifically designed to provision an Archlinux installation.

The purpose of this repository is to streamline the setup of Archlinux with a focus on personal and professional use.

## Disclaimer

Please be advised that this provisioner is provided **as-is**, with no warranty of any kind, either expressed or implied. It is intended solely for personal use, and its application is entirely at the user's own risk. The author(s) and contributor(s) of this repository are not responsible for any damage or loss resulting from the use of this provisioner.

It is also important to clarify that this provisioner is **not** intended to replace the official [Archlinux Installation Guide](https://wiki.archlinux.org/title/installation_guide).
The official guide is an invaluable resource for understanding the installation process and best practices for setting up Archlinux. Users are strongly encouraged to read and consult the official guide as a primary source of information.

## sf-toolbox — SparkFabrik Linux Toolbox

Standalone installer for SparkFabrik shared dev tools on Arch Linux, CachyOS, Omarchy, and Debian/Ubuntu. Works independently from the full system provisioner.

### Quick Bootstrap

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/sparkfabrik/archlinux-ansible-provisioner/main/bin/bootstrap.sh)
```

### Usage

```bash
sf-toolbox                              # Update all tools
TAGS=ai,glab sf-toolbox                 # Run specific tags only
SKIP_TAGS=gcloud sf-toolbox             # Skip specific tags
VERBOSE=1 sf-toolbox                    # Print the standard Ansible output
```

Sf-toolbox prints one line per task, with its messages, warnings and failures, and ends with a recap of what changed. The commands, output and errors of the last run are in `~/.cache/sparkdock/sf-toolbox.log`. The first run on a machine prints the standard Ansible output, because the compact one comes from the sparkdock clone that this run creates.

On Arch, CachyOS and Omarchy, sf-toolbox leaves the system alone when every toolbox package is installed; `sudo pacman -Syu` keeps them current. When it must install a package, it upgrades the whole system in the same step, because installing or upgrading packages alone is a partial upgrade, which Arch does not support.

### What Gets Installed

- **AI Coding**: opencode, openspec, codex
- **Desktop AI (opt-in)**: ChatGPT/Codex desktop (`chatgpt`) on supported platforms
- **Herdr desktop app**: on machines with a desktop session, next to the `herdr` TUI. On Arch x86_64 it comes with herdr-core (`hc`) from the SparkFabrik repository and updates with `pacman -Syu`, and earlier home-folder installs move to the packages; elsewhere it is installed once and updates itself. Arch x86_64 machines without a desktop session get herdr-core alone, so `hc machine add` finds it
- **Cloud/DevOps**: gcloud, glab, mkcert, docker (must be pre-installed; new networks use `172.16.0.0/12`, never `192.168.0.0/16`)
- **Task Runner**: just, ajust (SparkFabrik wrapper)
- **Utilities**: gum, Upterm
- **HTTP Proxy**: spark-http-proxy (local .loc domains)

### ChatGPT desktop and package sources

Recipe access is configured by default; desktop installation is opt-in. Use:

```bash
CHATGPT_DESKTOP=1 TAGS=chatgpt-desktop sf-toolbox
```

Set `CHATGPT_DESKTOP=1` to install or update the desktop app. On Arch, an installed legacy desktop package is migrated automatically, including without this flag. Selecting its tag alone does not install the app on a machine without it. Direct Ansible callers can pass `-e sf_toolbox_chatgpt_desktop=true`.

- **Arch Linux, CachyOS and Omarchy (x86_64 and ARM64):** sf-toolbox configures OpenAI's official signed pacman repository and installs `chatgpt-bin`. Package and database signatures are required. Installation includes a full system upgrade; later updates also arrive through `pacman -Syu`. No local package build is needed.
- **Ubuntu 24.04/26.04 and Debian 13 (x86_64 and ARM64):** the first installation uses [OpenAI's official `.deb`](https://learn.chatgpt.com/docs/linux/linux-app). It configures OpenAI's signed apt repository, which handles subsequent updates.
- **Other platforms:** the desktop app is skipped; the remaining toolbox continues normally.

**Existing Arch desktop installations:** a normal sf-toolbox run automatically replaces `chatgpt-desktop`, `chatgpt`, or Omarchy's `openai-codex-desktop` with the official `chatgpt-bin`. No opt-in flag is needed for this migration. Pacman handles the conflicting package replacement; sf-toolbox leaves user data and old build caches untouched. New installations still require `CHATGPT_DESKTOP=1`. OpenAI's launcher uses XWayland by default; native Wayland can be selected with `chatgpt --ozone-platform=wayland`. The retired recipe's `codex-desktop` alias and `codex-flags.conf` support are not carried over.

Launch it with `chatgpt`. The Codex CLI remains a separate tool. On Omarchy, its mise-managed CLI remains unchanged.

Sf-toolbox registers the SparkFabrik Git recipe source as `sparkfabrik-pkgbuilds` for the selected user in `~/.config/paru/paru.conf`, apart from the `sparkfabrik` pacman repository. Existing user settings are preserved. A new user configuration includes `/etc/paru.conf` when that file exists, retaining system defaults. The previous managed SparkFabrik block is removed from `/etc/paru.conf`; other users are not enrolled. If you use a custom `XDG_CONFIG_HOME`, include this file from your active paru configuration. Paru users can update recipes with `paru -Syu --mode repo,pkgbuilds`. Paru and yay receive `chatgpt-bin` updates from the official OpenAI pacman repository. Yay can build other checked-out recipes with `yay -Bi <directory>`. Sf-toolbox does not require or install either helper.

Sf-toolbox enables the signed SparkFabrik pacman repository by default on x86_64 Arch Linux and derivatives. The repository is published and includes `voice-strip`. Initial activation verifies repository availability and the public-key fingerprint. Install packages with `sudo pacman -Syu <package>`, for example `sudo pacman -Syu voice-strip`.

Run `SPARKFABRIK_ARCH_REPO=0 sf-toolbox` to skip binary repository configuration; this leaves an already configured repository in place. Direct Ansible callers can set `sf_toolbox_arch_repo: false`. System provisioning and direct role use keep the binary repository disabled by default. Recipe access does not require that channel.

For direct Ansible use, `sf_toolbox_chatgpt_desktop` defaults to `false` and `sf_toolbox_arch_pkgbuilds: false` disables paru configuration.

### Requirements

- Arch Linux, CachyOS, Omarchy, Debian, or Ubuntu
- `git`, `zsh`, `docker`, `curl`, `python3`

Sf-toolbox installs the Node.js runtime its npm packages need. On Arch and CachyOS it comes from the distribution packages, on Debian/Ubuntu from the Homebrew `node` formula, and the npm packages are installed system wide. On Omarchy, which ships no Node.js package, it comes from mise, selected with `mise use --global node` exactly as `omarchy install dev-env node` does, and the npm packages are registered with mise as `npm:<package>`, so `omarchy update` keeps them current alongside Omarchy's own tools. That state belongs to the user who runs sf-toolbox: on a machine with several developer accounts, each one runs sf-toolbox to get its own runtime and tools.

## About This Provisioner

This provisioner is based on Ansible and is structured into several roles for different aspects of the Archlinux setup:

### Playbooks/Roles Structure

```shell
playbooks/roles
├── bootstrap
├── gnome
├── logitech
├── nvidia
├── packages
└── system
```

- **bootstrap**: Bootstrap the base system using `pacstrap`, configure locales, hostname, time, and create the first sudoer user.
- **system**: Configure system services (e.g., bluetooth, audio, printing) and install some system dependencies.
- **gnome**: Install and configure Gnome Desktop Environment with extra packages, extensions, and custom shortcuts.
- **logitech**: Configure Logitech MX Master 2s mice with `logid`+`solaar`.
- **nvidia**: Install Nvidia drivers with `nvidia-prime` autodetection for hybrid graphics systems.
- **packages**: Install a comprehensive set of packages for development, multimedia, utilities, and more.

### Installation Guide

To install and use this provisioner, follow the detailed instructions provided in the [Installation Guide](INSTALLATION.md) section of this repository.

### Usage After Installation

This Ansible playbook is designed for both initial setup and subsequent adjustments. You can rerun the entire playbook or specific parts of it using tags.

For instance, to reapply Gnome configurations, use the following command:

```shell
TAGS=gnome-config CONFIG=./config/default.yaml make local-install-tags
```

## Contribution

Contributions to this repository are welcome. Please ensure that any contributions follow the existing structure and standards. For significant changes, open an issue first to discuss what you would like to change.

Enjoy your Arch Linux setup with this Ansible provisioner, and remember to use it wisely and at your own risk.
