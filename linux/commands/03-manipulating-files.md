# Module 3: Manipulating Files and Directories

Commands for creating, copying, moving, deleting, and linking files and directories.

> See the [table of contents](README.md) for the full command index.

> ⚠️ Unlike a desktop, the command line has **no recycle bin**. `rm` deletes immediately and permanently — there's no "undo." Double-check paths before you run it.

---

## Creating directories

### 1. `mkdir`
Make a new (empty) directory.
```bash
mkdir projects
```

| Option | What it does |
|---|---|
| `-p` | Create parent directories as needed (e.g. `mkdir -p a/b/c` makes all three). No error if they already exist. |
| `-v` | Verbose — print a line for each directory created. |
| `-m <mode>` | Set permissions at creation time (e.g. `mkdir -m 700 secret`). |

> `-p` is the one you'll reach for most: it builds a whole path in one go and won't complain if part of it exists.

---

## Copying

### 2. `cp`
Copy a file or directory. The **last** argument is the destination.
```bash
cp notes.txt backup.txt
cp notes.txt ~/Documents/
```

| Option | What it does |
|---|---|
| `-r` | Recursive — required to copy a **directory** and its contents. |
| `-i` | Interactive — prompt before overwriting an existing file. |
| `-v` | Verbose — show each file as it's copied. |
| `-p` | Preserve permissions, ownership, and timestamps. |
| `-a` | Archive — copy recursively and preserve everything (`-rp` and more). Good for backups. |
| `-u` | Update — only copy when the source is newer than the destination. |

```bash
cp -r projects/ projects-backup/     # copy a whole directory
cp -av site/ /var/www/               # mirror a tree, preserving metadata
```

> Copying a directory **without** `-r` fails with "omitting directory".

---

## Moving and renaming

### 3. `mv`
Move a file or directory — or **rename** it. (There is no separate `rename` step: moving to a new name in the same directory *is* renaming.)
```bash
mv oldname.txt newname.txt           # rename
mv report.txt ~/Documents/           # move into a directory
mv file1 file2 file3 ~/archive/      # move several at once
```

| Option | What it does |
|---|---|
| `-i` | Interactive — prompt before overwriting. |
| `-n` | No-clobber — never overwrite an existing file. |
| `-v` | Verbose — show what was moved. |
| `-u` | Update — only move when the source is newer. |

> `mv` does **not** need `-r` for directories — it moves the whole thing regardless. Unlike `cp`, no copy is made; the entry just points to a new location.

---

## Deleting

### 4. `rm`
Remove (delete) files. **Permanent — there is no trash.**
```bash
rm file.txt
rm file1 file2 file3
```

| Option | What it does |
|---|---|
| `-r` | Recursive — required to delete a **directory** and its contents. |
| `-i` | Interactive — prompt before each deletion. |
| `-f` | Force — ignore missing files and never prompt. |
| `-v` | Verbose — show each file as it's removed. |

```bash
rm -r old-project/        # delete a directory and everything in it
rm -i *.log               # prompt before deleting each .log file
```

> ⚠️ **Never run `rm -rf /` or `rm -rf /*`.** The `-rf` combo deletes recursively with no prompts; pointed at `/` it wipes the system. Always read an `rm -rf` line fully before pressing Enter, and prefer `-i` when unsure.

### 5. `rmdir`
Remove an **empty** directory. Safer than `rm -r` because it refuses if anything is inside.
```bash
rmdir emptydir
```

| Option | What it does |
|---|---|
| `-p` | Remove a directory and its now-empty parents (e.g. `rmdir -p a/b/c`). |

> Use `rmdir` when you *expect* a directory to be empty — it'll stop you if it isn't, which `rm -r` won't.

---

## Linking

A link is a second name that points to a file. Two kinds:

- **Hard link** — another name for the *same data* on disk. Both names are equal; the data survives until all names are deleted. Can't cross filesystems or link directories.
- **Symbolic (soft) link** — a small pointer *to a path*. Like a shortcut. Can cross filesystems and point to directories, but breaks if the target is moved or deleted.

### 6. `ln`
Create a link. Default is a hard link; add `-s` for a symbolic link.
```bash
ln -s /usr/local/bin/tool ~/tool     # symlink (the common case)
ln original.txt hardlink.txt         # hard link
```

| Option | What it does |
|---|---|
| `-s` | Make a **symbolic** link instead of a hard link. This is what you want most of the time. |
| `-f` | Force — remove an existing destination first. |
| `-n` | Treat an existing symlink to a directory as a normal file (don't follow it) — useful with `-f` when repointing a link. |
| `-v` | Verbose — print the name of each linked file. |

```bash
ln -sfn /opt/app/v2 /opt/app/current   # repoint "current" to a new version
```

> Check where a symlink points with `ls -l` — it shows `linkname -> target`.
> Symlinks are everywhere on Linux: recall from the [Linux Directory Structure](../directory-structure.md) reference that `/bin` is often just a symlink to `/usr/bin`.

---

## Quick reference

| Task | Command |
|---|---|
| Make a directory (with parents) | `mkdir -p path/to/dir` |
| Copy a file | `cp src dst` |
| Copy a directory | `cp -r src/ dst/` |
| Rename a file | `mv oldname newname` |
| Move into a directory | `mv file dir/` |
| Delete a file | `rm file` |
| Delete a directory | `rm -r dir/` |
| Delete an empty directory | `rmdir dir` |
| Make a symlink | `ln -s target linkname` |

---

> See [Module 1: Basic Commands](01-basic-commands.md) for `ls`, `cd`, and `pwd`, and the [Linux Directory Structure](../directory-structure.md) reference for where these files live.
