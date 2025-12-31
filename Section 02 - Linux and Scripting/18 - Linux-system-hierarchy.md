# Objectives

- Understand the Linux File System Hierarchy (FHS) and the purpose of key top-level directories.
- Differentiate between system binaries, configuration files, user data, and variable data locations.
- Navigate to specific application directories (e.g., Nginx default HTML location).
- Use the `cat` command to display and concatenate file contents.

# Linux File System Hierarchy (Key Directories)

| Directory  | Purpose                                                                    |
| :--------- | :------------------------------------------------------------------------- |
| `/` (Root) | The top-level directory containing all other files and directories.        |
| `/bin`     | Essential user binaries (commands like `ls`, `cp`, `mkdir`).               |
| `/sbin`    | System binaries (admin commands like `fsck`, `ip`).                        |
| `/boot`    | Static files of the boot loader (kernel, initrd).                          |
| `/dev`     | Device files (representing hardware like hard drives, terminals).          |
| `/etc`     | Host-specific system-wide configuration files.                             |
| `/home`    | User home directories (e.g., `/home/ec2-user`).                            |
| `/root`    | Home directory for the root user (distinct from `/`).                      |
| `/lib`     | Essential shared libraries and kernel modules.                             |
| `/media`   | Mount point for removable media (USB, CD-ROM).                             |
| `/mnt`     | Temporarily mounted filesystems.                                           |
| `/opt`     | Add-on application software packages.                                      |
| `/proc`    | Virtual filesystem documenting kernel and process status.                  |
| `/tmp`     | Temporary files (often cleared at reboot).                                 |
| `/usr`     | Multi-user utilities and applications (contains `/usr/bin`, `/usr/share`). |
| `/var`     | Variable files (logs, spool files, temporary e-mail files).                |

# Instructions

1.  **Navigate to Nginx HTML Directory**
    - The default location for Nginx HTML files varies by distribution.
    - Common location: `/var/www/html`
    - **Specific location for this install:** `/usr/share/nginx/html`
    - Execute: `cd /usr/share/nginx/html`
    - *Tip: If you are deep in another directory (e.g., `/var/log`), use the absolute path starting with `/` to jump directly.*

2.  **Verify Directory Contents**
    - Run `ls` to see the files.
    - Identify `index.html` (the default welcome page).

3.  **View File Contents with `cat`**
    - Command: `cat index.html`
    - This displays the raw HTML source code of the welcome page in the terminal.

4.  **Advanced `cat` Usage**
    - **Line Numbers:** `cat -n index.html` (numbers all lines).
    - **Non-Empty Line Numbers:** `cat -b index.html` (numbers only lines with text).
    - **Squeeze Blank Lines:** `cat -s index.html` (collapses consecutive empty lines).
    - **Show End of Line:** `cat -E index.html` (adds `$` at the end of each line).
    - **View Multiple Files:** `cat file1.txt file2.txt` (displays contents of both sequentially).

# Common Pitfalls & Troubleshooting

- **Root vs. `/root`:** Do not confuse the **Root Directory** (`/`) with the **Root User's Home Directory** (`/root`). They are different locations.
- **Navigation Errors:** When changing directories from a deep path (e.g., `/var/log/nginx`), typing `cd usr` will fail because `usr` is not inside `nginx`. You must use `cd /usr` (absolute) or `cd ../../../usr` (relative).
- **File vs. Directory:** Remember, you `cd` into directories but `cat` files. If you try to `cat` a directory, you'll get an error.
