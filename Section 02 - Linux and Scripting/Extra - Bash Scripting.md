# 🚀 Bash Scripting Complete Study Notes
*Based on Herbert's Bash Scripting Tutorial for Beginners*

---

## 📚 **SECTION 1: INTRODUCTION TO BASH**

### What is Bash?
- **BASH** = **B**ourne **A**gain **SH**ell
- Replaced the Bourne shell in the GNU/Linux project
- Most popular shell scripting language for Linux
- Included in macOS and Windows (via WSL)

### Why Learn Bash?
✅ **Pros:**
- Most popular shell scripting for Linux
- Been around since early days of Linux
- Cross-platform (Linux, macOS, Windows WSL)
- Essential for system administration
- Great for simple automation tasks

❌ **Cons:**
- Lacks object-oriented programming
- More complex syntax than Python
- Harder to read/write than modern languages
- Limited for advanced scripting

### When to Use Bash vs Python
- **Bash**: Simple system scripts, file operations, command automation
- **Python**: Complex applications, data processing, OOP needed
- **Both can work together** - Bash often used with tools like Ansible

---

## 🛠️ **SECTION 2: GETTING STARTED**

### Prerequisites
- **Basic Linux knowledge required**
- **Windows**: Use WSL (Windows Subsystem for Linux)
- **macOS**: Native terminal (ensure bash is default shell)
- **Linux**: Native terminal

### Essential Commands

#### Display Text
```bash
# Echo command - displays text
echo "Hello World"

# Cat command - displays file contents
cat filename.txt
```

#### File Operations with Vim
```bash
# Create/open file
vim filename.txt

# Vim modes:
# Press 'i' for INSERT mode
# Press 'a' for APPEND mode  
# Press 'ESC' to exit insert mode
# Type ':w' to write (save)
# Type ':q' to quit
# Type ':wq' to write and quit
# Type ':q!' to quit without saving
```

#### Directory Navigation
```bash
# List files
ls -l    # Long format with permissions

# Print working directory
pwd
```

---

## 📝 **SECTION 3: YOUR FIRST BASH SCRIPT**

### Script Creation
```bash
# 1. Create script file
vim myscript.sh

# 2. Add shebang (interpreter directive)
#!/bin/bash

# 3. Add your commands
echo "Hello World"

# 4. Save and exit Vim (:wq)

# 5. Make executable
chmod u+x myscript.sh

# 6. Run script
./myscript.sh
```

### Understanding the Shebang
```bash
#!/bin/bash
```
- Tells system which interpreter to use
- `#!` = shebang
- `/bin/bash` = full path to bash interpreter
- Always include this in bash scripts!

### File Permissions
```bash
# View permissions
ls -l myscript.sh

# Add executable permission for owner only
chmod u+x myscript.sh

# Remove executable permission
chmod u-x myscript.sh
```

---

## 🔧 **SECTION 4: VARIABLES**

### Variable Assignment & Usage
```bash
#!/bin/bash

# Variable assignment (no spaces around =)
first_name="Herbert"
last_name="Lindemans"

# Using variables
echo "Hello, $first_name $last_name"

# Alternative syntax for clarity
echo "Hello, ${first_name} ${last_name}"
```

### Variable Naming Best Practices
- Use descriptive names: `user_count` vs `uc`
- Use underscores for spaces
- Avoid special characters
- Case sensitive

### Reading User Input
```bash
#!/bin/bash

# Prompt for input
echo "What is your first name?"
read first_name

echo "What is your last name?"
read last_name

echo "Hello, $first_name $last_name"
```

---

## 📥 **SECTION 5: POSITIONAL ARGUMENTS**

### Understanding Positional Arguments
```bash
#!/bin/bash

# $1 = first argument
# $2 = second argument  
# $0 = script name
# $# = number of arguments
# $@ = all arguments as separate words
# $* = all arguments as single string

echo "Hello, $1 $2"
```

### Running with Arguments
```bash
./script.sh Herbert Lindemans
# Output: Hello, Herbert Lindemans
```

---

## 🔀 **SECTION 6: PIPING & REDIRECTION**

### Piping (|) - Send output to another command
```bash
# List files and filter for bash
ls -l /usr/bin | grep bash

# Count lines in output
ls -l | wc -l

# Find specific processes
ps aux | grep python
```

### Output Redirection

#### Overwrite (>)
```bash
# Overwrite file with output
echo "Hello World" > output.txt

# WARNING: This overwrites existing files!
```

#### Append (>>)
```bash
# Append to file
echo "New line" >> output.txt

# Good for logging
echo "$(date): Script ran" >> logfile.log
```

### Input Redirection (<)
```bash
# Count words in file
wc -w < filename.txt

# Send file content to command
sort < unsorted.txt
```

### Here Documents (<<)
```bash
# Multiple lines of input
cat << EOF
Line 1
Line 2
Line 3
EOF
```

### Here Strings (<<<)
```bash
# Single string input
wc -w <<< "Hello world this is a test"
```

---
## EXTRA : OPERATORS

**AND** Operators : &&
**OR** Operators : |
**NOT** Operators : !

## 🔀 **SECTION 7: CONDITIONAL STATEMENTS**

### Test Commands & Exit Codes
```bash
# Exit codes:
# 0 = success/true
# 1 = failure/false
# Other numbers = specific errors

# Test expressions
[ "hello" = "hello" ]   # Returns 0 (true)
echo $?                 # Shows exit code

[ 1 -eq 0 ]            # Returns 1 (false)
echo $?                 # Shows exit code
```

### If/Elif/Else Statements
```bash
#!/bin/bash

# Case-insensitive comparison
if [ "${1,,}" = "herbert" ]; then
    echo "Oh, you're the boss here. Welcome."
elif [ "${1,,}" = "help" ]; then
    echo "Just enter your username, dummy."
else
    echo "I don't know who you are, but you're not the boss of me."
fi
```

### Case Statements (Better for multiple values)
```bash
#!/bin/bash

case "${1,,}" in
    "herbert"|"admin")
        echo "Oh, you're the boss here. Welcome."
        ;;
    "help")
        echo "Just enter your username, dummy."
        ;;
    *)
        echo "Hello there, but you're not the boss of me. Please enter a valid username."
        ;;
esac
```

---

## 🔄 **SECTION 8: ARRAYS & LOOPS**

### Arrays
```bash
#!/bin/bash

# Create array
my_first_list=(1 2 3 4 5)

# Access entire array
echo ${my_first_list[@]}

# Access specific element (0-based indexing)
echo ${my_first_list[0]}    # Output: 1

# Get array length
echo ${#my_first_list[@]}   # Output: 5

# Add element
my_first_list[5]=6
```

### For Loops
```bash
#!/bin/bash

# Loop over array
numbers=(1 2 3 4 5)
for item in ${numbers[@]}; do
    echo "Number: $item"
done

# Count characters in each word
words=("hello" "world" "bash")
for word in ${words[@]}; do
    echo -n "$word" | wc -c
done
```

### While Loops
```bash
#!/bin/bash

counter=1
while [ $counter -le 5 ]; do
    echo "Count: $counter"
    ((counter++))
done
```

---

## 🏗️ **SECTION 9: FUNCTIONS**

### Basic Function
```bash
#!/bin/bash

# Define function
show_uptime() {
    # Capture command output to variables
    up=$(uptime -p | cut -c4-)
    since=$(uptime -s)
    
    # Display formatted output
    cat << EOF
--------------------------------
This machine has been up for $up
It has been running since $since
--------------------------------
EOF
}

# Call function
show_uptime
```

### Functions with Local Variables
```bash
#!/bin/bash

# Global variables (bad practice)
global_var="global"

# Function with local variables
safe_function() {
    local local_var="local"
    echo "Inside function: $local_var"
    echo "Global accessible: $global_var"
}

# Call function
safe_function

# Local variable not accessible outside
echo "Outside function: $local_var"    # Empty
```

### Functions with Parameters
```bash
#!/bin/bash

greet_user() {
    echo "Hello, $1"
    
    # Validate input and return status
    if [ "${1,,}" = "herbert" ]; then
        return 0    # Success
    else
        return 1    # Failure
    fi
}

# Call function with argument
greet_user "Herbert"

# Check return status
if [ $? -eq 1 ]; then
    echo "Someone unknown called the function"
fi
```

---

## 🔍 **SECTION 10: TEXT PROCESSING TOOLS**

### AWK - Pattern Scanning and Processing
```bash
# Basic AWK - print first field
awk '{print $1}' filename.txt

# AWK with custom separator (comma)
awk -F, '{print $1}' csv_file.csv

# Pipe into AWK
echo "just get this word: hello" | awk '{print $5}'

# AWK with different separator
echo "name:value:age" | awk -F: '{print $2}'
```

### SED - Stream Editor
```bash
# Basic substitution
sed 's/fly/grasshopper/g' filename.txt

# Replace in file (with backup)
sed -i.original 's/fly/grasshopper/g' filename.txt

# Structure: sed 's/PATTERN/REPLACEMENT/FLAGS' filename
# s = substitute mode
# PATTERN = what to find
# REPLACEMENT = what to replace with  
# g = global (all occurrences)
# i = case-insensitive
```

---

## 🎯 **SECTION 11: PRACTICAL EXAMPLES**

### System Information Script
```bash
#!/bin/bash

system_info() {
    echo "=== System Information ==="
    echo "Hostname: $(hostname)"
    echo "Uptime: $(uptime -p)"
    echo "Disk Usage:"
    df -h | grep -E '^/dev/'
    echo "Memory Usage:"
    free -h
}

system_info
```

### Backup Script
```bash
#!/bin/bash

backup_files() {
    local source_dir="$1"
    local backup_dir="$2"
    local timestamp=$(date +%Y%m%d_%H%M%S)
    local backup_name="backup_${timestamp}.tar.gz"
    
    echo "Creating backup of $source_dir..."
    tar -czf "${backup_dir}/${backup_name}" "$source_dir"
    echo "Backup created: ${backup_dir}/${backup_name}"
}

# Usage: ./backup.sh /path/to/source /path/to/backup
backup_files "$1" "$2"
```

### Log Monitor
```bash
#!/bin/bash

monitor_log() {
    local log_file="$1"
    local error_count=0
    
    echo "Monitoring $log_file for errors..."
    
    while IFS= read -r line; do
        if [[ $line == *"ERROR"* ]]; then
            ((error_count++))
            echo "Error found: $line"
        fi
    done < "$log_file"
    
    echo "Total errors found: $error_count"
}

monitor_log "/var/log/system.log"
```

---

## ⚡ **SECTION 12: QUICK REFERENCE CHEAT SHEET**

### Variable Operations
```bash
# Assignment
name="value"

# Usage
echo $name
echo ${name}

# Case-insensitive comparison
if [ "${var,,}" = "value" ]; then
```

### Common Tests
```bash
# File tests
[ -f file.txt ]     # File exists
[ -d directory ]    # Directory exists
[ -r file.txt ]     # File is readable
[ -w file.txt ]     # File is writable

# String tests
[ "$str1" = "$str2" ]    # Equal
[ "$str1" != "$str2" ]   # Not equal
[ -z "$str" ]            # Empty
[ -n "$str" ]            # Not empty

# Number tests
[ $num1 -eq $num2 ]      # Equal
[ $num1 -ne $num2 ]      # Not equal
[ $num1 -lt $num2 ]      # Less than
[ $num1 -le $num2 ]      # Less than or equal
[ $num1 -gt $num2 ]      # Greater than
[ $num1 -ge $num2 ]      # Greater than or equal
```

### Special Variables
```bash
$0      # Script name
$1-$9   # Positional arguments
$#      # Number of arguments
$@      # All arguments as separate words
$*      # All arguments as single string
$?      # Exit status of last command
$$      # Process ID of current shell
$!      # Process ID of last background command
```

### Useful Commands
```bash
# File operations
chmod u+x script.sh    # Make executable
wc -l file.txt        # Count lines
grep "pattern" file    # Search in file
sort file.txt         # Sort lines
uniq file.txt         # Remove duplicates

# Process management
ps aux               # List processes
kill PID            # Kill process
nohup command &     # Run in background

# Text processing
cut -d: -f1 file    # Cut by delimiter
tr 'a-z' 'A-Z'      # Transform characters
```

---

## 🚀 **NEXT STEPS**

1. **Practice each concept** - Create small scripts for each topic
2. **Build real projects** - Automate your daily tasks
3. **Learn regular expressions** - Essential for sed/grep
4. **Explore advanced topics** - Process management, signals, traps
5. **Study other shells** - zsh, fish for comparison
6. **Combine with other tools** - Python, Ansible, Docker

---

## 📖 **ADDITIONAL RESOURCES**

### Recommended Learning Path
1. **Start with basics** - Echo, variables, simple scripts
2. **Master control flow** - If statements, loops, functions
3. **Learn text processing** - grep, sed, awk fundamentals
4. **Practice real scenarios** - File management, system monitoring
5. **Advanced topics** - Process control, signal handling

### Common Use Cases for Bash Scripts
- **System administration** - User management, service control
- **File operations** - Backup, cleanup, organization
- **Monitoring** - Log analysis, system health checks
- **Automation** - Deployment, testing, CI/CD pipelines
- **Data processing** - Text manipulation, format conversion

### Best Practices
- **Always use shebang** - `#!/bin/bash`
- **Quote variables** - `"$var"` instead of `$var`
- **Use local variables in functions** - `local var="value"`
- **Add error handling** - Check exit codes with `$?`
- **Comment your code** - Explain complex logic
- **Test thoroughly** - Handle edge cases and invalid input

---

**💡 Pro Tip**: The best way to learn bash is by doing! Start with simple automation tasks and gradually build more complex scripts. Every sysadmin needs good bash skills - you're on the right track!

> **Remember**: Bash scripts are your best friends for system automation. Master them, and you'll save countless hours of manual work.

Happy scripting! 🎉