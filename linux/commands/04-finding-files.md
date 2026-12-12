# Module 4: Finding Files

Commands for locating files by name, content, or path.

> See the [table of contents](README.md) for the full command index.
> Pair these with the shell [wildcards](../wildcards.md) (`*`, `?`, `[ ]`, `{ }`) to match files by pattern.

---

## Lookup commands

### 1. `find`
Search a directory tree for files matching criteria (name, type, size, time). Slow but live and precise.
```bash
find /etc -name "*.conf"
```

| Option | What it does |
|---|---|
| `-name "<pat>"` | Match by name (quote wildcards so `find` expands them, not the shell). |
| `-iname` | Like `-name` but case-insensitive. |
| `-type f` / `-type d` | Match only files / only directories. |
| `-size +10M` | Match by size (here: larger than 10 MB). |
| `-mtime -1` | Modified in the last day. |
| `-delete` / `-exec <cmd> {} \;` | Delete matches, or run a command on each. |

```bash
find . -type f -name "*.log"        # all .log files under here
find /home -type d -name "backup"   # directories named "backup"
```

---

### 2. `locate`
Find files instantly by searching a prebuilt index (fast, but may be stale).
```bash
locate sshd_config
```

| Option | What it does |
|---|---|
| `-i` | Case-insensitive. |
| `-c` | Print only the count of matches. |
| `-n <N>` | Limit to the first `N` results. |

> The index is refreshed by `updatedb` (usually via a daily job). Run `sudo updatedb` to refresh it now. Not installed by default on every system (`apt install plocate`).

---

### 3. `which`
Show the full path of the executable that runs for a command (searches your `PATH`).
```bash
which docker
```

| Option | What it does |
|---|---|
| `-a` | Show **all** matches on `PATH`, not just the first. |

> See [Module 3: Directory Structure](../directory-structure.md#find-where-something-actually-ended-up) for `which` vs. `command -v` vs. `type`.

---

### 4. `grep`
Search *inside* files for lines matching text or a pattern (find by content, not name).
```bash
grep "error" syslog
```

| Option | What it does |
|---|---|
| `-r` | Recursive — search a whole directory tree. |
| `-i` | Case-insensitive. |
| `-n` | Show line numbers. |
| `-l` | List only the filenames that contain a match. |
| `-v` | Invert — show lines that *don't* match. |

```bash
grep -rin "timeout" /etc            # find "timeout" anywhere in /etc
grep -l "TODO" *.py                 # which .py files mention TODO
```

---

## Quick reference

| Task | Command |
|---|---|
| Find files by name (live) | `find . -name "*.txt"` |
| Find files by name (fast index) | `locate filename` |
| Find where a command lives | `which <cmd>` |
| Find files by their contents | `grep -r "text" .` |
| All `.jpg` and `.png` here | `ls *.{jpg,png}` |

---

> See [Module 1: Basic Commands](01-basic-commands.md) for `ls` and `less`, and [Module 3](03-manipulating-files.md) for acting on the files you find.
