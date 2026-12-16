# Linux Notes — Table of Contents

Reference notes for the Linux commands and shell behaviour I use when working in the VM, grouped by topic.

| Folder | What's in it |
|---|---|
| [`basics/`](#basics) | Everyday commands and the `less` pager. |
| [`files/`](#files) | The filesystem layout and how to create, move, delete, and find files. |
| [`shell/`](#shell) | How the shell expands what you type: variables, quoting, and wildcards. |
| [`processes/`](#processes) | Seeing what's running, job control, priority, and powering down. |

---

## basics

### [Basic Linux Commands](basics/basic-commands.md)

| #                                   | Command                                   | Description                                |
|-------------------------------------|-------------------------------------------|--------------------------------------------|
| **System information**              |                                           |                                            |
| 1                                   | [`date`](basics/basic-commands.md#1-date)     | Show the current date and time.        |
| 2                                   | [`uptime`](basics/basic-commands.md#2-uptime) | Show how long the system has been running. |
| 3                                   | [`df`](basics/basic-commands.md#3-df)         | Show disk space usage per filesystem.  |
| 4                                   | [`free`](basics/basic-commands.md#4-free)     | Show memory (RAM) usage.               |
| **Navigating and inspecting files** |                                           |                                            |
| 5                                   | [`pwd`](basics/basic-commands.md#5-pwd)       | Print the current directory.           |
| 6                                   | [`cd`](basics/basic-commands.md#6-cd)         | Change directory.                      |
| 7                                   | [`ls`](basics/basic-commands.md#7-ls)         | List files.                            |
| 8                                   | [`file`](basics/basic-commands.md#8-file)     | Show what type a file is.              |
| 9                                   | [`less`](basics/basic-commands.md#9-less)     | View a file one screen at a time.      |
| **Getting help**                    |                                           |                                            |
| 10                                  | [`man`](basics/basic-commands.md#10-man)      | Show the manual page for a command.    |
| 11                                  | [`help`](basics/basic-commands.md#11-help)    | Show help for shell built-in commands. |
| 12                                  | [`whatis`](basics/basic-commands.md#12-whatis)| One-line description of a command.     |
| 13                                  | [`apropos`](basics/basic-commands.md#13-apropos)| Search man descriptions by keyword.  |
| 14                                  | [`info`](basics/basic-commands.md#14-info)    | Read the GNU Info manual.              |
| **Working with commands**           |                                           |                                            |
| 15                                  | [`type`](basics/basic-commands.md#15-type)    | Show how a command name is interpreted.|
| 16                                  | [`alias`](basics/basic-commands.md#16-alias)  | Create a shortcut for a longer command.|

### [File Navigation](basics/file-navigation.md)

Keyboard shortcuts for moving around inside `less`.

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
| **Scheduling priority**    |                                                |                                             |
| 8                          | [`nice`](processes/processes.md#8-nice)        | Start a program with modified priority.     |
| 9                          | [`renice`](processes/processes.md#9-renice)    | Change a running process's priority.        |
| **Persistence / power**    |                                                |                                             |
| 10                         | [`nohup`](processes/processes.md#10-nohup)     | Run a command immune to hangups.            |
| 11                         | [`halt`/`poweroff`/`reboot`](processes/processes.md#11-halt--poweroff--reboot) | Halt, power off, or restart. |
| 12                         | [`shutdown`](processes/processes.md#12-shutdown) | Shut down or reboot, optionally delayed.  |
