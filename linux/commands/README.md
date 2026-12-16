# Linux Commands — Table of Contents

Reference notes for the Linux commands I use when working in the VM.

## Module 1: [Basic Linux Commands](01-basic-commands.md)

| #                                   | Command                                   | Description                                |
|-------------------------------------|-------------------------------------------|--------------------------------------------|
| **System information**              |                                           |                                            |
| 1                                   | [`date`](01-basic-commands.md#1-date)     | Show the current date and time.            |
| 2                                   | [`uptime`](01-basic-commands.md#2-uptime) | Show how long the system has been running. |
| 3                                   | [`df`](01-basic-commands.md#3-df)         | Show disk space usage per filesystem.      |
| 4                                   | [`free`](01-basic-commands.md#4-free)     | Show memory (RAM) usage.                   |
| **Navigating and inspecting files** |                                           |                                            |
| 5                                   | [`pwd`](01-basic-commands.md#5-pwd)       | Print the current directory.               |
| 6                                   | [`cd`](01-basic-commands.md#6-cd)         | Change directory.                          |
| 7                                   | [`ls`](01-basic-commands.md#7-ls)         | List files.                                |
| 8                                   | [`file`](01-basic-commands.md#8-file)     | Show what type a file is.                  |
| 9                                   | [`less`](01-basic-commands.md#9-less)     | View a file one screen at a time.          |
| **Getting help**                    |                                           |                                            |
| 10                                  | [`man`](01-basic-commands.md#10-man)      | Show the manual page for a command.        |
| 11                                  | [`help`](01-basic-commands.md#11-help)    | Show help for shell built-in commands.     |
| 12                                  | [`whatis`](01-basic-commands.md#12-whatis)| One-line description of a command.         |
| 13                                  | [`apropos`](01-basic-commands.md#13-apropos)| Search man descriptions by keyword.      |
| 14                                  | [`info`](01-basic-commands.md#14-info)    | Read the GNU Info manual.                  |
| **Working with commands**           |                                           |                                            |
| 15                                  | [`type`](01-basic-commands.md#15-type)    | Show how a command name is interpreted.    |
| 16                                  | [`alias`](01-basic-commands.md#16-alias)  | Create a shortcut for a longer command.    |

## Module 2: [File Navigation](02-file-navigation.md)

Keyboard shortcuts for moving around inside `less`.

## Module 3: [Manipulating Files and Directories](03-manipulating-files.md)

| #                 | Command                                     | Description                         |
|-------------------|---------------------------------------------|-------------------------------------|
| **Create**        |                                             |                                     |
| 1                 | [`mkdir`](03-manipulating-files.md#1-mkdir) | Make a new directory.               |
| 2                 | [`cp`](03-manipulating-files.md#2-cp)       | Copy a file or directory.           |
| **Move / rename** |                                             |                                     |
| 3                 | [`mv`](03-manipulating-files.md#3-mv)       | Move or rename a file or directory. |
| **Delete**        |                                             |                                     |
| 4                 | [`rm`](03-manipulating-files.md#4-rm)       | Remove (delete) files.              |
| 5                 | [`rmdir`](03-manipulating-files.md#5-rmdir) | Remove an empty directory.          |
| **Link**          |                                             |                                     |
| 6                 | [`ln`](03-manipulating-files.md#6-ln)       | Create a hard or symbolic link.     |

## Module 4: [Finding Files](04-finding-files.md)

The lookup commands (combine them with the shell [wildcards](../wildcards.md)):

| #   | Command                                  | Description                                           |
|-----|------------------------------------------|-------------------------------------------------------|
| 1   | [`find`](04-finding-files.md#1-find)     | Search a directory tree by name, type, size, or time. |
| 2   | [`locate`](04-finding-files.md#2-locate) | Find files fast using a prebuilt index.               |
| 3   | [`which`](04-finding-files.md#3-which)   | Show the path of the executable for a command.        |
| 4   | [`grep`](04-finding-files.md#4-grep)     | Search inside files by content.                       |

## Module 5: [Processes and Jobs](05-processes.md)

| #                          | Command                                        | Description                                 |
|----------------------------|------------------------------------------------|---------------------------------------------|
| **Viewing processes**      |                                                |                                             |
| 1                          | [`ps`](05-processes.md#1-ps)                   | Snapshot of current processes.              |
| 2                          | [`top`](05-processes.md#2-top)                 | Live, refreshing view of running tasks.     |
| **Job control**            |                                                |                                             |
| 3                          | [`jobs`](05-processes.md#3-jobs)               | List active jobs in this shell.             |
| 4                          | [`bg`](05-processes.md#4-bg)                   | Resume a job in the background.             |
| 5                          | [`fg`](05-processes.md#5-fg)                   | Bring a job to the foreground.              |
| **Signalling / stopping**  |                                                |                                             |
| 6                          | [`kill`](05-processes.md#6-kill)               | Send a signal to a process by PID.          |
| 7                          | [`killall`](05-processes.md#7-killall)         | Kill processes by name.                     |
| **Scheduling priority**    |                                                |                                             |
| 8                          | [`nice`](05-processes.md#8-nice)               | Start a program with modified priority.     |
| 9                          | [`renice`](05-processes.md#9-renice)           | Change a running process's priority.        |
| **Persistence / power**    |                                                |                                             |
| 10                         | [`nohup`](05-processes.md#10-nohup)            | Run a command immune to hangups.            |
| 11                         | [`halt`/`poweroff`/`reboot`](05-processes.md#11-halt--poweroff--reboot) | Halt, power off, or restart. |
| 12                         | [`shutdown`](05-processes.md#12-shutdown)      | Shut down or reboot, optionally delayed.    |

---

> **See also:** [Linux Wildcards](../wildcards.md) — shell globbing patterns (`*`, `?`, `[ ]`, `{ }`); [Setting Variables](../variables.md) — shell and environment variables, `export`, and command substitution; [Quoting & Escaping](../quoting.md) — `"..."` vs `'...'` vs `\` and the variable-expansion quirks; and [Linux Directory Structure](../directory-structure.md) — the filesystem layout (FHS) and where installed software lives.
