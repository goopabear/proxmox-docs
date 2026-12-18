# Linux Notes — Table of Contents

Reference notes for the Linux commands and shell behaviour I use when working in the VM, grouped by topic.

| Folder | What's in it |
|---|---|
| [`commands/`](#commands) | Everyday commands and their common options. |
| [`files/`](#files) | The filesystem layout, how to create, move, delete, and find files, and who's allowed to. |
| [`shell/`](#shell) | How the shell expands what you type: variables, quoting, and wildcards. |
| [`processes/`](#processes) | Seeing what's running, job control, priority, and powering down. |
| [`viewing/`](#viewing) | Moving around inside files with the `less` pager. |

---

## commands

### [Linux Commands](commands/commands.md)

| #                                   | Command                                   | Description                                |
|-------------------------------------|-------------------------------------------|--------------------------------------------|
| **Getting help**                    |                                           |                                            |
| 1                                   | [`man`](commands/commands.md#1-man)       | Show the manual page for a command.    |
| 2                                   | [`help`](commands/commands.md#2-help)     | Show help for shell built-in commands. |
| 3                                   | [`whatis`](commands/commands.md#3-whatis) | One-line description of a command.     |
| 4                                   | [`apropos`](commands/commands.md#4-apropos)| Search man descriptions by keyword.   |
| 5                                   | [`info`](commands/commands.md#5-info)     | Read the GNU Info manual.              |
| **System information**              |                                           |                                            |
| 6                                   | [`date`](commands/commands.md#6-date)     | Show the current date and time.        |
| 7                                   | [`uptime`](commands/commands.md#7-uptime) | Show how long the system has been running. |
| 8                                   | [`df`](commands/commands.md#8-df)         | Show disk space usage per filesystem.  |
| 9                                   | [`free`](commands/commands.md#9-free)     | Show memory (RAM) usage.               |
| **Navigating and inspecting files** |                                           |                                            |
| 10                                  | [`pwd`](commands/commands.md#10-pwd)      | Print the current directory.           |
| 11                                  | [`cd`](commands/commands.md#11-cd)        | Change directory.                      |
| 12                                  | [`ls`](commands/commands.md#12-ls)        | List files.                            |
| 13                                  | [`file`](commands/commands.md#13-file)    | Show what type a file is.              |
| 14                                  | [`less`](commands/commands.md#14-less)    | View a file one screen at a time.      |
| **Working with commands**           |                                           |                                            |
| 15                                  | [`type`](commands/commands.md#15-type)    | Show how a command name is interpreted.|
| 16                                  | [`alias`](commands/commands.md#16-alias)  | Create a shortcut for a longer command.|
| **Permissions**                     |                                           |                                            |
| 17                                  | [`chmod`](commands/commands.md#17-chmod)  | Change a file's permission bits. → [full reference](files/permissions.md) |
| **Identity and privileges**         |                                           |                                            |
| 18                                  | [`whoami`](commands/commands.md#18-whoami)| Print the user I'm acting as.          |
| 19                                  | [`id`](commands/commands.md#19-id)        | Show my UID, GID, and all my groups.   |
| 20                                  | [`groups`](commands/commands.md#20-groups)| List the groups I belong to.           |
| 21                                  | [`who`](commands/commands.md#21-who)      | Who is currently logged in.            |
| 22                                  | [`w`](commands/commands.md#22-w)          | Who's logged in and what they're doing.|
| 23                                  | [`last`](commands/commands.md#23-last)    | Login/logout history.                  |
| 24                                  | [`sudo`](commands/commands.md#24-sudo)    | Run one command as root (or another user). |
| 25                                  | [`su`](commands/commands.md#25-su)        | Switch to another user's shell.        |
| 26                                  | [`passwd`](commands/commands.md#26-passwd)| Change a password.                     |

---

## files

### [Linux Directory Structure](files/directory-structure.md)

The filesystem layout (FHS), the role of each top-level directory, and where installed software and per-user settings end up.

### [Manipulating Files and Directories](files/manipulating-files.md)

| #                 | Command                                     | Description                         |
|-------------------|---------------------------------------------|-------------------------------------|
| **Create**        |                                             |                                     |
| 1                 | [`mkdir`](files/manipulating-files.md#1-mkdir) | Make a new directory.            |
| 2                 | [`cp`](files/manipulating-files.md#2-cp)       | Copy a file or directory.        |
| **Move / rename** |                                             |                                     |
| 3                 | [`mv`](files/manipulating-files.md#3-mv)       | Move or rename a file or directory. |
| **Delete**        |                                             |                                     |
| 4                 | [`rm`](files/manipulating-files.md#4-rm)       | Remove (delete) files.           |
| 5                 | [`rmdir`](files/manipulating-files.md#5-rmdir) | Remove an empty directory.       |
| **Link**          |                                             |                                     |
| 6                 | [`ln`](files/manipulating-files.md#6-ln)       | Create a hard or symbolic link.  |

### [Finding Files](files/finding-files.md)

The lookup commands (combine them with the shell [wildcards](shell/wildcards.md)):

| #   | Command                                  | Description                                           |
|-----|------------------------------------------|-------------------------------------------------------|
| 1   | [`find`](files/finding-files.md#1-find)     | Search a directory tree by name, type, size, or time. |
| 2   | [`locate`](files/finding-files.md#2-locate) | Find files fast using a prebuilt index.            |
| 3   | [`which`](files/finding-files.md#3-which)   | Show the path of the executable for a command.     |
| 4   | [`grep`](files/finding-files.md#4-grep)     | Search inside files by content.                    |

### [File Permissions and Ownership](files/permissions.md)

Who can read, write, and run a file — the `rwx` string, octal notation, and the commands that change them:

| #   | Command                                      | Description                                        |
|-----|----------------------------------------------|----------------------------------------------------|
| 1   | [`chmod`](files/permissions.md#changing-permissions--chmod)   | Change permission bits (octal or symbolic). |
| 2   | [`chown`](files/permissions.md#changing-ownership--chown-and-chgrp) | Change a file's owner (and group).    |
| 3   | [`chgrp`](files/permissions.md#chgrp--change-group-only)      | Change a file's group.                     |
| 4   | [`umask`](files/permissions.md#the-default-umask)             | Show or set the default permissions for new files. |

---

## shell

How the shell expands what you type *before* a command runs. These three topics cross-reference each other.

| Module | What it covers |
|---|---|
| [Setting Variables](shell/variables.md) | Shell and environment variables, `export`, command substitution, defaults, making them permanent. |
| [Quoting & Escaping](shell/quoting.md) | `"..."` vs `'...'` vs `\`, word splitting, and the variable-expansion quirks. |
| [Wildcards (Globbing)](shell/wildcards.md) | Filename patterns: `*`, `?`, `[ ]`, `{ }`. |

---

## processes

### [Processes and Jobs](processes/processes.md)

| #                          | Command                                        | Description                                 |
|----------------------------|------------------------------------------------|---------------------------------------------|
| **Viewing processes**      |                                                |                                             |
| 1                          | [`ps`](processes/processes.md#1-ps)            | Snapshot of current processes.              |
| 2                          | [`top`](processes/processes.md#2-top)          | Live, refreshing view of running tasks.     |
| **Job control**            |                                                |                                             |
| 3                          | [`jobs`](processes/processes.md#3-jobs)        | List active jobs in this shell.             |
| 4                          | [`bg`](processes/processes.md#4-bg)            | Resume a job in the background.             |
| 5                          | [`fg`](processes/processes.md#5-fg)            | Bring a job to the foreground.             |
| **Signalling / stopping**  |                                                |                                             |
| 6                          | [`kill`](processes/processes.md#6-kill)        | Send a signal to a process by PID.          |
| 7                          | [`killall`](processes/processes.md#7-killall)  | Kill processes by name.                     |
| 8                          | [`pgrep`](processes/processes.md#8-pgrep)      | Find process IDs by name or pattern.        |
| 9                          | [`pkill`](processes/processes.md#9-pkill)      | Signal processes by name or pattern.        |
| **Scheduling priority**    |                                                |                                             |
| 10                         | [`nice`](processes/processes.md#10-nice)       | Start a program with modified priority.     |
| 11                         | [`renice`](processes/processes.md#11-renice)   | Change a running process's priority.        |
| **Persistence / power**    |                                                |                                             |
| 12                         | [`nohup`](processes/processes.md#12-nohup)     | Run a command immune to hangups.            |
| 13                         | [`halt`/`poweroff`/`reboot`](processes/processes.md#13-halt--poweroff--reboot) | Halt, power off, or restart. |
| 14                         | [`shutdown`](processes/processes.md#14-shutdown) | Shut down or reboot, optionally delayed.  |

---

## viewing

### [File Navigation](viewing/file-navigation.md)

Keyboard shortcuts for moving around inside the `less` pager (scrolling, searching, jumping). Pairs with the [`less` command](commands/commands.md#14-less).
