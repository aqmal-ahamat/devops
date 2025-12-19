# Objectives

- Monitor active processes and system performance in real-time to maintain stability.
- Understand process states, unique IDs (PIDs), and resource consumption (CPU/Memory).
- Control process execution, including the termination of unresponsive programs.
- Visualize process hierarchies and parent-child relationships for better troubleshooting.

# Instructions
Processes are started by the Operating System.
Programs are started by the User
processes which are not associated with the current terminal are the daemons

1.  **View Process Status (`ps`)**
    -   Display every current process running on the system:
        ```bash
        ps -e
        ```
    -   Display all processes, not just those associated with the current terminal:
        ```bash
        ps -a
        ```
    -   Display only currently running/active processes (filters out sleeping ones):
        ```bash
        ps -r
        ```

2.  **Advanced Process Monitoring**
    -   View detailed information for all processes in a user-oriented format:
        ```bash
        ps aux
        ```
	 a - gives all the processes
	 u - formats the response in a user oriented way
	 x - processes which are not associated with the current terminal
	 
	-   **Filter** results to find a specific service (e.g., nginx):
        ```bash
        ps aux | grep nginx
        ```
    -   *Key Output Fields:*
        -   **PID:** Unique Process ID.
        -   **TTY:** Terminal type (`?` indicates a background daemon).
        -   **STAT:** Process state (`S` = Sleeping, `R` = Running, `Z` = Zombie).
        -   **VSZ/RSS:** Virtual memory size vs. Resident Set Size (physical RAM).

3.  **Monitor System in Real-Time (`top`)**
    -   Launch the dynamic system monitor:
        ```bash
        top
        ```
    -   Press `q` to exit the interface.
    -   **Analyze CPU Metrics:**
        -   `us` (User CPU time): Processes controlled by users.
        -   `sy` (System CPU time): Kernel/OS tasks.
        -   `ni` (Nice CPU time): .
        -   `id` (Idle): Unused CPU capacity.
        -   `wa` (I/O Wait): Time spent waiting for disk read/write.
        -   `hi` (Hardware interrupts): time spend handling hardware interrupts.
        -   `si` (Software interrupts): time spend handling software interrupts.
        -   `st` (Steal time): time a VM has to wait until gets processed by the CPU
    -   **Analyze Memory:**
        -   **Mem:** Physical RAM usage.
        -   **Swap:** Disk space used as overflow memory (slower).

4.  **Terminate Processes (`kill`)**
    -   Identify the **PID** of the target process using `ps` or `top`.
    -   Send a termination signal to stop the process:
        ```bash
        kill <PID>
        ```
    -   *Example:* `kill 3742` (asks the process to stop politely).

5.  **View Process Tree (`pstree`)**
    -   Display a hierarchical tree of processes to see parent-child relationships:
        ```bash
        pstree
        ```
    -   Filter the tree for specific services:
        ```bash
        pstree -a | grep nginx
        ```

# Common Pitfalls & Troubleshooting

-   **High Swap Usage:** If you notice high usage in the **Swap** section of `top`, it means your physical RAM is exhausted. This will significantly degrade system performance as disk I/O is much slower than RAM.
-   **Zombie Processes:** A process state of `Z` (Zombie) means the process has finished execution but hasn't been properly cleaned up by its parent. These don't consume resources but clutter the process table.
-   **Daemons:** If you see a `?` in the TTY column of `ps` output, it indicates a **daemon**—a background process not attached to any specific user terminal (common for services like web servers).
