# Installing Git

## What is Git?

Git is a distributed version control system that tracks changes in your code over time. It allows you to collaborate with others, revert to previous versions, and manage different branches of your project.

## Why Install Git?

- **Version Control** - Track every change in your codebase
- **Collaboration** - Work with teams on the same project
- **Backup** - Your code is stored remotely (e.g., GitHub)
- **Branching** - Experiment with new features safely
- **Industry Standard** - Essential skill for all developers

## Installation Steps

### Windows

1. Visit [git-scm.com](https://git-scm.com)
2. Click "Download for Windows"
3. Run the installer (Git-*.exe)
4. Follow the installation wizard:
   - Accept the license agreement
   - Choose installation location (default is fine)
   - Select components:
     - ✅ Git Bash Here (recommended)
     - ✅ Git GUI Here
   - Choose default editor (VS Code recommended)
   - Adjust PATH (recommend: "Git from command line")
   - Choose SSH executable (OpenSSH)
   - Choose HTTPS transport backend (OpenSSL)
   - Line ending conversions (recommend: "Checkout as-is, commit Unix-style")
5. Click "Install" and wait for completion

### macOS

**Method 1: Using Homebrew (Recommended)**
```bash
# First install Homebrew if not installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Then install Git
brew install git
```

**Method 2: Xcode Command Line Tools**
```bash
xcode-select --install
```

**Method 3: Download Installer**
1. Visit [git-scm.com](https://git-scm.com)
2. Download the macOS installer
3. Run the .dmg file and follow prompts

### Linux (Ubuntu/Debian)

```bash
# Update package list
sudo apt update

# Install Git
sudo apt install git

# Verify installation
git --version
```

### Linux (Fedora/RHEL)

```bash
sudo dnf install git
# or for older versions:
sudo yum install git
```

## Verify Installation

Open your terminal or command prompt and run:

```bash
# Check Git version
git --version
# Should output something like: git version 2.42.0
```

## Initial Git Configuration

After installing Git, configure your identity:

```bash
# Set your username (appears in commits)
git config --global user.name "Your Name"

# Set your email (associated with commits)
git config --global user.email "your.email@example.com"

# Verify configuration
git config --list
```

## Basic Git Commands to Test

```bash
# Create a new directory
mkdir test-git
cd test-git

# Initialize a Git repository
git init

# Create a test file
echo "Hello Git!" > test.txt

# Check status
git status

# Add file to staging
git add test.txt

# Commit the change
git commit -m "Initial commit"

# View commit history
git log
```

## Git Bash (Windows)

Git for Windows includes **Git Bash**, a terminal emulator that provides a Unix-like command line experience on Windows.

- Launch "Git Bash" from Start Menu
- Use familiar Linux commands (ls, cd, mkdir, etc.)
- Great for running shell scripts

## Key Takeaways

- Git is essential for version control
- Download from git-scm.com
- Configure username and email after installation
- Use `git --version` to verify installation
- Git Bash provides Unix-like terminal on Windows

## Troubleshooting

### "git: command not found"

- Ensure Git is installed
- Restart your terminal/command prompt
- Check if Git is in your PATH

### Permission Issues

If you encounter permission errors, you may need to run terminal as administrator or use sudo (Linux/macOS).