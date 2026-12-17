# File Permissions and Ownership

Every file and directory has an **owner**, a **group**, and a set of permissions that decide who can read, write, or run it. This is how Linux keeps one user's files separate from another's.

> See the [table of contents](../README.md) for the full command index.

---

## Reading the permission string

Run `ls -l` and each line begins with a 10-character string:

```
-rwxr-xr--  1  marcus  staff  4096  Dec 16 10:30  script.sh
```

Break that first field apart:

```
 -    rwx      r-x      r--
 │     │        │        │
type  user    group    other
```

| Part | Meaning |
|---|---|
| **1st char** | File **type**: `-` regular file, `d` directory, `l` symbolic link. |
| **chars 2–4** | What the **user** (owner) may do. |
| **chars 5–7** | What the **group** may do. |
| **chars 8–10** | What **everyone else** ("other") may do. |

Each group of three is always in the order **r w x**:

| Symbol | On a file | On a directory |
|---|---|---|
| `r` read | Read the contents. | List the names inside (`ls`). |
| `w` write | Change the contents. | Create, rename, or delete entries inside. |
| `x` execute | Run it as a program. | Enter it / pass through it (`cd`). |

> A dash (`-`) in any slot means that permission is **not** granted. So `rwxr-xr--` = owner can read/write/execute, group can read/execute, others can only read.

> ⚠️ On a directory, `x` matters more than it looks: without it you can't `cd` in or reach anything inside, even if you have `r`. Directories almost always need `r` and `x` together.

---

## The three classes: user, group, other

| Class | Who it is |
|---|---|
| **user** (`u`) | The single owner of the file — usually whoever created it. |
| **group** (`g`) | Members of the file's assigned group. Lets a set of people share access. |
| **other** (`o`) | Everybody else on the system. |

There's also `a` (**all**) meaning all three at once. The owner and group are shown by `ls -l` (the `marcus  staff` columns above).

> Which class applies to *you* depends on who you are: run [`whoami`](../commands/commands.md#18-whoami) and [`id`](../commands/commands.md#19-id) to see your user and groups. You get the **user** bits if you own the file, the **group** bits if you're in its group, and the **other** bits otherwise.

---

## Octal (numeric) notation

Each `rwx` triad is really three bits, so a triad is a number from 0–7. This is the compact form you pass to `chmod`.

| Octal | Binary | File Mode |
|---|---|---|
| 0 | 000 | `---` |
| 1 | 001 | `--x` |
| 2 | 010 | `-w-` |
| 3 | 011 | `-wx` |
| 4 | 100 | `r--` |
| 5 | 101 | `r-x` |
| 6 | 110 | `rw-` |
| 7 | 111 | `rwx` |

The trick: **r = 4, w = 2, x = 1.** Add them up for each class.

- `rwx` = 4 + 2 + 1 = **7**
- `rw-` = 4 + 2 + 0 = **6**
- `r-x` = 4 + 0 + 1 = **5**
- `r--` = 4 + 0 + 0 = **4**

A full mode is three octal digits — one each for user, group, other:

| Mode | String | Common use |
|---|---|---|
| `644` | `rw-r--r--` | A normal file: owner edits, everyone else reads. |
| `755` | `rwxr-xr-x` | A script or program, or a directory everyone can enter. |
| `700` | `rwx------` | Private — only the owner has any access. |
| `600` | `rw-------` | A private file (e.g. an SSH key). |
| `777` | `rwxrwxrwx` | Everyone can do everything — avoid; almost always too open. |

---

## Changing permissions — `chmod`

`chmod` ("change mode") sets permissions. It takes either octal or symbolic notation.

### Octal form

```bash
chmod 755 script.sh      # rwxr-xr-x
chmod 644 notes.txt      # rw-r--r--
chmod 600 ~/.ssh/id_ed25519
```

### Symbolic form

Build it from **class** (`u`/`g`/`o`/`a`), an **operator** (`+` add, `-` remove, `=` set exactly), and the **permissions** (`r`/`w`/`x`).

```bash
chmod +x script.sh       # make executable for everyone
chmod u+x script.sh      # executable for the owner only
chmod g-w file.txt       # take write away from the group
chmod o= file.txt        # remove all "other" access
chmod u=rw,go=r file.txt # set owner rw, group+other read (= 644)
```

| Option | What it does |
|---|---|
| `-R` | Recursive — apply to a directory and everything in it. |
| `-v` | Verbose — report each file changed. |

> Symbolic form is handy for a quick tweak (`chmod +x`); octal is clearest when setting the whole mode at once.

> ⚠️ `chmod -R 777` on a directory is a common mistake — it makes every file world-writable, including ones that shouldn't be. Reach for `755`/`644` instead.

---

## Changing ownership — `chown` and `chgrp`

Who a file belongs to is separate from its permission bits. These usually need `sudo`.

### `chown` — change owner (and group)

```bash
sudo chown marcus file.txt          # change owner
sudo chown marcus:staff file.txt    # change owner AND group
sudo chown :staff file.txt          # change group only
sudo chown -R marcus:marcus /srv/app
```

### `chgrp` — change group only

```bash
sudo chgrp developers file.txt
```

| Option | What it does |
|---|---|
| `-R` | Recursive — apply through a whole directory tree. |
| `-v` | Verbose — report each change. |

---

## The default: `umask`

New files don't start at `777`/`666` — the **umask** subtracts permissions from the default. A typical `umask` of `022` means new files become `644` and new directories `755` (the write bit for group/other is masked off).

```bash
umask        # show the current mask (e.g. 0022)
umask 077    # new files private to you (600 / 700)
```

> Files never get the execute bit by default even with a `000` umask — `x` has to be set deliberately, which is why you `chmod +x` a fresh script.

---

## Quick reference

| Task | Command |
|---|---|
| See permissions | `ls -l` |
| Make a script executable | `chmod +x script.sh` |
| Normal file (owner edits, others read) | `chmod 644 file` |
| Executable / enterable directory | `chmod 755 path` |
| Lock a file to the owner | `chmod 600 file` |
| Apply through a whole tree | `chmod -R 755 dir/` |
| Change owner and group | `sudo chown user:group file` |
| Change group only | `sudo chgrp group file` |
| Show the default mask | `umask` |

---

> See [Manipulating Files and Directories](manipulating-files.md) for `mkdir -m` (set a mode at creation) and the [Linux Directory Structure](directory-structure.md) reference for why system directories are owned by `root`.
