# Text Editors, Package Manager and Sudo Commands

## Objectives

- Learn to use nano, vi, and vim text editors for file modification
- Understand package management with yum and apt commands  
- Master sudo command usage and permission management
- Install software packages on different Linux distributions
- Navigate between command and insert modes in vi/vim
- Edit system configuration files safely with proper permissions
- Check user group memberships and sudo privileges
- Update Linux systems using appropriate package managers.
## Instructions

### Text Editors Installation and Usage

1. **Check if text editors are installed**
   
   ```bash
   nano --version
   vi --version
   vim --version
   ```

2. **Install missing text editors on RH-based systems**
   
   ```bash
   sudo yum install nano
   sudo yum install vi
   sudo yum install vim
   ```

3. **Install missing text editors on Debian-based systems**
   
   ```bash
   sudo apt install nano
   sudo apt install vi
   sudo apt install vim
   ```

4. **Use nano editor for basic file editing**
   
   - Open file: `nano filename.html`
   - Make edits using keyboard
   - Save changes: `Ctrl + O` then `Enter`
   - Exit editor: `Ctrl + X`

5. **Use vi editor with mode switching**
   
   - Open file: `vi filename.html`
   - Enter insert mode: Press `i` key
   - Make edits to the file content
   - Exit insert mode: Press `Esc` key
   - Save and quit: `:wq` then `Enter`
   - Quit without saving: `:q!` then `Enter`

6. **Use vim editor (VI improved) for advanced editing**
   
   - Open file: `vim filename.html`
   - Enter insert mode: Press `i` key
   - Make edits to the file content
   - Exit insert mode: Press `Esc` key
   - Save and quit: `:wq` then `Enter`
   - Vim provides enhanced features over standard vi

### Package Management

Softwares are stored in a collection of repositories and each repositories contains a softwares/packages.

package manager will find,download and install , unpack, putting in the right place ,the package. Check for dependancies and make sure to download and install. Check for updates and handle removal.

7. **Update RH-based systems (Amazon Linux, CentOS, Fedora)**
   
   ```bash
   sudo yum update
   ```

8. **Update Debian-based systems (Ubuntu, Debian)**
   
   ```bash
   sudo apt update
   sudo apt upgrade
   ```

9. **Install packages using yum (RH-based)**
   
   ```bash
   sudo yum install package-name
   ```

10. **Install packages using apt (Debian-based)**
    
    ```bash
    sudo apt install package-name
    ```

### Sudo Command and Permissions

sudo stands for superuser do. when sudo command is executed the system will check if the current user is allowed to run superuser commands. By checking a file called sudoer file. located in etc/sudoers

11. **Use sudo for privileged operations**
    
    ```bash
    sudo command-that-needs-privileges
    ```

12. **Check current user groups and permissions**
    
    ```bash
    id
    ```

13. **List available sudo commands for current user**
    
    ```bash
    sudo -l
    ```

14. **Edit sudoers file safely**
    
    visudo commad is used to safely edit the sudoers file. 
    
    ```bash
    sudo visudo
    ```

15. **Check if user is in wheel group (for sudo access)**
    
    ```bash
    groups username
    
    ```

To add a user as a root user 



## Common Pitfalls & Troubleshooting

- **Permission Denied Error**: Always use `sudo` before commands that require root privileges like `yum update` or editing system files
- **Text Editor Mode Confusion**: In vi/vim, remember you're in command mode by default. Press `i` to enter insert mode for editing, then `Esc` to return to command mode for saving/quitting
- **Wrong Package Manager**: Use `yum` for RH-based distributions (Amazon Linux, CentOS, Fedora) and `apt` for Debian-based systems (Ubuntu, Debian)
- **Sudoers File Editing**: Never edit `/etc/sudoers` directly with regular editors. Always use `sudo visudo` to safely edit with syntax checking
- **Wheel Group Membership**: Users must be in the `wheel` group to use sudo. Check with `id` command and add to sudoers file if needed
- **Force Quitting Text Editors**: Use `:q!` in vi/vim to exit without saving changes when you make unwanted modifications
- **Package Installation Failures**: Always run `sudo yum update` or `sudo apt update` before installing new packages to refresh package repositories