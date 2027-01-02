# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `VERBOSE=1 sf-toolbox` prints the standard Ansible output
- `sf-toolbox` syncs AI harness skills and agent profiles automatically every 4 hours when there are updates, keeping local changes. Set `"auto_sync": false` in `~/.config/sparkdock/harness.json` to turn it off
- `sf-toolbox` installs `dust` on Arch Linux and Debian/Ubuntu
- `sf-toolbox` installs `unzip` on Arch Linux and Debian/Ubuntu
- `sf-toolbox` installs `birdcp`, which copies files between your own NetBird devices, on Arch Linux x86_64 from the SparkFabrik pacman repository and on Debian/Ubuntu from Homebrew. Run `birdcp login` and `birdcp service install` once to set it up
- Added the Nerd Font symbols to sf-toolbox, so the sparkdock prompt icons show in any terminal font: `ttf-nerd-fonts-symbols` on Arch, the `font-symbols-only-nerd-font` Homebrew cask on Debian/Ubuntu
- `sf-toolbox` installs the ALSA library on Arch Linux and Debian/Ubuntu, so Playwright's Chromium starts
- `sf-toolbox` installs `uv` on Arch Linux and Debian/Ubuntu
- `sf-toolbox` installs `less` on Arch Linux and Debian/Ubuntu, so `bat` no longer warns about a missing pager
- `sf-toolbox` installs `rsync` on Arch Linux and Debian/Ubuntu
- `sf-toolbox` installs `btop` on Arch Linux and Debian/Ubuntu
- `sf-toolbox` cleans package caches weekly on Arch-based systems: `paccache` keeps two versions and drops uninstalled packages and stale download folders, and a user timer cleans the paru and yay caches, also on demand with `ajust aur-cache-clean`
- `sf-toolbox` installs the `herdr-core` package (`hc`) on Arch x86_64 machines without a desktop session
- `sf-toolbox` installs the NetBird client, `netbird` and `netbird-ui`, on Debian/Ubuntu from the NetBird apt repository with a pinned signing key; the package enables the daemon
- `sf-toolbox` installs the tools the sparkdock shell uses, as sparkdock does on macOS: `starship`, `fzf`, `zoxide`, `eza`, `bat`, `fd`, `chafa`, `thefuck`, `kubectl`, `kubectx` and `yadm`
- `sf-toolbox` installs Atuin: the `atuin` package on Arch Linux and the Homebrew `atuin` formula on Debian/Ubuntu
- `sf-toolbox` sets Docker's `default-address-pools` to `172.16.0.0/12` on Linux, when none is set, and prints the Docker restart and the networks still on `192.168` addresses
- `sf-toolbox` installs the NetBird client, `netbird` and `netbird-ui`, from the SparkFabrik Arch repository on x86_64, and enables `netbird.service`
- sf-toolbox points Codex shells at the agent-only kubeconfig `~/.local/state/agents/kube/config`, so agents no longer change `~/.kube/config`
- Update the Codex daemon when it falls behind the CLI.
- `sf-toolbox` now turns off Herdr desktop app telemetry (tag `herdr-app`): it sets `"telemetry": false` in `~/.config/herdr-app/settings.json`, enforced on every run, and a `settings.json` symlinked from a dotfiles repo stays a link
- Added a one-time herdr-core (`hc`) install to `sf-toolbox` (tag `herdr-app`) on machines with the Herdr desktop app and no working `hc`, from Herdr's release manifest with a `releases.herdr.dev` URL check, a sha256 check and no installer script
- Added the SparkFabrik layout for the Herdr desktop app to `sf-toolbox` (tag `herdr-layout`), installed with sparkdock's shared script and selected once on each machine
- Added PHP to `sf-toolbox`: the `php` package on Arch Linux, CachyOS and Omarchy, with the `iconv` extension enabled when it is not loaded yet, and the Homebrew `php` formula on Debian/Ubuntu
- Added `swapfile.disable_swap_partitions`: once the swapfile is active, turns off clear-text swap partitions and comments them out in fstab, without wiping them; requires `swapfile.configure_hibernate`
- Added `system.grub.cmdline_extra` to append kernel parameters, such as `amd_pstate=active`, that the GRUB task keeps across provisioning runs
- Added the Herdr desktop app to `sf-toolbox` (tag `herdr-app`): installed once from Herdr's release manifest with a `releases.herdr.dev` URL check, a sha256 check and no installer script, on machines with a desktop session, next to the `herdr` TUI, and updated by the app itself afterwards; a leftover app folder without its binary is installed again
- Added a `/opt/sparkdock` symlink to the sparkdock checkout (tag `claude-mods`), so the managed Claude Code settings load the `sparkfabrik-harness` plugin on Linux too ([sparkfabrik/sparkdock#664](https://github.com/sparkfabrik/sparkdock/pull/664))
- Added claude-usage to `sf-toolbox` (tag `claude-usage`), installed through the shared Sparkdock script with the desktop reader for GNOME, KDE or Waybar
- Added opt-in ChatGPT desktop installation to sf-toolbox: our reviewed recipe on Arch/CachyOS x86_64, Omarchy's own desktop package, and the official OpenAI `.deb` with signed apt updates on Ubuntu 24.04/26.04 and Debian 13; existing conflicting Arch packages are preserved
- Added SparkFabrik recipe-source configuration for paru, plus opt-in signed binary repository configuration with fingerprint verification and an availability check on activation
- sf-toolbox now registers writing guards for Claude and Codex; Codex hooks require review and trust through `/hooks`.

- Added Codex CLI to `sf-toolbox`: the `openai-codex` package from `extra` on Arch Linux and the `codex` Homebrew cask on Debian/Ubuntu, both of which ship the zsh completion, and Omarchy keeps owning codex through its own mise wrapper
- Added a zsh completion for `herdr` on Arch Linux: generated with `herdr completion zsh` during provisioning and installed into `~/.local/share/zsh/site-functions/_herdr`, for both the GitHub-release binary and the Omarchy pacman package (which ships no completion). Skipped on Debian/Ubuntu, where the Homebrew formula ships its own completion
- Added Upterm to `sf-toolbox`: Arch Linux and Omarchy install pinned checksum-verified upstream release binaries, while Debian/Ubuntu install the upstream Homebrew cask; the shared Sparkdock recipes provide the same workflows through Linux `ajust`
- Added a `claude-output-style` task that defaults Claude Code's output style to `Concise`. Output styles modify the system prompt, so the guidance is prompt-cached and survives context compaction, unlike a CLAUDE.md entry. The task calls sparkdock's `claude-output-style.py`, which writes the key only when no style is set, so a developer who picks another one keeps it across provisioning runs; `/config` still wins per project and `ajust claude-output-style-reset` removes it. Skipped with a warning when the sparkdock checkout is absent, matching the gh-gate task ([sparkfabrik/sparkdock#600](https://github.com/sparkfabrik/sparkdock/pull/600))
- The `sf-toolbox` role now installs the SparkFabrik Omarchy theme on Omarchy machines (tag `omarchy-theme`): the theme is cloned the way Omarchy installs extra themes, as a git checkout under `~/.config/omarchy/themes`, so `omarchy theme update` keeps it current, and the theme's screensaver hook is installed into `~/.config/omarchy/hooks/theme-set.d`, which Omarchy does not rewrite. The theme stays available in the theme switcher without being applied: set `sf_toolbox_omarchy_theme_set` to apply it. Override the source with `sf_toolbox_omarchy_theme_repo`, `sf_toolbox_omarchy_theme_name` and `sf_toolbox_omarchy_theme_version`
- Mission Control now reads the developer's GitLab work: one card per project they actually worked on recently (named after the client for customer groups and after the project itself for internal ones), with open issues, merge requests, review requests and replies, an activity sparkline, the latest issues and merge requests as clickable rows, and quick actions for GitLab, issues, a terminal in the project and its local site. Alongside: recent pipeline history grouped per project (green runs included, most recently active first), the items waiting on the developer grouped per project and split between open and closed, their own open merge requests, and a weekly activity chart. Backed by a single cached `sf-toolbox-status gitlab` call, and reachable with `CTRL + SUPER + ALT + S` (configurable through `sf_toolbox_mission_control_key`)
- Added SparkFabrik Mission Control, a fullscreen overlay for the Omarchy widget (summon it from the popup button or `omarchy-shell shell summon sparkfabrik.toolbox`): branded project cards built from Docker compose labels (name, git branch, running/total container bar, spark-http-proxy vhosts with per-service icons, click or Enter opens the site, Ctrl+T opens a floating terminal in the project), a compact system status grid, and the developer's open merge requests on the company GitLab (click opens the MR). Backed by two new `sf-toolbox-status` data modes: `projects` and `mrs`
- The Omarchy widget now reacts to Docker in real time: a long-running `docker events` stream refreshes the status the moment any container starts or dies, with no polling. Upgrade actions run in Omarchy's branded floating presentation terminal instead of a bare terminal window, and every status row and section header carries a themed icon
- Extended the Omarchy bar widget for macOS menu bar parity and instant refreshes: a new `agents` subsystem in `sf-toolbox-status` (AI agent skills cache freshness, with an `ajust sf-harness-sync` action row), declarative Tools and Company entries from a `menu.json` shipped with the plugin (same schema as the macOS menu bar, `requires_binary` gating included), a post-action IPC refresh so status dots update the moment an upgrade terminal finishes, a pacman post-transaction hook (`/etc/pacman.d/hooks/sparkfabrik-toolbox.hook`) that refreshes the packages row instantly via a watched stamp file, and click-to-refresh on every status row
- Added a SparkFabrik Omarchy bar widget (`sparkfabrik.toolbox`, omarchy-shell bar-widget plugin) mirroring the macOS sparkdock menu bar: at-a-glance status for toolbox/sparkdock freshness, pending pacman/AUR package updates, the HTTP proxy, Docker, and gcloud/glab/gh auth, with one-click upgrade actions run in a terminal. Backed by the new `sf-toolbox-status` checker (`/usr/local/bin`), which mirrors sparkdock's `sparkdock-check-updates` exit-code contract (0=updates, 1=fresh, 2=error, 3=not configured) and adds an aggregated `--json` mode. Installed by the `sf-toolbox` role only when Omarchy is detected (tag `omarchy-bar`)
- On Omarchy, `sf-toolbox` now delegates tools that Omarchy already manages through mise (claude, gh, opencode, copilot) instead of installing a second copy: a new detection task inventories the Omarchy mise wrappers in `~/.local/bin` and the Claude Code installer, `github-cli`/`opencode` pacman packages, and the `@github/copilot` npm global are skipped when the corresponding wrapper exists. One tool, one owner: `omarchy update` keeps those tools current and its migrations would revert competing installs anyway
- Added `herdr` (terminal multiplexer for coding agents, https://herdr.dev) to `sf-toolbox`: GitHub-releases binary install on Arch (no AUR), Homebrew on Debian/Ubuntu, with automatic version management like `rtk`
- `sf-toolbox` now installs and refreshes global OpenSpec skills and prompt commands (`~/.claude/skills/openspec-*`, `~/.claude/commands/opsx/*`) for Claude during provisioning by running `ajust sf-openspec-install-global claude`, mirroring the macOS sparkdock provisioning; idempotent and skipped when the OpenSpec CLI is absent ([sparkfabrik/sparkdock#521](https://github.com/sparkfabrik/sparkdock/pull/521))
- Enable the Claude Code `gh` skill gate automatically in the `sf-toolbox` role by running the sparkdock-installed `claude-gh-gate.py enable` (blocks raw `gh` commands until the `gh` skill is loaded), with a fallback warning to run `ajust claude-gh-gate-enable` manually if the sparkdock script is missing. Mirrors the existing caveman/rtk setup pattern and the macOS sparkdock provisioning.
- Install `spark-http-proxy` on Linux via a git clone + symlink (under `~/.local/spark/http-proxy/src`) instead of a standalone downloaded script, mirroring the macOS sparkdock mechanism. This makes `spark-http-proxy self-update` work, keeps the compose file in sync with the CLI, and deterministically updates to the latest `main` on every provision. Migrates existing installs by replacing the standalone CLI file with a symlink and removing the now-stale standalone `compose.yml` that would otherwise shadow the clone
- Added `http-proxy-install-update` ajust recipe (group `http-proxy`) for parity with macOS sjust; updates `spark-http-proxy` via the CLI's own `self-update` (git-pulls the clone it was installed from), so it needs no provisioner checkout or config
- Fixed the `provision-tags` ajust recipe default `provisioner_path` (`$HOME/provisioner` → `/opt/archlinux-provisioner`, where `bootstrap.sh`/`install.linux` install the provisioner) so provisioner-tag recipes find the checkout without manually setting `AJUST_PROVISIONER_PATH`
- Configured `*.loc` local DNS resolution on all OSes (including Debian/Ubuntu) by invoking `spark-http-proxy configure-dns` during `sf-toolbox` provisioning
- Added `ripgrep` (`rg`) to `sf-toolbox` packages for both Arch Linux (pacman) and Debian/Ubuntu (Homebrew)
- Added language server binaries for Claude Code's official code-intelligence plugins to the `sf-toolbox` role so org-level `enabledPlugins` can wire them in without per-machine setup: `intelephense`, `typescript`, `typescript-language-server`, `pyright` via npm (covers `php-lsp`, `typescript-lsp`, `pyright-lsp` plugins) and `gopls` via pacman on Arch / Homebrew on Debian/Ubuntu (covers `gopls-lsp` plugin). LSP processes only spawn when matching file extensions are present in the workspace, so devs not working in a given language pay no runtime cost
- Switched Claude Code from `claude-code` (stable) to `claude-code@latest` cask on Debian/Ubuntu, which tracks latest releases instead of pinned stable versions; includes migration task to auto-uninstall old cask
- Added `/usr/local/bin/sparkfabrik-claude-code-otel-headers` — Claude Code OTLP `otelHeadersHelper` script, sourced from sparkdock ([sparkfabrik/sparkdock#483](https://github.com/sparkfabrik/sparkdock/pull/483)).
- Added automatic caveman configuration via sparkdock setup script (`sjust/scripts/caveman/setup.sh`) in `sf-toolbox` role, with fallback warning to run `ajust sf-caveman-install` manually
- Added automatic rtk configuration via sparkdock setup script after installation, with fallback warning to run `ajust sf-rtk-setup` manually
- Added rtk-ai (Rust Token Killer) installation to `sf-toolbox` role with automatic version management from GitHub releases
- Added GitHub Copilot CLI as a managed sf-toolbox coding agent (npm on Arch, brew cask on Debian/Ubuntu)
- Added Claude Code as a managed sf-toolbox coding agent (curl installer on Arch, brew cask on Debian/Ubuntu)
- Added Homebrew cask support to sf-toolbox packages task for Debian/Ubuntu
- Added `--help` / `-h` flag to `sf-toolbox` with colored output and OS detection display
- Added `playbooks/roles/sf-toolbox/` role with per-tool task files (packages, gcloud, ai, glab, ajust, http-proxy)
- Added `detect` section in toolbox package definitions for binary detection in the installer
- Added clean arch/debian separation in toolbox package definitions with dotted-path support in the parser

### Changed

- `sf-toolbox` prints one line per task and a recap of the changes, and saves the full detail in `~/.cache/sparkdock/sf-toolbox.log`
- `sf-toolbox` installs the Herdr desktop app and herdr-core (`hc`) from the SparkFabrik Arch repository on x86_64 (tags `herdr`, `herdr-app`), and moves home-folder installs to the `herdr-app` and `herdr-core` packages without stopping running terminals
- Switched ChatGPT desktop on Arch, CachyOS and Omarchy to OpenAI’s signed pacman repository; installed legacy desktop packages migrate automatically, while new installations remain opt-in

- The GRUB menu no longer lists an "(EFI BootNext)" entry for every firmware boot option: the `system` role sets `GRUB_DISABLE_BOOTNEXT=true`
- Enabled the signed SparkFabrik binary repository by default for sf-toolbox on x86_64 Arch Linux, with `SPARKFABRIK_ARCH_REPO=0` to skip configuration
- `sf-toolbox` now runs `gcloud components update` on every provisioning pass, so an existing Google Cloud SDK in `/opt/google-cloud-sdk` is kept current instead of staying pinned at the version installed on first provision
- Delegated `*.loc` systemd-resolved configuration to the `spark-http-proxy` CLI and removed the bespoke `docker` role drop-in (`docker-dev-dns.conf`, `172.17.0.1:19322`); the CLI now writes `http-proxy.conf` (`127.0.0.1:19322`). Legacy `~docker`/dnsdock routing is no longer configured
- Replaced the obsolete Python `yq` package (pacman) with `go-yq`, the mikefarah Go yq v4 (`extra` repo); the old `yq` is now removed first since the two packages conflict
- Homebrew formulae, casks, and rtk now install with `state: latest` so packages upgrade on every run
- Split rtk installation by OS: GitHub releases on Archlinux, Homebrew on Debian/Ubuntu
- Moved `github-cli` (gh) installation from `packages` role to `sf-toolbox` role with Debian/Ubuntu support via Homebrew
- Moved GitHub Copilot CLI installation from `packages/tasks/development.yml` to sf-toolbox role
- Disabled Google Cloud SDK usage reporting both at install time (`--usage-reporting false`) and persistently via `gcloud config set core/disable_usage_reporting true` to avoid sending telemetry to Google
- Moved opencode base configuration from `~/.config/opencode/opencode.json` to `/etc/opencode/opencode.json` (user-owned, in a `root:root` directory) to support user-local overrides via `~/.config/opencode/opencode.json`
- Added automatic cleanup of duplicate `~/.config/opencode/opencode.json` when identical to the shipped source, with a warning when the file contains non-custom content
- Standardized all shell variable references in `bin/install.linux` to use curly braces syntax (`${VAR}`)
- Moved `config/toolbox-packages.yml` into `playbooks/roles/sf-toolbox/vars/main.yml` (auto-loaded by Ansible, no more `include_vars`)
- Renamed `playbooks/toolbox.yml` to `playbooks/sf-toolbox.yml` for consistent naming with the `sf-toolbox` role and installer
- Restructured toolbox package config from flat keys to nested `arch`/`debian`/`common` sections
- Moved `src/scripts/parse-packages.py` to `bin/common/parse-toolbox-packages.py` with support for dotted key paths
- Moved `just`/`gum` package installation from sparkdock role to sf-toolbox role
- Moved ajust setup (wrapper, justfile, completion, recipes) from sparkdock role to sf-toolbox role
- Stripped sparkdock role down to git clone + agent resources sync only
- Simplified `bin/install.linux` — removed conflict detection/removal, removed plan presentation, added detect/inform status display
- Removed invasive apt package and PPA source removal on Debian (Homebrew PATH precedence handles conflicts)
- Updated `system.yml` to import sf-toolbox role (alongside existing roles)

### Fixed

- The installer gets the `kewlfft.aur` Ansible collection from GitHub, pinned to `v0.13.1`, so it runs while Ansible Galaxy is down
- `sf-toolbox` on Arch Linux no longer reports its own tools as conflicts when `PATH` lists `/usr/sbin` before `/usr/bin`, as Herdr panes do
- `sf-toolbox` completes on a fresh Arch install: the agent sync runs after `gum` is installed, and the SparkFabrik repository database is synced when it is missing
- `sf-toolbox` on Arch stops with a message to run it again when its system upgrade replaces Ansible or Python packages, instead of crashing later in the run
- `sf-toolbox` removes the legacy `sparkfabrik-plugins` Claude Code marketplace, its `@sparkfabrik-plugins` plugins and their cache through the Sparkdock cleanup script, which failed with `Repository not found` without access to the private repository; the plugins come from the claude.ai organization sync
- The `herdr` agent skill setup now runs after the Herdr desktop app install and also with the `herdr-app` tag, so a first run also writes the manuals for `hc` (herdr-core) and `herdr-app` ([sparkfabrik/sparkdock#697](https://github.com/sparkfabrik/sparkdock/pull/697))
- Fixed `sf-toolbox` breaking Arch packages with a partial upgrade: it no longer upgrades its packages alone, does nothing when every package is installed, and runs a full `pacman -Syu` in the same step when it must install one
- Fixed `sf-toolbox` skipping the PHP `iconv` setup silently when `php` does not start; it now prints the error and asks to run `sudo pacman -Syu`
- The swapfile role no longer deletes and recreates the swapfile on every run, which changed its offset and broke resume from hibernation; it is recreated only when `swapfile.size` changes
- Hibernation on a swapfile no longer writes `resume=` lines into `/etc/mkinitcpio.conf` or a `[Service]` block into `/etc/systemd/logind.conf`: the memory check bypass moves to a `systemd-logind.service` drop-in and the stray lines are removed
- The GRUB task no longer resets `resume=` to the swap partition when hibernation uses the swapfile, and the swapfile role now updates any existing `resume=` and `resume_offset=` instead of only `resume=PARTLABEL=swap`
- `paru -Syu` no longer fails with `could not find all required packages: sparkfabrik/chatgpt-desktop`: the paru recipe source is renamed to `sparkfabrik-pkgbuilds`, apart from the `sparkfabrik` pacman repository, and existing user configurations are updated on the next run
- `sf-toolbox` no longer fails on Arch Linux when an alternative Node.js package such as `nodejs-lts-krypton` is installed: it installs only the runtime packages that are still missing
- Initialize the pacman signing key when missing, even if the keyring directory already exists, before trusting the SparkFabrik repository key
- Fixed `sf-toolbox` never upgrading Arch toolbox packages such as `openai-codex` and `opencode`: the pacman task now refreshes the package database and installs the latest version
- Trust the `sf-toolbox` Homebrew taps on Debian/Ubuntu, which Homebrew 7 otherwise refuses to load formulae and casks from
- Runs no longer print the Python interpreter discovery warning on every play: an `ansible.cfg` sets `interpreter_python = auto_silent`, which keeps the discovery and drops the warning
- The Omarchy bar widget and theme tasks pass `OMARCHY_PATH` to the `omarchy-*` commands they call, which failed with `OMARCHY_PATH is not set` because Ansible runs neither the profile nor the bash rc chain that exports it
- `sf-toolbox` installs the Node.js runtime its npm packages need instead of failing with `Failed to find required executable "npm"`: distribution packages on Arch and CachyOS, the Homebrew `node` formula on Debian/Ubuntu, and on Omarchy the mise runtime and mise-registered `npm:` packages that `omarchy update` keeps current
- On Omarchy, `sf-toolbox` removes the toolbox npm packages that earlier runs installed into `/usr`, which shadowed the mise-managed copies, and warns when a pacman `nodejs` shadows the mise runtime
- Read `os_family` and `architecture` through `ansible_facts` in the `sparkfabrik-repository` role, removing the `INJECT_FACTS_AS_VARS` deprecation warnings
- On Omarchy, `sf-toolbox` recognizes the tools Omarchy declares in its system mise configuration again, so `@github/copilot` is no longer registered a second time
- Detect the invoking user before recipe configuration during full provisioning and create personal paru files as that user

- Configure SparkFabrik paru recipes per user, preserve existing settings, and migrate the previous managed system-wide entry

- Explain how to recover from stale Arch package databases.

- Keep the `claude-gh-gate` provisioning tag limited to Claude; use `codex-writing-guard` for Codex or `writing-guard` for both.

- Fixed the `sf-toolbox` tasks that invoke sparkdock scripts passing the interpolated path as a free-form command string, which is tokenized on whitespace, so a `sparkdock.path` containing a space resolved to the wrong script and failed the run. The caveman, herdr, rtk and Claude gh-gate tasks now use the `argv` form.
- Fixed Mission Control costing 40 GitLab API calls and 13.5 seconds per cold refresh. The per-project fan-out (metadata, issues, merge requests, pipelines and a comment feed, times every project) is now a single GraphQL query: 11 calls and about 7 seconds. The query also returns the last note timestamp per item, so ordering by real activity no longer infers it from a project-wide event feed. `SF_GITLAB_MAX_PROJECTS` caps how many projects are enriched, default 6
- Fixed the Mission Control attention list being mostly its own echo: every issue or merge request an agent writes for the developer carries an "on behalf of @user" header, which GitLab turns into a todo addressed back at them, 76 of 79 mentions on a real account. Self-authored todos are dropped for mentions only, since a self assignment or a failed build on a pipeline the developer started is real signal, and the count is reported as `totals.self_mentions_dropped`
- Fixed provisioning deleting the Mission Control client group configuration on every run. The task owned the `SF_GITLAB_CLIENT_GROUPS` line unconditionally, and sf-toolbox has no mechanism for machine-local variables, so with `sf_toolbox_gitlab_client_groups` undefined the only configuration a developer can set was removed and every project fell back to generic naming. The line is managed when the variable is defined; undefined leaves a hand-written config alone, defined and empty still removes it
- Fixed each Omarchy task deciding for itself whether it is running on Omarchy: the widget and the theme tasks carried their own `stat` of `/usr/share/omarchy`, and neither recognised an Omarchy image, since Ansible reports the distribution as Archlinux. `omarchy_detected` is now the single control, set under the `always` tag from `ID=omarchy` in `/etc/os-release` or the presence of the installation directory, and every Omarchy task gates on it
- Fixed three edge cases in the Omarchy theme install: the clone failed on a machine whose user themes directory did not exist yet, the migration of a hand-installed copy passed its paths through a shell word split, and the active-theme check compared by substring, so a theme whose name is a prefix of the active one counted as already applied
- Fixed Mission Control's project naming assuming one GitLab layout: the groups that hold one subgroup per client were hard-coded in `sf-toolbox-status`, so the rule only worked for that layout. The list is configuration now, `SF_GITLAB_CLIENT_GROUPS` in `~/.config/sparkfabrik-toolbox/config`, written by the `omarchy-bar` task from `sf_toolbox_gitlab_client_groups`. The environment variable wins whenever it is set, the config file is read with or without an `export` prefix and with a trailing comment, and emptying the Ansible variable removes the line instead of leaving a stale one. With nothing configured every project is named after the project itself

- Fixed the Mission Control project cards giving no sign of how their issues and merge requests are ordered, and ordering them by a timestamp that ignores comments. GitLab does not always move an issue's `updated_at` when someone comments, so each project's comment feed now supplies the missing time and the rows are ordered by the later of the two. Every row carries its age at the right edge
- Fixed the `sf-toolbox` conflict detector reporting Homebrew-managed tools as standalone binaries and telling the user to `sudo rm` them, which broke Homebrew's link bookkeeping. The Omarchy mise-wrapper check grepped whole binaries for `mise use -g`, a string glab embeds in its own upgrade help. The check is now scoped to real non-symlink files under `~/.local/bin`, the one directory `omarchy-mise-install` writes wrappers to, and uses `grep -I` so a compiled binary never matches on its own documentation
- Fixed the `sf-toolbox` Homebrew tap task failing the whole provisioning run when Homebrew clones the tap successfully and then exits with `Error: Broken pipe`, a flake that has broken CI on `main` more than once. The task now retries and treats that specific message as success, because the tap is already in place
- Fixed the `sf-toolbox` conflict detector reporting Omarchy's mise-managed tools (claude, gh) as conflicts to remove and misclassifying `/usr/bin/glab`: mise wrappers, shims, and install directories are now recognized as a delegated provider and skipped
- Fixed `sf-toolbox-status` reporting "updates available" for a clone with local commits ahead of upstream: freshness now counts only commits behind (`git rev-list HEAD..upstream`), so a feature branch in progress reads as up to date
- Fixed `sf-toolbox` shadowing Omarchy's packaged herdr: on systems where herdr is installed via pacman (Omarchy ships it), the GitHub-release copy in `/usr/local/bin/herdr` took PATH precedence over `/usr/bin/herdr` and drifted from the packaged version. The role now removes the `/usr/local/bin` copy and skips the GitHub-release install when the pacman package is present
- Fixed the `sf-toolbox` conflict detector classifying Omarchy's mise wrappers (for example `~/.local/bin/claude`) as sf-toolbox-managed installs, which hid real ownership conflicts from the pre-install report
- Fixed `sf-toolbox` Claude Code never upgrading on Arch Linux. The `claude --version` detection ran without `~/.local/bin` on `PATH`, so it failed even when Claude Code was installed there, causing the official installer to re-run on every provision while a real upgrade never happened. The detection now includes `~/.local/bin` on `PATH`, and when Claude Code is already present the role runs `claude update`, matching the `state: latest` upgrade behavior of the Debian/Ubuntu Homebrew cask path
- Fixed `sf-toolbox` Homebrew package installs failing on Debian/Ubuntu with "Bubblewrap is installed but cannot create a rootless sandbox" when building source-only formulae (e.g. `opencode`). Homebrew 6.0 enables a Bubblewrap build sandbox on Linux by default, which fails on distros that restrict unprivileged user namespaces (Ubuntu 24.04+ AppArmor). The brew install tasks now set `HOMEBREW_NO_SANDBOX_LINUX=1`, and the managed Homebrew shellenv (`/etc/profile.d/homebrew.sh`, `~/.zshrc`, `~/.bashrc`) exports it so manual `brew` commands work too, without relaxing kernel or AppArmor hardening
- Fixed `sf-toolbox` failing with "PyYAML is not installed" when a Homebrew `python3` shadows the system interpreter on `PATH`; the installer now selects a `python3` that has PyYAML (preferring `/usr/bin/python3`) for the toolbox package parser
- Fixed `sf-toolbox` npm packages (e.g. `@fission-ai/openspec`) never upgrading after first install by switching the Arch and Debian/Ubuntu npm install tasks from `state: present` to `state: latest`, matching the existing Homebrew behavior
- Fixed rtk not detected by sf-toolbox conflict system; added `rtk` to `toolbox.detect` list and `is_sf_managed()`, removed redundant per-role `which -a` detection that didn't feed into the conflict resolver
- Fixed `resolve_repo_dir` in `bin/install.linux` always preferring `/opt/archlinux-provisioner` over local checkout, preventing local development testing
- Fixed `sf-toolbox` OS detection to treat `CachyOS` as `Archlinux`
- Fixed `sf-toolbox` symlink breaking `SCRIPT_DIR` resolution by resolving symlinks with `readlink -f` before computing the directory

### Removed

- `sf-toolbox` no longer migrates an npm-installed Codex: the conflict check reports it with the removal command
- Removed the legacy `tmate` AUR package from full Arch Linux provisioning; `sf-toolbox` also removes existing `tmate` and third-party Upterm packages before installing the upstream binary
- Removed `playbooks/roles/packages/tasks/ai.yml`, `glab.yml`, `gcloud.yml`, `homebrew.yml` (merged into sf-toolbox)
- Removed `playbooks/roles/docker/tasks/sparkfabrik-http-proxy.yml` (merged into sf-toolbox)
- Removed `playbooks/roles/sparkdock/tasks/packages-arch.yml` and `packages-debian.yml` (merged into sf-toolbox)
- Removed sparkdock zshrc sourcing (replaced by ajust shell integration)
- Added GitHub Actions CI workflow testing the toolbox playbook on Ubuntu 24.04, Ubuntu 26.04, and Arch Linux
- Added `bin/install.linux` single-command installer/updater (`sf-toolbox`) with detect→plan→confirm→execute flow, gum integration, and conflict removal on Debian
- Added `playbooks/toolbox.yml` lightweight playbook for company tooling only (sparkdock, AI, glab, gcloud, http-proxy) without full system provisioning
- Added `config/toolbox-packages.yml` as single source of truth for package definitions consumed by both shell and Ansible
- Added `src/scripts/parse-packages.py` stdlib-only YAML parser for shell consumption
- Added `bin/common/logging.sh` shared logging helpers (sourced from sparkdock) with gum integration and ANSI fallback
- Added Debian/Ubuntu compatibility for sparkdock, AI tooling, and shell setup using Homebrew as the package manager for dev tools on Debian systems
- Added Homebrew bootstrap task that auto-installs linuxbrew on Debian/Ubuntu systems
- Added OS-specific task file split pattern (e.g., `packages-arch.yml` / `packages-debian.yml`) to keep platform logic separated
- Added `gum spin` wrapper for headless `sparkdock-agents-sync` execution in non-interactive Ansible context
- Added CHANGELOG.md following Keep a Changelog conventions
