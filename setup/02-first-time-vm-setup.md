## Once SSH’ed into a new VM, run this first-time setup before anything else:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent
```

# =======================================================================================================

### What each line does and why it matters:

| | |
|---|---|
| `sudo apt update && sudo apt upgrade -y` | **Refreshes the package list, then upgrades everything installed.** `update` downloads the latest catalog of available package versions; `upgrade -y` then installs those updates without asking for confirmation. A brand-new VM usually ships with packages that are weeks or months out of date, so this pulls in security patches and bug fixes before you build anything on top of it. The `&&` means the upgrade only runs if the update succeeded. |
| `sudo apt install -y qemu-guest-agent` | **Installs the QEMU Guest Agent.** This is a small helper that lets Proxmox (the host) talk to the running VM. Without it, Proxmox can't see the VM's real IP address in the web UI, and operations like shutdown or backup are "blind." |
| `sudo systemctl enable --now qemu-guest-agent` | **Starts the agent now and on every boot.** `--now` starts it immediately so you don't have to reboot; `enable` registers it to launch automatically at startup so it survives restarts. |

# =======================================================================================================

### Why the guest agent is significant in Proxmox:

Once it's running, enable **"QEMU Guest Agent"** in the VM's *Options* tab in the Proxmox web UI. This gives you:

- **The VM's IP address shown directly in the Proxmox summary** — no more hunting with `ip a`.
- **Clean, graceful shutdowns/reboots** from the Proxmox UI instead of a forced power-off that can corrupt data.
- **Filesystem-consistent backups and snapshots** — the agent briefly "freezes" the filesystem so backups are taken in a safe, consistent state.

> ✅ Once this is done, your VM is patched and fully integrated with Proxmox. You're ready to install Docker.
