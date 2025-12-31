# Objectives

- Manage file sizes and bundles for static website projects to improve transfer speeds and reduce bandwidth usage.
- Master the `zip` and `unzip` commands for cross-platform file sharing and structure preservation.
- Utilize `tar` and `gzip` for efficient, Linux-native archiving and compression.
- Monitor disk usage of files and directories using the `du` command to verify compression results.

# Instructions

1.  **Extract ZIP Files**
    -   Use the basic command to extract to the current directory:
        ```bash
        unzip filename.zip
        ```
    -   Use the `-d` option to extract to a specific destination directory:
        ```bash
        unzip filename.zip -d /path/to/destination
        ```
    -   *Optional:* Use `-l` to list contents without extracting, or `-q` for quiet mode.

2.  **Create ZIP Archives**
    -   Compress a directory recursively using the `-r` option:
        ```bash
        zip -r archive_name.zip source_folder
        ```
    -   *Note:* This creates a single file while preserving the internal directory structure.

3.  **Check Disk Usage**
    -   Verify file or directory sizes using the `du` (Disk Usage) command:
        ```bash
        du -h file_or_directory
        ```
    -   *Flags:* `-h` displays sizes in human-readable format (KB, MB, GB).

4.  **Create TAR Archives (Bundling)**
    -   Bundle multiple files into a single archive *without* compression:
        ```bash
        tar -cvf archive_name.tar source_directory
        ```
    -   *Flags:* `-c` (create), `-v` (verbose output), `-f` (filename).

5.  **Create Compressed TAR Archives (Tar + Gzip)**
    -   Bundle and compress in a single step using the `-z` flag:
        ```bash
        tar -czvf archive_name.tar.gz source_directory
        ```
    -   *Flags:* `-z` invokes `gzip` compression.

6.  **Extract TAR Archives**
    -   Extract a compressed tarball to the current directory:
        ```bash
        tar -xzvf archive_name.tar.gz
        ```
    -   Extract to a specific directory using the `-C` (change directory) flag:
        ```bash
        tar -xzvf archive_name.tar.gz -C /path/to/destination
        ```

# Zip vs Tar + Gzip

#### Use ZIP when:
- Sending files to Windows users (they have zip built-in) 🪟
- Email attachments (most email clients prefer zip) 📧
- Sharing with Mac/Windows mixed teams 👥
- Need quick extraction without special tools ⚡
- Compressing documents/media for general sharing 📁
Example: You're sending your project to a Windows-using teammate - use zip!

#### Use TAR+GZIP when:
- Linux server deployments (Docker, cloud servers) 🐧
- Best compression ratio needed (tar.gz usually smaller) 🗜️
- Preserving Linux permissions/symlinks 🔐
- Backup up Linux systems 🛡️
- CI/CD pipelines and automation 🤖
Example: Deploying your web app to a Linux server - use tar.gz!


**Quick Decision:**
- Cross-platform needed? → ZIP 🌍
- Linux-only environment? → TAR+GZIP 🐧
- Best compression? → TAR+GZIP 📉
- Easiest extraction? → ZIP ✨

# Common Pitfalls & Troubleshooting

-   **Tar vs. Gzip:** Remember that `tar` alone is just a container (Tape Archive) and does not reduce file size. You must use the `-z` flag or a separate compression tool like `gzip` to save disk space.
-   **Flag Order:** When using `tar`, always keep the `f` flag as the last option immediately followed by the archive filename (e.g., `-cvf myfiles.tar`).
-   **Directory Existence:** When extracting to a specific location (using `-d` for unzip or `-C` for tar), ensure the destination directory exists first; otherwise, the command may fail.
