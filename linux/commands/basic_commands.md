# Basic Linux Commands

A quick reference for the commands I use most when working in the VM.

## System information

| Command | What it does |
|---|---|
| `date` | Show the current date and time. |
| `uptime` | Show how long the system has been running, plus load averages. |
| `df -h` | Show disk space usage per filesystem (`-h` = human-readable sizes). |
| `free -h` | Show memory (RAM) usage (`-h` = human-readable sizes). |

```bash
date
uptime
df -h
free -h
```

---

## Navigating and inspecting files

| Command | What it does |
|---|---|
| `pwd` | Print the current directory ("where am I?"). |
| `cd <dir>` | Change directory. `cd ..` goes up one level; `cd` alone goes home. |
| `ls` | List files in the current directory. `ls -la` shows hidden files and details. |
| `file <name>` | Show what type a file is (text, binary, image, etc.). |
| `less <name>` | View a file one screen at a time. Press `q` to quit, `/` to search. |

```bash
pwd
cd /var/log
ls -la
file syslog
less syslog
```
