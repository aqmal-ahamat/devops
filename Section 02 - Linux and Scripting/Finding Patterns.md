# Objectives

- Efficiently search for specific text patterns within files to analyze logs or codebases.
- Locate files and directories across the system based on various criteria like name, size, or permissions.
- Master the use of the Pipe (`|`) operator to chain commands and filter data in real-time.
- Combine `find`, `grep`, and other utilities to automate security audits and system monitoring.

# The Pipe Operator (`|`)

The pipe operator takes the **Standard Output** (the result) of the command on the left and passes it as **Standard Input** to the command on the right. 
- It allows you to "filter" results through multiple stages.
- Instead of saving a search result to a file and then searching that file, you do it all in one line.
- Think of it like an assembly line: `Command A` builds the parts, `|` moves them, and `Command B` finishes the job.

# Instructions

1. **Search Inside Files with grep**
   - Search for a specific string within a file:
     ```bash
     grep "search_term" filename.txt
     ```
   - Perform a case-insensitive search using the `-i` flag:
     ```bash
     grep -i "Search_Term" filename.txt
     ```
   - Search recursively through a directory using `-r`:
     ```bash
     grep -r "error_code" /var/log/
     ```

2. **Locate Files with find**
   - Find a file by its exact name (case-insensitive):
     ```bash
     find /home -iname "config.php"
     ```
   - Find files based on size (e.g., larger than 100MB):
     ```bash
     find /var/log -size +100M
     ```
   - Find files with specific permissions (Security Audit):
     ```bash
     find /bin -perm 4755
     ```

3. **Chaining Commands with the Pipe (`|`)**
   - **Filter find results with grep:** Use this if you have too many files and want to narrow them down by a keyword.
     ```bash
     find /etc -type f | grep "network"
     ```
   - **Search within specific files found by find:** Use `xargs` to tell grep to look *inside* the files identified by find.
     ```bash
     find . -name "*.log" | xargs grep "CRITICAL"
     ```
   - **Count occurrences:** Pipe grep into `wc -l` to see how many times a word appears.
     ```bash
     grep "Failed password" /var/log/auth.log | wc -l
     ```

4. **Advanced Combined Workflows**
   - Find all `.conf` files, search for "Listen", and display their line numbers:
     ```bash
     find /etc -name "*.conf" | xargs grep -n "Listen"
     ```
   - List all running processes and filter for a specific service (e.g., SSH):
     ```bash
     ps aux | grep ssh
     ```

# Common Pitfalls & Troubleshooting

- **Inside vs. Outside:** Remember: `find` looks for the **file**, `grep` looks for **text** inside the file.
- **grep** looks for **content** VS **find** looks for **metadata**
- **The "grep grep" Loop:** When you run `ps aux | grep ssh`, you might see the grep command itself in the results. Use `grep [s]sh` to hide the search command from the output.
- **Using xargs:** When piping `find` into `grep`, if you want to search *inside* the content of the found files, you usually need `xargs` or the `-exec` flag. A simple `find | grep` only searches the filenames.
- **Permission Denied:** If your search returns many "Permission denied" errors, append `2>/dev/null` to the end of your command to hide them.