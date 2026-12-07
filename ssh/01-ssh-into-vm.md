# =======================================================================================================

## First, access the Linux VM terminal inside Proxmox and run: ‘`ip a`’

> Find the IP address under ‘`ens18`’ that ends with `/24`


# =======================================================================================================

## Next, SSH by using the following line (without the /24):

```bash
‘ssh yourusername@192.168.1.73’
```

### If it doesn't connect:

| | |
|---|---|
| **"Connection refused"** | means the SSH server isn't installed. Inside the VM, run `sudo apt install -y openssh-server`. |
| **"Timed out"** | means the IP is wrong or there's a network issue. Check `ip a` again and try ping from Windows. |
| **"Permission denied"** | means the wrong username or password. These are your Ubuntu login, not root. |
