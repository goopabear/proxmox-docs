# Processes and Jobs

Commands for seeing what's running, controlling jobs, adjusting priority, and powering the system down.

> See the [table of contents](../README.md) for the full command index.

---

## Viewing processes

### 1. `ps`
Report a snapshot of current processes (a one-off list, not a live view).
```bash
ps aux
```

| Option | What it does |
|---|---|
| `aux` | BSD style: **a**ll users' processes, with **u**ser and **x** (no controlling terminal too). |
| `-ef` | Standard style: **e**very process in **f**ull format (`ps -ef`). |
| `-u <user>` | Only processes owned by `<user>`. |
| `--sort=-%cpu` / `--sort=-%mem` | Sort by CPU or memory, highest first. |

```bash
ps aux | grep docker        # find a process by name
ps -ef --sort=-%mem | head  # top memory users
```

> `ps aux` and `ps -ef` show much the same thing in two historical syntaxes — pick whichever columns you prefer. The output is a **snapshot**; for a live view use `top`.

---

### 2. `top`
Display running tasks live, refreshing every few seconds, sorted by CPU use.
```bash
top
```

| Key / Option | What it does |
|---|---|
| `q` | Quit. |
| `P` / `M` | Sort by CPU (`P`) or memory (`M`). |
| `k` | Prompt for a PID to kill. |
| `-u <user>` | Show only one user's processes. |
| `-d <secs>` | Set the refresh interval. |

> `htop` is a friendlier, colourised alternative (scrolling, mouse, tree view) if installed: `apt install htop`.

---

## Job control

A **job** is a command started from your current shell. Jobs can run in the foreground (holding the terminal) or the background (freeing it). This is per-shell, unlike process IDs which are system-wide.

### 3. `jobs`
List the active jobs started from this shell.
```bash
jobs
```

| Option | What it does |
|---|---|
| `-l` | Also show each job's process ID (PID). |
| `-r` / `-s` | List only running / only stopped jobs. |

> Each job has a number used with a `%` prefix: `%1`, `%2`, … Suspend the foreground job with **Ctrl+Z**; start a command in the background by ending it with `&`.

---

### 4. `bg`
Resume a stopped job in the **background** (it keeps running, terminal stays free).
```bash
bg %1
```

> Typical flow: run a long command, press **Ctrl+Z** to stop it, then `bg` to let it continue in the background.

---

### 5. `fg`
Bring a background or stopped job to the **foreground** (it takes over the terminal again).
```bash
fg %1
```

> With no argument, `bg` and `fg` act on the most recent job. `fg %2` picks job number 2.

---

## Signalling and stopping processes

### 6. `kill`
Send a signal to a process by its PID. Despite the name, `kill` sends *any* signal — "kill" is just the common one.
```bash
kill 1234
```

| Signal | What it does |
|---|---|
| `-15` / `-TERM` | **Default.** Polite "terminate" — lets the process clean up. |
| `-9` / `-KILL` | Forceful — the kernel kills it immediately (no cleanup; last resort). |
| `-1` / `-HUP` | Hang up — many daemons reload their config on this. |
| `-l` | List all available signal names. |

```bash
kill -15 1234       # ask nicely first
kill -9 1234        # only if it won't go
kill %1             # kill by job number instead of PID
```

> Try `-15` (TERM) before `-9` (KILL). `-9` can't be caught, so the process has no chance to flush files or release resources.

---

### 7. `killall`
Kill processes by **name** rather than PID — handy when there are several.
```bash
killall firefox
```

| Option | What it does |
|---|---|
| `-9` | Send KILL instead of the default TERM. |
| `-i` | Interactive — ask before killing each match. |
| `-u <user>` | Only kill processes owned by `<user>`. |

> `killall` matches the exact process name. `pkill` (below) is similar but matches patterns. Be careful: a typo can take down more than you meant.

---

### 8. `pgrep`
Look up process IDs by **name or pattern** — like running `ps | grep`, but without matching the `grep` itself.
```bash
pgrep sshd
```

| Option | What it does |
|---|---|
| `-l` | Also print each process's name, not just the PID. |
| `-a` | Print the full command line for each match. |
| `-f` | Match against the whole command line, not just the process name. |
| `-u <user>` | Only processes owned by `<user>`. |
| `-n` / `-o` | Only the newest (`-n`) or oldest (`-o`) matching process. |

```bash
pgrep -a nginx                 # PIDs + full command lines
pgrep -f "python app.py"       # match the full command line
```

> `pgrep` only *finds* PIDs — it doesn't touch the processes. Feed its output to another command, e.g. `kill $(pgrep -f app.py)`, or use `pkill` to find and signal in one step.

---

### 9. `pkill`
Signal processes by **name or pattern** — `pgrep` plus a signal, so it finds *and* kills in one step.
```bash
pkill firefox
```

| Option | What it does |
|---|---|
| `-9` / `-TERM` | Which signal to send (default is TERM, like `kill`). |
| `-f` | Match the whole command line (needed for things like `python app.py`). |
| `-u <user>` | Only kill processes owned by `<user>`. |
| `-i` | Match the name case-insensitively. |

```bash
pkill -9 -f "python app.py"    # force-kill by full command line
pkill -u bob                   # kill all of bob's processes
```

> `pkill` and `pgrep` share the same matching options, so test a pattern with `pgrep` first to see what it would hit before `pkill` acts on it. Unlike `killall`, `pkill` matches *substrings* by default, so `pkill ssh` also catches `sshd` — be specific.

---

## Scheduling priority

Every process has a **niceness** from `-20` (highest priority, greedy) to `19` (lowest, most "nice" to others). Only root can set a *negative* niceness.

### 10. `nice`
Start a program with a modified scheduling priority.
```bash
nice -n 10 ./long-task.sh
```

| Option | What it does |
|---|---|
| `-n <N>` | Run with niceness `N` (default adjustment is `10`). |

> Higher niceness = lower priority. Use it for background work (backups, compiles) so it yields CPU to interactive tasks.

---

### 11. `renice`
Change the priority of a process that's **already running**.
```bash
renice -n 5 -p 1234
```

| Option | What it does |
|---|---|
| `-n <N>` | The new niceness value. |
| `-p <PID>` | Target a process by PID. |
| `-u <user>` | Target all of a user's processes. |

> A regular user can only *lower* a process's priority (raise the number), and only for their own processes.

---

## Keeping a command alive

### 12. `nohup`
Run a command immune to hangups, so it keeps running after you log out or the terminal closes.
```bash
nohup ./server.sh &
```

> `nohup` ignores the HUP signal that's sent when your session ends. Output goes to `nohup.out` unless you redirect it. Pair it with `&` to background the command: `nohup long-task &`. For anything long-lived, a terminal multiplexer (`tmux`, `screen`) or a systemd service is usually better.

---

## Powering the system down

> These need root — prefix with `sudo`. They affect the **whole machine**, so double-check which host you're on first.

### 13. `halt` / `poweroff` / `reboot`
Stop, power off, or restart the system immediately.
```bash
sudo poweroff
sudo reboot
```

| Command | What it does |
|---|---|
| `halt` | Stop all CPU activity (may leave the machine powered on). |
| `poweroff` | Shut down and cut power. |
| `reboot` | Restart the machine. |

---

### 14. `shutdown`
Shut down or reboot in a controlled way, optionally after a delay and with a warning to logged-in users.
```bash
sudo shutdown -h now        # halt immediately
```

| Option | What it does |
|---|---|
| `-h <time>` | Halt/power off at `<time>`. |
| `-r <time>` | Reboot at `<time>`. |
| `now` / `+10` / `20:00` | When: now, in 10 minutes, or at 20:00. |
| `-c` | Cancel a pending scheduled shutdown. |

```bash
sudo shutdown -r +5 "Rebooting for updates"   # reboot in 5 min, warn users
sudo shutdown -c                               # changed my mind
```

> Prefer `shutdown` over `halt`/`poweroff` on multi-user systems: it warns active sessions and lets services stop cleanly. On a Proxmox host, shutting down the node also stops every VM and container on it.

---

## Quick reference

| Task | Command |
|---|---|
| Snapshot of all processes | `ps aux` |
| Live process view | `top` |
| List this shell's jobs | `jobs -l` |
| Background / foreground a job | `bg %1` / `fg %1` |
| Terminate a process (politely) | `kill 1234` |
| Force-kill a stuck process | `kill -9 1234` |
| Kill every process by name | `killall <name>` |
| Find PIDs by name/pattern | `pgrep -a <name>` |
| Signal by name/pattern | `pkill -f <pattern>` |
| Start a low-priority task | `nice -n 10 <cmd>` |
| Reprioritise a running process | `renice -n 5 -p 1234` |
| Survive logout | `nohup <cmd> &` |
| Reboot in 5 minutes | `sudo shutdown -r +5` |

---

> See [Linux Commands](../commands/commands.md) for `free` and `uptime` (system load), and [Finding Files](../files/finding-files.md) for `grep`, handy for filtering `ps` output.
