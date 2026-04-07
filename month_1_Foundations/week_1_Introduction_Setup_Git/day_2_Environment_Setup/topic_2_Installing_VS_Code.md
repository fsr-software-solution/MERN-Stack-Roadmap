# Installing Visual Studio Code

## What is Visual Studio Code?

Visual Studio Code (VS Code) is a free, open-source code editor developed by Microsoft. It's one of the most popular code editors among developers due to its powerful features, extensibility, and ease of use.

## Why VS Code for MERN Development?

- **Lightweight and fast** - Quick startup and smooth performance
- **IntelliSense** - Smart code completion
- **Built-in terminal** - Run commands without leaving the editor
- **Git integration** - Version control built-in
- **Extensible** - Thousands of extensions for customization
- **Debugging tools** - Powerful debugging capabilities

## Installation Steps

### Windows

1. Visit [code.visualstudio.com](https://code.visualstudio.com)
2. Click "Download for Windows"
3. Run the installer (VSCodeSetup-x64-*.exe)
4. Follow the installation wizard:
   - Accept the license agreement
   - Choose installation location
   - Select additional tasks:
     - ✅ Add "Open with Code" action to file context menu
     - ✅ Add "Open with Code" action to directory context menu
     - ✅ Add to PATH (requires shell restart)
5. Click "Install" and wait for completion

### macOS

1. Visit [code.visualstudio.com](https://code.visualstudio.com)
2. Click "Download for Mac"
3. Open the downloaded .zip file
4. Drag Visual Studio Code to the Applications folder
5. Launch VS Code from Applications

**Optional: Install command line tool**
```bash
# Open VS Code, press Cmd+Shift+P
# Type: "Shell Command: Install 'code' command in PATH"
```

### Linux (Ubuntu/Debian)

```bash
# Method 1: Using apt (recommended)
sudo apt update
sudo apt install software-properties-common apt-transport-https wget
wget -q https://packages.microsoft.com/keys/microsoft.asc | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://packages.microsoft.com/repos/vscode"
sudo apt install code

# Method 2: Download .deb package
wget https://go.microsoft.com/fwlink/?LinkID=760868 -O vscode.deb
sudo apt install ./vscode.deb
```

### Linux (Using Snap)

```bash
sudo snap install --classic code
```

## Verify Installation

Open VS Code and verify it's working:

1. Launch Visual Studio Code
2. You should see the welcome screen
3. Try opening a folder: File → Open Folder

## First Steps in VS Code

### Opening a Project Folder

```bash
# From terminal, navigate to your project and open in VS Code
code .
```

### Basic Interface

| Element | Description |
|---------|-------------|
| Activity Bar | Left sidebar with icons for different views |
| Sidebar | Shows files, search, source control, etc. |
| Editor Area | Main area where you write code |
| Status Bar | Bottom bar showing file info and settings |
| Terminal | Integrated terminal (Ctrl+` to toggle) |

### Essential Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+N` | New file |
| `Ctrl+S` | Save file |
| `Ctrl+P` | Quick open files |
| `Ctrl+Shift+P` | Command palette |
| `Ctrl+`` ` | Toggle terminal |
| `Ctrl+B` | Toggle sidebar |
| `Ctrl+K Ctrl+S` | Keyboard shortcuts reference |

## Key Takeaways

- VS Code is free and cross-platform
- Download from code.visualstudio.com
- Install command line tools for easy access
- Use `code .` to open folders from terminal
- Learn keyboard shortcuts for efficiency