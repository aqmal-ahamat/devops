# Objectives

- Master the Linux file system hierarchy and navigation using the `cd` (Change Directory) command.
- Understand the difference between the root directory (`/`) and a user's home directory.
- Learn to list directory contents with various options using `ls` (List).
- Differentiate between absolute and relative paths for efficient navigation.
- Use the `man` command to access manual pages for command documentation.

# Instructions

1.  **Navigate to Root vs. Home**
    - Use `cd` (without arguments) to return to your current user's **home directory**.
    - Use `cd /` to navigate to the **root directory** (the top level of the file system).
    - Verify your location using `pwd` (Print Working Directory).
    - *Observation:* Note the command prompt change (e.g., `#` for root user).

2.  **List Directory Contents (`ls`)**
    - Run `ls` to see files and folders in the current directory.
    - **Long Listing:** Use `ls -l` to see detailed info (permissions, owner, size, date).
    - **Show Hidden Files:** Use `ls -a` to see files starting with `.` (dot).
    - **Human Readable:** Use `ls -lh` to see file sizes in KB, MB, GB instead of bytes.
    - **Recursive List:** Use `ls -R` to list contents of all subdirectories (use with caution in large directories).
    - **Combine Options:** Example: `ls -la` combines long listing and hidden files.

3.  **Navigate Down the Hierarchy**
    - Use `cd <directory_name>` to enter a subdirectory.
    - Example: `cd bin` (from root) takes you into the `/bin` folder.

4.  **Navigate Up the Hierarchy (Relative Paths)**
    - Use `cd ..` to move **one level up** (to the parent directory).
    - Use `cd ../..` to move **two levels up** at once.
    - Example: From `/var/log/nginx`, running `cd ../..` takes you directly to `/var`.

5.  **Understand Path Types**
    - **Absolute Path:** Starts from root (e.g., `/var/log/nginx`). Always works from anywhere.
    - **Relative Path:** Starts from current location (e.g., `cd ..` or `cd nginx`).
    - **Current Directory:** `.` (single dot) represents the current directory (useful in scripts).

6.  **Access Documentation**
    - Run `man ls` to open the manual page for the list command.
    - Press `q` to exit the manual view.

# Common Pitfalls & Troubleshooting

- **Root vs. Home:** Beginners often confuse `/` (root of system) with `~` or empty `cd` (home of user). They are different locations.
- **Hidden Files:** If you can't find a config file, it might be hidden. Remember to use `ls -a`.
- **File vs. Directory:** In standard color schemes, **Blue** usually indicates a directory, while **White** indicates a file.
- **Recursive Listing:** Running `ls -R` at the root (`/`) level will flood your screen; avoid doing this on the entire system.
