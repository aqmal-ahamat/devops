# Linux Commands for Project Finalization - Detailed Notes

## Objectives

- Learn to use cat command to display and combine file contents with line numbers
- Master touch command for creating empty files and updating timestamps
- Understand rm command for safely deleting files and directories
- Implement scp command for secure file transfers between local and remote systems
- Use mv command to move files and directories with proper permissions
- Apply unzip command to extract compressed website templates
- Utilize sudo command for elevated privileges when needed
- Deploy a website template from local system to EC2 instance

## Instructions

### Using Cat Command

1. **Display contents of a single file**
   
   ```bash
   cat filename
   ```

2. **Display contents of multiple files in sequence**
   
   ```bash
   cat file1 file2 file3
   ```
   
   - Contents display in the order files are listed
   - First file contents shown first, followed by second, then third

3. **Display contents with line numbers**
   
   ```bash
   cat -n filename
   ```

4. **Combine multiple files into a single file**
   
   ```bash
   cat source1 source2 > destination_file
   ```

### Using Touch Command

Is used to create new empty files or update the timestamps of existing files.

1. **Create a single empty file**
   
   ```bash
   touch newfile.txt
   ```

2. **Create multiple empty files simultaneously**
   
   ```bash
   touch file1.txt file2.txt file3.txt
   ```

3. **Touch command options:**
   
   - `-a`: Update access time only
   - `-m`: Update modification time only
   - `-c`: Do not create new files if they don't exist
   - `-r`: Set timestamps to match reference file
   - `-t`: Set specific timestamp as the access and modification time

### Using RM Command

1. **Remove files with confirmation**
   
   ```bash
   rm -i filename
   ```

2. **Force remove files without confirmation**
   
   ```bash
   rm -f filename
   ```

3. **Remove directories and contents recursively**
    recursive means delete the folder , subfolder and all the files.
   
   ```bash
   rm -r directory_name
   ```

4. **Remove file with recursive option and confirmation**
   
   ```bash
   rm -r filename
   ```
   
   - System will prompt for confirmation (y/n)

### Using SCP Command

Used to securely (Encrypted) copy content content between local machine and a remote machine.

1. **Copy file from local to remote system with security key**
   
   ```bash
   scp -i keyfile.pem local_file username@remote_ip:destination_path
   ```

2. **SCP command components:**
   
   - `-i`: Specify identity file (PEM key) for secure authentication
   - `local_file`: Source file on local computer
   - `username@remote_ip`: Remote server credentials
   - `destination_path`: Target location on remote server

3. **Example for copying website template to EC2:**
   
   ```bash
   scp -i your-key.pem 2135--finance.zip ec2-user@ec2-ip-address:/home/ec2-user/
   ```

### Using Unzip Command

1. **Extract ZIP file contents**
   
   ```bash
   unzip filename.zip
   ```

2. **Navigate to extracted folder**
   
   ```bash
   cd extracted_folder_name
   ```

### Using MV Command

1. **Move all contents from source to destination with sudo**
   
   ```bash
   sudo mv source_folder/* destination_path/
   ```

2. **Example for moving website files to nginx:**
   
   ```bash
   sudo mv 2135-finance/* /usr/share/nginx/html/
   ```

### Complete Website Deployment Workflow

1. **Navigate to nginx HTML directory**
   
   ```bash
   cd /usr/share/nginx/html
   ```

2. **List current files**
   
   ```bash
   ls
   ```

3. **Remove existing index.html file**
   
   ```bash
   rm -r index.html
   ```

4. **Switch to regular user if needed**
   
   ```bash
   su ec2-user
   ```

5. **Navigate to home directory**
   
   ```bash
   cd /home/ec2-user
   ```

6. **Check if ZIP file was transferred**
   
   ```bash
   ls
   ```

7. **Extract the website template**
   
   ```bash
   unzip 2135-finance.zip
   ```

8. **Move website files to nginx directory**
   
   ```bash
   sudo mv 2135-finance/* /usr/share/nginx/html/
   ```

9. **Verify files are in nginx directory**
   
   ```bash
   cd /usr/share/nginx/html
   ls
   ```

10. **Access website via browser using EC2 public IP**

## Important Notes

- **Security**: Always use `-i` option with SCP to include PEM key for secure file transfers
- **Permissions**: Use `sudo` when moving files to system directories like `/usr/share/nginx/html/`
- **File Paths**: Use absolute paths when moving files between different directory levels
- **Wildcards**: Use `*` to move all contents from a directory (`source_folder/*`)
- **Confirmation**: `-r` option with rm may require confirmation, respond with `y` for yes

## Command Summary

| Command | Purpose                          | Common Options                                     |
| ------- | -------------------------------- | -------------------------------------------------- |
| `cat`   | Display/combine files            | `-n` (line numbers)                                |
| `touch` | Create empty files               | `-a`, `-m`, `-c`, `-r`, `-t`                       |
| `rm`    | Remove files/directories         | `-r` (recursive), `-f` (force), `-i` (interactive) |
| `scp`   | Secure copy between systems      | `-i` (identity file)                               |
| `unzip` | Extract ZIP archives             | None basic usage                                   |
| `mv`    | Move/rename files                | None basic usage                                   |
| `sudo`  | Execute with elevated privileges | None basic usage                                   |

This workflow demonstrates the complete process of deploying a website template from a local system to an AWS EC2 instance using fundamental Linux commands.