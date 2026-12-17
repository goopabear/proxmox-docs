# Linux Commands

A quick reference for the commands I use most when working in the VM, with their common options.

> See the [table of contents](../README.md) for the full command index.

---

## System information

### 1. `date`
Show the current date and time.
```bash
date
```

| Option | What it does |
|---|---|
| `-u` | Show time in UTC instead of local time. |
| `+'%Y-%m-%d'` | Custom format (here: `2026-12-09`). Useful in scripts and filenames. |

---

### 2. `uptime`
Show how long the system has been running, plus load averages.
```bash
uptime
```

| Option | What it does |
|---|---|
| `-p` | "Pretty" output, e.g. `up 3 hours, 5 minutes`. |
| `-s` | Show the date/time the system booted. |

---

### 3. `df`
Show disk space usage per filesystem.
```bash
df -h
```

| Option | What it does |
|---|---|
| `-h` | Human-readable sizes (K/M/G) instead of raw blocks. |
| `-T` | Also show each filesystem's type (ext4, xfs, etc.). |
| `-i` | Show inode usage instead of block usage. |

---

### 4. `free`
Show memory (RAM) usage.
```bash
free -h
```

| Option | What it does |
|---|---|
| `-h` | Human-readable sizes. |
| `-m` / `-g` | Force output in MB / GB. |
| `-s <n>` | Refresh every `n` seconds (e.g. `free -h -s 2`). |

---

## Navigating and inspecting files

### 5. `pwd`
Print the current directory ("where am I?").
```bash
pwd
```

---

### 6. `cd`
Change directory. `cd ..` goes up one level; `cd` alone goes home.
```bash
cd /var/log
```

| Shortcut | What it does |
|---|---|
| `cd ..` | Go up one level. |
| `cd ~` or `cd` | Go to your home directory. |
| `cd -` | Go back to the previous directory. |

---

### 7. `ls`
List files in the current directory. You can pass multiple paths to list them all at once.
```bash
ls
ls -la
ls ~ /usr
```

| Option | What it does |
|---|---|
| `-l` | Long format: permissions, owner, size, modified date. |
| `-a` | Show hidden files (those starting with `.`). |
| `-h` | Human-readable sizes (pair with `-l`). |
| `-t` | Sort by modification time, newest first. |
| `-R` | Recurse into subdirectories. |

> Most common in practice: `ls -lah` (detailed, hidden files, readable sizes).

---

### 8. `file`
Show what type a file is (text, binary, image, etc.).
```bash
file syslog
```

| Option | What it does |
|---|---|
| `-i` | Show the MIME type (e.g. `text/plain`). |
| `-b` | Brief output — just the type, no filename. |

---

### 9. `less`
View a file one screen at a time.
```bash
less syslog
```

| Key / Option | What it does |
|---|---|
| `q` | Quit. |
| `/text` | Search forward for `text` (`n` = next match). |
| `G` / `g` | Jump to the end / start of the file. |
| `-N` | Show line numbers. |
| `+F` | Follow the file as it grows (like `tail -f`). |

> See [File Navigation](../viewing/file-navigation.md) for the full list of in-viewer shortcuts, and the [Linux Directory Structure](../files/directory-structure.md) reference for files worth paging through (e.g. `less /var/log/syslog`).

---

## Getting help

### 10. `man`
Show the manual page for a command — the built-in docs for options and usage.
```bash
man ls
```

| Option / Key | What it does |
|---|---|
| `-k <word>` | Search all manual pages for `word` (e.g. `man -k copy`). |
| `<n> <cmd>` | Open a specific section, e.g. `man 5 passwd` for the file format. |
| `/text` | Search within the page (it opens in `less`, so the same keys apply). |
| `q` | Quit the manual viewer. |

> Pages are grouped into sections (1 = commands, 5 = file formats, 8 = admin commands). If a name exists in several, `man` shows section 1 unless you ask for another.

---

### 11. `help`
Show usage help for shell **built-in** commands — the ones `man` doesn't cover (`cd`, `alias`, `type`, etc.).
```bash
help cd
```

| Option | What it does |
|---|---|
| `-d` | Short one-line description only. |
| *(no args)* | List all available shell builtins. |

> `man` documents external programs; `help` documents Bash builtins. If `man cd` fails, try `help cd`.

---

### 12. `whatis`
Show the one-line description of a command (the summary line from its manual page).
```bash
whatis ls
```

| Option | What it does |
|---|---|
| `-w` | Match using wildcards, e.g. `whatis -w "cp*"`. |

> Reads a prebuilt index; if a new command isn't found, refresh it with `sudo mandb`.

---

### 13. `apropos`
Search the manual page **descriptions** by keyword — find a command when you only know what it should do. Same as `man -k`.
```bash
apropos "copy files"
```

| Option | What it does |
|---|---|
| `-e` | Exact keyword match only. |
| `-a` | Require **all** keywords to match (AND instead of OR). |

> The flip side of `whatis`: `whatis` takes a command name and returns its description; `apropos` takes a description and returns command names.

---

### 14. `info`
Read the GNU **Info** manual for a command — often longer and more tutorial-style than `man`.
```bash
info coreutils
```

| Key | What it does |
|---|---|
| `Space` / `Backspace` | Page down / up. |
| `n` / `p` | Jump to the next / previous node. |
| `q` | Quit. |

> Falls back to the man page when no Info manual exists for the command.

---

## Working with commands

### 15. `type`
Show how a name would be interpreted: a shell builtin, an alias, a function, or an executable on your `PATH`.
```bash
type ls
```

| Option | What it does |
|---|---|
| `-a` | Show **all** forms of the name (e.g. an alias *and* the file it shadows). |
| `-t` | Print just the kind: `alias`, `builtin`, `function`, or `file`. |

> Unlike [`which`](../files/finding-files.md#3-which) (which only finds files on `PATH`), `type` also recognises builtins, aliases, and functions — so it's the better "what actually runs?" check. See [Directory Structure](../files/directory-structure.md#find-where-something-actually-ended-up) for `which` vs. `command -v` vs. `type`.

---

### 16. `alias`
Create a shortcut for a longer command (applies to the current shell session).
```bash
alias ll='ls -lah'
```

| Usage | What it does |
|---|---|
| `alias` | List all currently defined aliases. |
| `alias name='cmd'` | Define (or redefine) an alias. |
| `unalias name` | Remove an alias. |

> Aliases set at the prompt vanish when the shell closes — add them to `~/.bashrc` to make them permanent. Use `type <name>` to check what a name currently points to.

---

## Permissions

### 17. `chmod`
Change a file's permission bits — who may read, write, or run it. Takes either octal (`755`) or symbolic (`u+x`) notation.
```bash
chmod +x script.sh       # make it executable
chmod 644 notes.txt      # rw-r--r--
```

| Option | What it does |
|---|---|
| `-R` | Recursive — apply to a directory and everything in it. |
| `-v` | Verbose — report each file changed. |

> This is just the summary. See the [File Permissions and Ownership](../files/permissions.md#changing-permissions--chmod) reference for the full `rwx` / octal breakdown and the related `chown`, `chgrp`, and `umask` commands.
