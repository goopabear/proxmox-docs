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

## Module 2: [File Navigation](02-file-navigation.md)

Keyboard shortcuts for moving around inside `less`.

## Module 3: [Linux Directory Structure](03-directory-structure.md)

The top-level directories of the Linux filesystem (FHS) and what each is for — `/bin`, `/etc`, `/home`, `/var`, `/proc`, and the rest.

## Module 4: [Manipulating Files and Directories](04-manipulating-files.md)

| #                 | Command                                     | Description                         |
|-------------------|---------------------------------------------|-------------------------------------|
| **Create**        |                                             |                                     |
| 1                 | [`mkdir`](04-manipulating-files.md#1-mkdir) | Make a new directory.               |
| 2                 | [`cp`](04-manipulating-files.md#2-cp)       | Copy a file or directory.           |
| **Move / rename** |                                             |                                     |
| 3                 | [`mv`](04-manipulating-files.md#3-mv)       | Move or rename a file or directory. |
| **Delete**        |                                             |                                     |
| 4                 | [`rm`](04-manipulating-files.md#4-rm)       | Remove (delete) files.              |
| 5                 | [`rmdir`](04-manipulating-files.md#5-rmdir) | Remove an empty directory.          |
| **Link**          |                                             |                                     |
| 6                 | [`ln`](04-manipulating-files.md#6-ln)       | Create a hard or symbolic link.     |
