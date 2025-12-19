# User and Group Management in Linux

## 🎯 Objectives

- Understand the concepts of users and groups in Linux.
- Learn to create a new user account using `useradd`.
- Learn how to set and manage user passwords with `passwd`.
- Learn to switch between user accounts using `su`.
- Learn to modify user account attributes with `usermod`.
- Learn to delete a user account using `userdel`.
- Learn to create, modify, and delete groups using `groupadd`, `groupmod`, and `groupdel`.
- Learn how to add and remove users from groups with `gpasswd`.
- Understand how to check user and group properties using `grep` and `man`.

## 📝 Instructions

1. **Check Current User:**
   
   - Use the `whoami` command to see the currently logged-in user.
     
     ```bash
     whoami
     ```

2. **Create a New User:**
   
   - Use the `useradd` command with `sudo` to create a new user.
     
     ```bash
     sudo useradd ajay
     ```

3. **Set a Password for the New User:**
   
   - The `useradd` command does not set a password. Use the `passwd` command.
     
     ```bash
     sudo passwd ajay
     ```
   - You will be prompted to enter and confirm a new password.

4. **Check User Account Properties:**
   
   - Use `grep` to search for the user's details in the `/etc/passwd` file.
     
     ```bash
     grep ajay /etc/passwd
     ```
   - **Output Breakdown:** `username:password_placeholder:UserID:GroupID:home_directory:default_shell`
   - Example: `ajay:x:1002:1003:/home/ajay:/bin/bash`

5. **Check User Password Properties:**
   
   - Use `grep` to search the `/etc/shadow` file. This requires `sudo`.
     
     ```bash
     sudo grep ajay /etc/shadow
     ```

6. **Switch to the New User Account:**
   
   - Use the `su` (switch user) command followed by the username.
     
     ```bash
     su ajay
     ```
   - If the current user has `sudo` privileges and the target user has no password, you might need `sudo su ajay`.
   - Verify the switch with `whoami`.

7. **Return to the Original User:**
   
   - Type `exit` and press Enter.
     
     ```bash
     exit
     ```

8. **Modify a User's Login Name:**
   
   - Use the `usermod` command with the `-l` (new_login_name) option.
   - **Syntax:** `sudo usermod -l <new_name> <old_name>`
     
     ```bash
     sudo usermod -l rohit ajay
     ```
   - Verify the change by grepping for the new username in `/etc/passwd`.

9. **Delete a User Account:**
   
   - Use the `userdel` command. This requires `sudo`.
     
     ```bash
     sudo userdel rohit
     ```
   - Verify deletion by grepping for the user; no output should be returned.

10. **Create a New Group:**
    
    
    
    - Use the `groupadd` command with `sudo`.
      
      ```bash
      sudo groupadd developer
      ```

11. **Check Group Properties:**
    
    - Use `grep` to search for the group's details in the `/etc/group` file.
      
      ```bash
      grep developer /etc/group
      ```
    - **Output Breakdown:** `group_name:password_placeholder:GroupID`

12. **Add a User to a Group:**
    
    NOTE: This will enter the user to a group called secondary group , the main group will not change and will remain the same . 
    
    - Use the `gpasswd` command with the `-a` (add) option.
    - **Syntax:** `sudo gpasswd -a <username> <groupname>`
      
      ```bash
      sudo gpasswd -a ec2-user developer
      ```

13. **Remove a User from a Group:**
    
    - Use the `gpasswd` command with the `-d` (delete) option.
    - **Syntax:** `sudo gpasswd -d <username> <groupname>`
      
      ```bash
      sudo gpasswd -d ec2-user developer
      ```

14. **Modify a Group:**
    
    - Use the `groupmod` command. For example, to change the name, use `-n`.
    - **Syntax:** `sudo groupmod -n <new_group_name> <old_group_name>`

15. **Delete a Group:**
    
    - Use the `groupdel` command. This removes the group and its associations.
      
      ```bash
      sudo groupdel developers
      ```

16. **Access Command Manuals:**
    
    - Use the `man` command to view the manual page for any command to see all options.
      
      ```bash
      man useradd
      ```
    - Press `q` to exit the manual page.

## ⚠️ Important Notes

- **Administrative Privileges:** Almost all user and group management commands require `sudo` as they perform system-level operations.
- **Password Management:** Creating a user with `useradd` does not assign a password. You must set it separately using the `passwd` command.
- **Configuration Files:**
  - User account information is stored in `/etc/passwd`.
  - User password hashes are stored in `/etc/shadow`.
  - Group information is stored in `/etc/group`.
- **Manual Pages (`man`):** The `man` command is your best friend for exploring all available options and flags for any Linux command. It is highly recommended to review the manual pages for each command discussed.
- **Switching Users (`su`):** The `su` command is used to switch to another user account. `exit` will return you to your previous session.
- **Deleting Groups:** Be cautious with `groupdel`, as it permanently removes the group's association with all users and files on the system.
