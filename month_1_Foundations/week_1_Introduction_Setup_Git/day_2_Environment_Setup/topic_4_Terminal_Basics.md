# Terminal Basics

## What is the Terminal?

The terminal (also called command line, shell, or console) is a text-based interface for interacting with your computer's operating system. It allows you to execute commands, run programs, and automate tasks.

## Why Learn Terminal Commands?

- **Efficiency** - Perform tasks faster than using GUI
- **Automation** - Script repetitive tasks
- **Development** - Essential for using Git, Node.js, and many dev tools
- **Server Management** - Most servers are managed via command line
- **Troubleshooting** - Diagnose and fix issues

## Opening the Terminal

| OS | How to Open |
|----|-------------|
| **Windows** | Git Bash, Command Prompt, or PowerShell |
| **macOS** | Terminal app (Cmd+Space, type "Terminal") |
| **Linux** | Ctrl+Alt+T or search for "Terminal" |

## Essential Commands

### Navigation

```bash
# Print working directory (show current location)
pwd

# List files and directories
ls

# List with details (permissions, size, date)
ls -la

# Change directory
cd foldername

# Go to parent directory
cd ..

# Go to home directory
cd ~

# Go to previous directory
cd -
```

### File and Directory Operations

```bash
# Create a new directory
mkdir directoryname

# Create an empty file
touch filename.txt

# Copy a file
cp source.txt destination.txt

# Copy a directory
cp -r sourcedir destinationdir

# Move/rename a file
mv oldname.txt newname.txt

# Move to different directory
mv file.txt /path/to/directory/

# Remove a file
rm filename.txt

# Remove a directory and its contents
rm -r directoryname

# Remove directory forcefully (be careful!)
rm -rf directoryname
```

### Viewing File Contents

```bash
# Display file contents
cat filename.txt

# View first 10 lines
head filename.txt

# View last 10 lines
tail filename.txt

# View file with pagination (press q to exit)
less filename.txt
```

### Running Programs

```bash
# Run a Node.js file
node filename.js

# Run a Python script
python filename.py

# Check versions
node -v
npm -v
git --version
```

## Useful Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Tab` | Auto-complete file/folder names |
| `Ctrl+C` | Cancel current command |
| `Ctrl+L` | Clear screen |
| `Ctrl+A` | Move to beginning of line |
| `Ctrl+E` | Move to end of line |
| `Ctrl+U` | Clear line before cursor |
| `Ctrl+K` | Clear line after cursor |
| `Up Arrow` | Previous command in history |
| `Down Arrow` | Next command in history |
| `Ctrl+R` | Search command history |

## Path Types

### Absolute Path
Full path from root directory:
```bash
cd /home/username/projects/myapp
```

### Relative Path
Path relative to current directory:
```bash
cd ./src/components
cd ../..
```

## Practical Examples

### Creating a Project Structure

```bash
# Create project directory
mkdir my-mern-project
cd my-mern-project

# Create subdirectories
mkdir src
mkdir src/components
mkdir src/pages
mkdir public

# Create files
touch src/index.js
touch src/App.js
touch package.json
touch README.md

# View structure
ls -R
```

### Working with Files

```bash
# Create a file with content
echo "Hello World" > greeting.txt

# Append to a file
echo "Second line" >> greeting.txt

# View content
cat greeting.txt

# Copy to backup
cp greeting.txt greeting.txt.bak

# Rename
mv greeting.txt.bak backup.txt

# Delete
rm backup.txt
```

## Tips for Beginners

1. **Use Tab Completion** - Press Tab to auto-complete names
2. **Be Careful with `rm -rf`** - It permanently deletes files
3. **Use `ls` frequently** - Know where you are
4. **Learn to navigate** - Master `cd`, `pwd`, and `ls`
5. **Practice regularly** - Use terminal for daily tasks

## Common Errors

| Error | Meaning | Solution |
|-------|---------|----------|
| `command not found` | Command doesn't exist or not in PATH | Check spelling, install the tool |
| `permission denied` | No permission to access | Use `sudo` (Linux/Mac) or run as admin |
| `no such file or directory` | File/folder doesn't exist | Check path, use `ls` to verify |
| `directory not empty` | Can't remove non-empty folder | Use `rm -rf` (carefully!) |

## Key Takeaways

- Terminal is essential for development
- Learn basic navigation: `cd`, `ls`, `pwd`
- Master file operations: `mkdir`, `touch`, `rm`, `cp`, `mv`
- Use Tab for auto-completion
- Practice regularly to build confidence