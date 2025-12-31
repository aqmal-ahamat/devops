# System Information Commands in Linux

## Objectives

- Gather comprehensive system details including OS, kernel, and hardware architecture.
- Monitor system uptime, load averages, and user activity.
- Analyze disk space usage for file systems and specific directories.
- Inspect memory utilization (RAM and Swap) to ensure optimal performance.

## Instructions

### 1. System Information (`uname`)

The `uname` (Unix Name) command displays information about the Linux operating system and hardware.

- **Syntax:** `uname [options]`
- **Common Options:**
    - `-a`: Display all available information (Kernel, Node name, Kernel release, Version, Machine, Processor, OS).
    - `-s`: Display the kernel name (e.g., Linux).
    - `-r`: Display the kernel release version.
    - `-m`: Display the machine hardware name (e.g., x86_64).
    - `-n`: Display the network node hostname.

### 2. System Uptime & Load (`uptime`)

Use `uptime` to see how long the system has been running and its current load.

- **Command:** `uptime`
- **Output Breakdown:**
    1.  **Current Time:** System clock time.
    2.  **Up:** Duration the system has been running.
    3.  **Users:** Number of currently logged-in users.
    4.  **Load Average:** CPU load averages for the last 1, 5, and 15 minutes.
- **Human-Readable Format:** `uptime -p` (e.g., "up 2 weeks, 3 days, 4 hours").
- **Use Case:** Monitoring server health and identifying unexpected reboots or high traffic loads.

### 3. Current User Identity (`whoami`)

- **Command:** `whoami`
- **Output:** Returns the username of the current effective user (e.g., `ec2-user`).

### 4. User Session Activity (`who`)

The `who` command displays information about users currently logged into the system.

- **Syntax:** `who [options]`
- **Output Columns:**
    - **Username:** Who is logged in.
    - **Terminal:** The terminal line (e.g., `pts/0`).
    - **Date/Time:** When the session started.
    - **Remote Host:** IP address of the connecting machine.
- **Options:**
    - `-H`: Print column headers.
    - `-b`: Show time of last system boot.
    - `-q`: Show only the count of logged-in users.

### 5. Disk Free Space (`df`)

`df` (Disk Free) reports the amount of available disk space for file systems.

- **Syntax:** `df [options]`
- **Common Options:**
    - `-h`: Print sizes in human-readable format (KB, MB, GB).
    - `-T`: Print file system type (e.g., ext4, xfs).
    - `--total`: Display a grand total line.
- **Key Columns:** `Filesystem`, `Size`, `Used`, `Avail`, `Use%`, `Mounted on`.
- **Use Case:** Preventing "disk full" errors by monitoring storage partitions.

### 6. Disk Usage (`du`)

`du` (Disk Usage) estimates file space usage for specific files and directories.

- **Syntax:** `du [options] [path]`
- **Common Options:**
    - `-h`: Human-readable format.
    - `-s`: Summary only (total size of directory, not contents).
    - `-c`: Produce a grand total.
    - `-a`: Write counts for all files, not just directories.
- **Use Case:** Finding large files or directories that are consuming disk space.

### 7. Memory Usage (`free`)

The `free` command displays the total amount of free and used physical and swap memory.

- **Syntax:** `free [options]`
- **Common Options:**
    - `-h`: Human-readable format.
    - `-t`: Display a line showing the totals.
    - `-s <seconds>`: Continuously update every N seconds.
- **Output Breakdown:**
    - **Mem:** Physical RAM usage.
    - **Swap:** Virtual memory usage (disk space used as RAM).
    - **Buffers/Cache:** Memory used by kernel buffers and page cache.
    - **Available:** Estimation of how much memory is available for starting new applications.

## Important Notes

- **Load Average:** In `uptime`, a load average near 0.00 means the system is idle. A load average higher than the number of CPU cores indicates a bottleneck.
- **DF vs DU:** Use `df` to check the "container" (partition) size and `du` to check the "contents" (files) size.
- **Swap Memory:** If `free` shows high Swap usage, it indicates the physical RAM is full, which can severely degrade performance.
- **Maintenance:** Regular monitoring with these commands helps plan maintenance windows (updates/patches) during low-traffic periods.
