# Linux Directory Structure

A reference for the top-level directories on a Linux system and what each one is for.

Linux follows the **Filesystem Hierarchy Standard (FHS)**. Everything starts from a single root, written `/` — there are no drive letters like `C:` on Windows. Every other directory hangs off `/`.

```text
/
├── bin   -> essential user command binaries (ls, cp, cat)
├── sbin  -> essential system admin binaries (fdisk, reboot)
├── lib   -> shared libraries for /bin and /sbin
├── usr   -> most user-space programs and data
├── boot  -> kernel and bootloader files
├── etc   -> system-wide configuration files
├── opt   -> optional add-on application software
├── srv   -> data served by the system (web, ftp)
├── home  -> personal directories for normal users
├── root  -> home directory of the root user
├── var   -> variable data: logs, caches, mail
├── tmp   -> temporary files (cleared on reboot)
├── run   -> runtime data since last boot
├── dev   -> device files (sda, tty, null)
├── proc  -> virtual fs: kernel and process info
├── sys   -> virtual fs: devices and drivers
├── mnt   -> manual mount point
└── media -> auto-mounted removable media
```

> See the [Linux commands index](commands/README.md) for the command reference.

---

## The root directory

### `/`
The **root** of the entire filesystem. Every file and directory lives somewhere under `/`.
```bash
ls /
```

> Don't confuse `/` (the root of the filesystem) with `/root` (the home directory of the root user).

---

## Essential system directories

| Directory | Name | What it's for |
|---|---|---|
| `/bin` | binaries | Essential user command binaries (e.g. `ls`, `cp`, `cat`) needed even in single-user mode. Often a symlink to `/usr/bin`. |
| `/sbin` | system binaries | Essential binaries for system administration (e.g. `fdisk`, `ip`, `reboot`), mostly run by root. Often a symlink to `/usr/sbin`. |
| `/lib` | libraries | Shared libraries needed by the binaries in `/bin` and `/sbin`. Often a symlink to `/usr/lib`. |
| `/usr` | Unix system resources | The bulk of user-space programs and data: `/usr/bin`, `/usr/sbin`, `/usr/lib`, `/usr/share`. Read-only in normal use. |
| `/boot` | boot | Files needed to boot the system: the kernel (`vmlinuz`), initramfs, and the bootloader (GRUB). |

---

## Configuration and services

| Directory | Name | What it's for |
|---|---|---|
| `/etc` | et cetera | System-wide configuration files and startup scripts. Plain text, e.g. `/etc/fstab`, `/etc/hosts`, `/etc/ssh/`. |
| `/opt` | optional | Add-on application software packages installed outside the package manager (self-contained third-party apps). |
| `/srv` | service | Data served by the system, e.g. files for web or FTP servers. |

---

## Users and home directories

| Directory | Name | What it's for |
|---|---|---|
| `/home` | home | Personal directories for normal users, e.g. `/home/marcus`. User files, settings, and downloads live here. |
| `/root` | root home | The home directory of the **root** (administrator) user. Kept separate from `/home`. |

---

## Variable and temporary data

| Directory | Name | What it's for |
|---|---|---|
| `/var` | variable | Data that changes as the system runs: logs (`/var/log`), mail, print queues, caches, and databases. |
| `/tmp` | temporary | Temporary files for any program. Usually cleared on reboot — don't store anything you want to keep. |
| `/run` | run | Runtime data for processes started since the last boot (PID files, sockets). Lives in RAM and is cleared on reboot. |

---

## Devices and kernel interfaces

| Directory | Name | What it's for |
|---|---|---|
| `/dev` | devices | Device files representing hardware, e.g. disks (`/dev/sda`), terminals (`/dev/tty`), and special files like `/dev/null`. |
| `/proc` | processes | A virtual filesystem exposing kernel and process info, e.g. `/proc/cpuinfo`, `/proc/meminfo`. Not real files on disk. |
| `/sys` | system | A virtual filesystem exposing the kernel's view of devices, drivers, and hardware. |

---

## Mount points

| Directory | Name | What it's for |
|---|---|---|
| `/mnt` | mount | A generic spot to temporarily mount a filesystem by hand (e.g. a disk you're inspecting). |
| `/media` | media | Where removable media (USB drives, CDs) is automatically mounted. |

---

## Where does installed software go?

When you install something like Docker, VS Code, or Ollama, the **program** and your **personal settings** for it end up in different places. The program is shared system-wide (one copy for all users); each user gets their own config under their home directory.

### The program (binaries, libraries)

Where it lands depends on *how* you install it:

| Install method | Where it goes | Needs `sudo`? |
|---|---|---|
| Distro package manager (`apt`, `dnf`) | `/usr/bin`, `/usr/lib`, `/usr/share`; config in `/etc` | Yes |
| Compiled yourself / a manual install script | `/usr/local/bin`, `/usr/local/lib` (this is what `/usr/local` is *for*) | Yes |
| Self-contained third-party app | `/opt` | Yes |
| User-only installs (`pip install --user`, `npm` user prefix, Flatpak `--user`, `cargo install`) | `~/.local/bin`, `~/.local/lib` | No |

> System-wide installs need `sudo` precisely *because* those directories are owned by root, outside your home dir.

### Your settings and data (per user)

Config, caches, and data for each tool live under your home directory:

| Location | What's there |
|---|---|
| `~/.config/<app>` | App configuration (modern standard, e.g. `~/.config/Code`). |
| `~/.local/share/<app>` | App data files. |
| `~/.cache/<app>` | Re-downloadable cache data. |
| `~/.<app>` | Older-style per-app dirs, e.g. `~/.docker`, `~/.ollama`, `~/.ssh`. |

Examples for the tools above:

| Tool | Binary (typical) | Your data in home |
|---|---|---|
| Docker | `/usr/bin/docker` | `~/.docker/` (CLI config) |
| VS Code | `/usr/bin/code`, `/usr/share/code` | `~/.config/Code/`, extensions in `~/.vscode/` |
| Ollama | `/usr/bin/ollama` | `~/.ollama/models/` (downloaded models — can be many GB) |

### Find where something actually ended up

```bash
which docker        # path to the binary, e.g. /usr/bin/docker
```

| Command | What it does |
|---|---|
| `which <cmd>` | Show the path of the binary that runs for `<cmd>`. |
| `command -v <cmd>` | Same idea; also resolves shell built-ins and aliases. |
| `type <cmd>` | Show whether it's a binary, alias, function, or built-in. |

---

> Quick way to explore any of these in the VM: `ls -lah /etc`, `ls /var/log`, or `cat /proc/cpuinfo`.
> See [Module 1: Basic Commands](commands/01-basic-commands.md) for `ls`, `cd`, and `less`.
