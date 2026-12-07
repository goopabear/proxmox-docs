# SSH into the Linux VM

## 1. Find the VM's IP address

First, access the Linux VM terminal inside Proxmox and run:

```bash
ip a
```

> Find the IP address under `ens18` that ends with `/24`.

---

## 2. SSH into the VM

Next, SSH using the following line (without the `/24`):

```bash
ssh yourusername@192.168.1.73
```

---

## If it doesn't connect

| Error | What it means |
|---|---|
| **"Connection refused"** | The SSH server isn't installed. Inside the VM, run `sudo apt install -y openssh-server`. |
| **"Timed out"** | The IP is wrong or there's a network issue. Check `ip a` again and try ping from Windows. |
| **"Permission denied"** | Wrong username or password. These are your Ubuntu login, not root. |
