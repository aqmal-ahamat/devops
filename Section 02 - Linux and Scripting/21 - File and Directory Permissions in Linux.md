# File and Directory Permissions in Linux

## Objectives

- Understand Linux permission system for security and privacy control
- Learn three permission types: read, write, and execute permissions
- Identify three user categories: owner, group, and other users
- View file permissions using ls command with -l option
- Master chmod command with numeric (absolute) mode permissions
- Apply chmod command using symbolic mode for granular control
- Change file ownership using chown command effectively
- Modify group ownership with chgrp command properly
- Implement Access Control Lists for fine-grained permissions
- Handle permission errors using sudo when necessary

## Instructions

### Understanding Permission Fundamentals

1. Learn the three core permission types:
   
   - **Read (r)**: View file contents or list directory contents
   - **Write (w)**: Modify file contents or add/remove/rename directory files
   - **Execute (x)**: Run files as programs or traverse directories

2. Understand the three user categories:
   
   - **Owner**: User who created the file (e.g., ec2-user)
   - **Group**: Users belonging to file's associated group
   - **Others**: All remaining users not owner or in group

### Viewing Current Permissions

3. Use ls command with -l option to view permissions:
   
   ```bash
   ls -l
   ```
4. Interpret permission string format:
   - First character: file type (d = directory, - = regular file)
   - Characters 2-4: owner permissions (rwx)
   - Characters 5-7: group permissions (rwx)
   - Characters 8-10: others permissions (rwx)

### Changing Permissions with chmod - Numeric Mode

5. Understand numeric permission values:
   
   - Read = 4, Write = 2, Execute = 1
   - Combine values: 6 = read+write, 7 = read+write+execute, 5 = read+execute

6. Apply numeric permissions to files:
   
   ```bash
   chmod 644 filename.txt    # Owner: rw, Group: r, Others: r
   chmod 604 filename.txt    # Owner: rw, Group: r, Others: none
   ```

7. Apply permissions recursively to directories:
   
   ```bash
   chmod -R 644 directoryname
   ```

### Changing Permissions with chmod - Symbolic Mode

8. Learn symbolic mode components:
   
   - **Identities**: u (owner), g (group), o (others), a (all)
   - **Operators**: + (add), - (remove), = (set exactly)
   - **Permissions**: r (read), w (write), x (execute)

9. Apply symbolic permissions:
   
   ```bash
   chmod u+x filename.txt    # Add execute permission for owner
   chmod g-w filename.txt    # Remove write permission from group
   chmod o=r filename.txt    # Set others to read-only
   ```

### Managing File Ownership with chown

10. Change file ownership to new user:
    
    ```bash
    sudo chown newuser filename.txt
    ```

11. Change both owner and group simultaneously:
    
    ```bash
    sudo chown newuser:newgroup filename.txt
    ```

12. Apply ownership changes recursively:
    
    ```bash
    sudo chown -R newuser:newgroup directoryname
    ```

13. Use numeric user/group IDs instead of names:
    
    ```bash
    sudo chown 1001:1002 filename.txt    # UID:GID format
    ```

### Managing Group Ownership with chgrp

14. Change group ownership only:
    
    ```bash
    sudo chgrp newgroup filename.txt
    ```

### Working with Access Control Lists (ACLs)

More fine tuned control over a file/folder permissions

15. View current ACL entries:
    
    ```bash
    getfacl filename.txt
    
    ```

16. Modify ACL entries for specific users:
    
    ### Syntax: Setfacl
    
    **Command Structure:** `setfacl [options] <ACL entry> <file or directory>`
    
    **Options:** The `setfacl` command supports several options that modify its behavior. These options are represented with a dash (`-`) or double dash (`--`). Some common options include:
    
    - **-m** or **--modify**: Modify existing ACL entries.
    
    - **-x** or **--remove**: Remove specific ACL entries.
    
    - **-b** or **--remove-all**: Remove all ACL entries.
    
    - **-R** or **--recursive**: Apply changes recursively to files and directories within a directory.
    
    **ACL Entry:** The ACL entry defines the permissions and the user or group to which the permissions are assigned. It follows a specific format:
    
    `[entity-type]:[entity-name]:[permissions]`
    
    - **entity-type**: Specifies the type of entity, which can be:
      
      - `u` for **user**
      
      - `g` for **group**
      
      - `m` for **mask** (default permission for new files and directories).
    
    - **entity-name**: Specifies the name of the user or group.
    
    - **permissions**: Specifies the permissions to be granted. It can be a combination of:
      
      - `r` (read)
      
      - `w` (write)
      
      - `x` (execute)
      
      - `d` (delete)
    
    ```bash
    sudo setfacl -m u:username:rw filename.txt
    ```

17. Remove specific ACL entries:
    
    ```bash
    sudo setfacl -x u:username filename.txt
    ```

18. Remove all ACL entries from file:
    
    ```bash
    sudo setfacl -b filename.txt
    ```

19. Apply ACL changes recursively to directories:
    
    ```bash
    sudo setfacl -R -m u:username:rw directoryname
    ```

### Prerequisites - User and Group Creation

20. Create new users when needed:
    
    ```bash
    sudo useradd newusername
    ```

21. Create new groups when needed:
    
    ```bash
    sudo groupadd newgroupname
    ```

## Common Pitfalls & Troubleshooting

- **"Invalid user" error**: Create the user first with `sudo useradd username` before using chown
- **"Permission denied" errors**: Use `sudo` prefix when modifying permissions/ownership of files you don't own
- **"Operation not permitted"**: Always use `sudo` with chown and chgrp commands as they require elevated privileges
- **ACL commands unavailable**: Install ACL utilities with `sudo apt-get install acl` on Debian/Ubuntu systems
- **Recursive permission warnings**: Be cautious with `-R` option as it affects all files and subdirectories
- **Numeric permission confusion**: Remember order is always owner-group-others (e.g., 644 = 6-4-4)
- **Symbolic mode syntax errors**: Use format `identity[operator]permission` (e.g., `u+x`, `g-w`, `o=r`)
- **Group ownership unchanged**: chown only changes group when specified with `user:group` format