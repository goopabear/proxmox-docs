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

---

## Identity and privileges

Who you are on the system decides what you're allowed to do. These commands answer "who am I?", "who else is here?", and "how do I act as someone else?".

### 18. `whoami`
Print the username you're currently acting as.
```bash
whoami
```

> Handy after a `sudo su` or when you've lost track of which account a shell is running as. For your *original* login name (ignoring any `su`), use `logname`.

---

### 19. `id`
Show your user ID (UID), primary group ID (GID), and **every** group you belong to. This is the fullest answer to "what am I?".
```bash
id
id marcus          # look up another user
```

| Option | What it does |
|---|---|
| `-u` | Print just the numeric UID. |
| `-un` | Print just the username (same as `whoami`). |
| `-g` | Print just the primary group's GID. |
| `-G` | Print the IDs of all groups you're in. |
| `-n` | Show names instead of numbers (pair with `-g`/`-G`). |

> Your group membership is what the **group** permission bits act on — see [File Permissions and Ownership](../files/permissions.md#the-three-classes-user-group-other). `id` is how you check which groups those are.

---

### 20. `groups`
List the group **names** you belong to — a shorter, friendlier version of `id -Gn`.
```bash
groups
groups marcus      # list another user's groups
```

> If you were just added to a group (e.g. `docker`), it won't show here until you log out and back in — group membership is read at login.

---

### 21. `who`
Show who is currently logged in: username, terminal, and login time.
```bash
who
```

| Option | What it does |
|---|---|
| `-a` | All details (boot time, run level, dead processes, etc.). |
| `-b` | Show the time of the last system boot. |
| `-H` | Print a header row above the columns. |

---

### 22. `w`
Like `who`, but also shows **what each user is doing** — their current process — plus system load and uptime at the top.
```bash
w
```

| Option | What it does |
|---|---|
| `-h` | Omit the header line. |
| `-s` | Short format (drop login time and CPU columns). |

> `who` answers "who's here?"; `w` answers "who's here and what are they running?".

---

### 23. `last`
Show a **history** of logins and logouts (reads `/var/log/wtmp`), most recent first.
```bash
last
last marcus        # only this user's sessions
last -n 10         # last 10 entries
```

| Option | What it does |
|---|---|
| `-n <num>` | Limit to the most recent `num` entries. |
| `-x` | Also show shutdowns and run-level changes. |
| `-F` | Show full login/logout dates and times. |

> `reboot` as a username (`last reboot`) lists every time the machine booted — useful for spotting an unexpected restart.

---

### 24. `sudo`
Run a **single** command as the superuser (root), or as another user with `-u`. You authenticate with *your own* password, and your access is governed by `/etc/sudoers`.
```bash
sudo apt update
sudo -u postgres psql        # run as the postgres user
```

| Option | What it does |
|---|---|
| `-i` | Start a fresh **login** shell as root (loads root's environment). |
| `-s` | Start a shell as root using your current environment. |
| `-u <user>` | Run as `<user>` instead of root. |
| `-l` | List what commands you're allowed to run via `sudo`. |
| `-k` | Forget the cached credentials (next `sudo` re-prompts). |

> `sudo` briefly caches your password (a few minutes) so back-to-back commands don't each re-prompt. Prefer `sudo <command>` over a permanent root shell — it keeps a log of what was run and limits the blast radius.

---

### 25. `su`
**Switch user** — start a new shell as another user (root by default). Unlike `sudo`, you enter the *target* user's password.
```bash
su - marcus        # switch to marcus with a full login shell
su -               # switch to root (note the dash)
```

| Option | What it does |
|---|---|
| `-` or `-l` | Make it a **login** shell: load the target user's environment and home dir. Almost always what you want. |
| `-c '<cmd>'` | Run a single command as that user, then return. |

> The leading `-` matters: `su -` gives you root's full environment (`PATH`, home, etc.), while a bare `su` keeps *your* environment, which often causes "command not found" surprises. On most modern systems the root account is locked, so `sudo -i` is the usual way in rather than `su -`.

---

### 26. `passwd`
Change a password. With no argument it changes **your own**; root (via `sudo`) can change anyone's.
```bash
passwd                     # change my own password
sudo passwd marcus         # change marcus's password
```

| Option | What it does |
|---|---|
| `-l` | Lock an account (disable its password). *(root only)* |
| `-u` | Unlock a locked account. *(root only)* |
| `-S` | Show an account's password status. *(root only)* |
| `-e` | Expire the password now, forcing a change at next login. *(root only)* |

> You'll be asked for the current password first (unless you're root changing someone else's).

---

> **Related, one line each:** `logname` (your original login name, ignoring `su`) · `users` (just the logged-in usernames, space-separated) · `tty` (which terminal device this shell is on) · `newgrp <group>` (switch your *active* group for new files without logging out) · `getent passwd <user>` / `getent group <group>` (look up accounts and groups, including network/LDAP ones that aren't in the local files).
