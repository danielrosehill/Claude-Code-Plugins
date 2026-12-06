# Linux Sysadmin

25 plugins in this category. [All categories](README.md) · [Marketplace root](../../README.md)

```bash
/plugin marketplace add https://github.com/danielrosehill/Claude-Code-Plugins
```

---

#### Backup Planner

Plan, document, and implement a backup and data-protection strategy for the current project — from architecture discovery through script generation and restore drills.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-Backup-Planner-Plugin)

```
/plugin install backup-planner@danielrosehill
```

---

#### Batch Optical Archivist

Plan and burn batch M-Disc / BD-R / DVD archives from a source directory on Ubuntu, with copy multipliers for offsite duplicates. Wraps growisofs, xorriso, and dvd+rw-mediainfo; optional K3B handoff for manual fallback.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-Batch-Optical-Archivist-Plugin)

```
/plugin install batch-optical-archivist@danielrosehill
```

---

#### Conda Manager

Conda environments — list, validate, compare, back up, audit and clean up environments with AI assistance.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/conda-manager-plugin)

```
/plugin install conda-manager@danielrosehill
```

---

#### CopyQ Scripting

Foundational advanced clipboard scripting skills for CopyQ on Ubuntu Linux — CLI reference, custom commands, tab/item management, global shortcuts, and command bundle import/export.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-CopyQ-Scripting-Plugin)

```
/plugin install copyq-scripting@danielrosehill
```

---

#### Debugging

Debugging — capture logs, isolate issue, diagnose error, track bugs, with code/system/issue variants. Includes a KDE hotkey utility for capturing live system bugs.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-Debugging-Plugin)

```
/plugin install debugging@danielrosehill
```

---

#### Device Sync

Keep your computers in step. A git-backed task queue carries installs from one machine to the other, and an SSH comparison finds what has drifted. Successor to os-sync-agent.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Device-Sync)

```
/plugin install device-sync@danielrosehill
```

---

#### Docker Manager

Slash commands and subagents for managing Docker containers, Compose stacks, volumes, networks, and multi-environment deployments.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/docker-manager-plugin)

```
/plugin install docker-manager@danielrosehill
```

---

#### Easy Effects Manager

Manage Easy Effects on Linux: maintain a preset library, install/export presets, bind autoload to specific mics, test input levels, and set up clean voice-dictation chains. Works with Flatpak or native installs.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Easy-Effects-Manager)

```
/plugin install easy-effects-manager@danielrosehill
```

---

#### Filesystem Organiser

Filesystem organisation — scan, dedupe, cleanup, rename, sort for local directories and Google Drive, with local/gdrive variants. Includes organise-filesystem (modular modes) and super-organise (comprehensive single-pass) skills.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-Filesystem-Organiser-Plugin)

```
/plugin install filesystem-organiser@danielrosehill
```

---

#### Folder Tree Templates

Folder trees by date, file type, resolution, aspect ratio or drafts/final; composable; local, mounted or rclone.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Folder-Tree-Templates)

```
/plugin install folder-tree-templates@danielrosehill
```

---

#### Hotkey Builder (Ubuntu)

Free-key finder + shortcut builder for Ubuntu: probe keys, audit bindings, bind text macros. Checks and installs ydotool/input-remapper, records lsusb IDs, finds non-conflicting keys across KDE, GNOME, input-remapper, keyd and hwdb, and binds by the route that works on X11 or Wayland, then verifies.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-Ubuntu-Hotkey-Builder)

```
/plugin install hotkey-builder@danielrosehill
```

---

#### KDE Plasma

WORK IN PROGRESS — KDE Plasma (Wayland) runtime utilities plus an agent workspace: operate the desktop (KWin scripting, plasmoids, panels, virtual desktops & activities, shortcuts, themes, KDE Connect, Klipper, Baloo, KWallet, kwriteconfig, qdbus) and give Claude its own virtual desktop or headless sandbox KWin to launch and test GUI apps without taking over the user's screen. Pairs with a distro-layer plugin. Many runtime skills are unverified; global-shortcut writes are known not to apply on Plasma 6 Wayland.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-KDE-Plasma-Plugin)

```
/plugin install kde-plasma@danielrosehill
```

---

#### Linux BT

Bluetooth on Linux from the command line, because the desktop pairing dialogs are unreliable. Diagnose the adapter, scan, pair + trust + connect in one non-interactive bluetoothctl session, manage known devices (connect, disconnect, forget, battery) and reset the stack.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-Linux-BT-Plugin)

```
/plugin install linux-bt@danielrosehill
```

---

#### Linux Disk Space

Disk-full SOS and routine reclaim for Linux. `needspace` frees regenerable caches in seconds before the box locks up, then starts Claude in emergency mode. Read-only scanner plus skills for caches, Docker, duplicate/idle Python envs, node_modules, stale git clones, big files, duplicates, snap/flatpak/kernels; btrfs-aware.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-Linux-Disk-Space-Plugin)

```
/plugin install linux-disk-space@danielrosehill
```

---

#### Linux System Optimisation

Linux desktop toolkit: hardware-aware benchmarks and tuning, installed-package audit, crash/journal/boot/OOM debugging with proactive logging instrumentation, and Debian/npm packaging and release workflows. Disk-space work lives in linux-disk-space.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-Linux-System-Optimisation-Plugin)

```
/plugin install linux-system-optimisation@danielrosehill
```

---

#### Network Tmp

Overflow /tmp to a capped, self-wiping NFS share on a home server. For laptops whose /tmp is a small tmpfs (RAM) or whose disk is tight: an ext4 image exported over NFS, mounted on demand with a local-disk fallback, expired hourly after 24 h. Skills to set it up, route large temporary files there, and report and clean it.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-Network-Tmp-Plugin)

```
/plugin install network-tmp@danielrosehill
```

---

#### OPNsense Mgmt

Manage an OPNsense router/firewall via SSH and the OPNsense API — guided first-run onboarding, firewall rule inspection, network debugging, and host/log diagnostics. Per-host config is stored outside the plugin so the same install works across multiple environments.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Opnsense-Mgmt-Plugin)

```
/plugin install opnsense-mgmt@danielrosehill
```

---

#### Pipewire Skills

Claude Code skills for taming Pipewire/Wireplumber audio on Linux — manage default devices, persistent device-priority rules, per-app routing, mic level checks, and EasyEffects bindings.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-Pipewire-Skills-plugin)

```
/plugin install pipewire-audio@danielrosehill
```

---

#### Rclone Manager

Cloud storage admin as agent skills. First part, rclone: check and install it, add, list, edit and delete remotes, add, list, edit and remove mounts (systemd user units), back up and migrate the config, and look up the official rclone docs for any backend, command or flag.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Cloud-Storage-Tools-Plugin)

```
/plugin install cloud-storage-tools@danielrosehill
```

---

#### Shell Aliases

Bash aliases and z (zoxide) jump aliases via zalias: add, list, remove; setup installs zoxide + zalias.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Shell-Aliases-Plugin)

```
/plugin install shell-aliases@danielrosehill
```

---

#### Snap-It (BTRFS Snapshots)

Manage BTRFS snapshots via snapper and btrfs from Claude Code — create, list, diff, rollback, and prune subvolume snapshots. Includes /snap and /snap-before commands for one-shot and pre/post-paired snapshots around risky changes.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-Snap-It-Plugin)

```
/plugin install snap-it@danielrosehill
```

---

#### Synology Mgmt

Manage a Synology NAS via SSH — guided first-run onboarding, share/volume inspection, storage health, and file operations. Per-host config is stored outside the plugin so the same install works across multiple NAS environments.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Synology-Mgmt-Plugin)

```
/plugin install synology-mgmt@danielrosehill
```

---

#### System Recovery Mode

AI-assisted Linux system recovery — slash commands and agents (diagnose, logs, network, disk, services, packages) for diagnosing and fixing a broken system. Pairs with an optional GRUB/systemd installer that boots a minimal recovery TTY straight into Claude CLI.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-System-Recovery-Mode)

```
/plugin install system-recovery-mode@danielrosehill
```

---

#### Tooling

Seed a machine with Daniel Rosehill's public channels: Claude Code marketplaces, APT repo, F-Droid repos, CLIs, Hugging Face and GitHub projects. Ships the danielrosehill TUI.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Tooling)

```
/plugin install tooling@danielrosehill
```

---

#### Ubuntu Admin

Administer Ubuntu machines, desktop or server, locally or over SSH: health and diagnosis, packages (apt/snap/flatpak), systemd services and logs, Docker, storage and backups, networking, hardware and GPU drivers, displays, fonts, codecs, shell and dev environments. Supersedes linux-desktop-mgmt, linux-server-mgmt and sysadmin-homelab.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Ubuntu-Admin)

```
/plugin install ubuntu-admin@danielrosehill
```

---
