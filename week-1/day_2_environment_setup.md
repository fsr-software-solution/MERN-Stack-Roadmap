# Day 2: Environment Setup

## 🎯 Learning Objectives

By the end of this lesson, you will have:
- Installed all necessary tools for MERN development
- Learned basic terminal commands
- Configured VS Code for optimal development experience
- Set up your development environment

---

## 🛠️ Required Software Installation

### 1. Node.js

**What is Node.js?**
Node.js is a JavaScript runtime that allows you to run JavaScript on your computer outside of a browser. It's essential for MERN development as it powers our backend.

**Installation Steps:**

1. **Download Node.js:**
   - Visit [nodejs.org](https://nodejs.org)
   - Download the **LTS** (Long Term Support) version
   - LTS versions are stable and recommended for production

2. **Install Node.js:**
   - **Windows**: Run the downloaded `.msi` installer
   - **macOS**: Run the downloaded `.pkg` installer
   - **Linux**: Use your package manager:
     ```bash
     # Ubuntu/Debian
     sudo apt update
     sudo apt install nodejs npm
     
     # Or using NodeSource (recommended)
     curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
     sudo apt-get install -y nodejs
     ```

3. **Verify Installation:**
   ```bash
   node --version
   npm --version
   ```
   You should see version numbers (e.g., v18.17.0 and 9.6.7)

### 2. Visual Studio Code

**What is VS Code?**
VS Code is a free, powerful code editor from Microsoft with excellent support for web development.

**Installation Steps:**

1. **Download VS Code:**
   - Visit [code.visualstudio.com](https://code.visualstudio.com)
   - Download the appropriate version for your operating system

2. **Install VS Code:**
   - **Windows**: Run the `.exe` installer
   - **macOS**: Drag the app to your Applications folder
   - **Linux**: Extract the archive and run the code file

3. **Essential VS Code Extensions:**
   Open VS Code, go to Extensions (Ctrl+Shift+X or Cmd+Shift+X) and install:

   - **Prettier - Code formatter** (esbenp.prettier-vscode)
     - Automatically formats your code
     - Maintains consistent code style

   - **Live Server** (ritwickdey.LiveServer)
     - Launches a local development server
     - Auto-reloads when you save files

   - **ESLint** (dbaeumer.vscode-eslint)
     - Finds and fixes JavaScript problems
     - Enforces coding standards

   - **MongoDB for VS Code** (mongodb.mongodb-vscode)
     - Connect to and work with MongoDB databases
     - Browse collections and documents

   - **Thunder Client** (rangav.vscode-thunder-client)
     - Test APIs directly from VS Code
     - Alternative to Postman

   - **GitLens** (eamodio.gitlens)
     - Supercharges Git capabilities
     - See who changed what and why

### 3. Git

**What is Git?**
Git is a version control system that tracks changes in your code. It's essential for collaboration and code management.

**Installation Steps:**

1. **Download Git:**
   - Visit [git-scm.com](https://git-scm.com)
   - Download the appropriate version for your OS

2. **Install Git:**
   - **Windows**: Run the installer, accept default settings
   - **macOS**: Run the installer or use Homebrew: `brew install git`
   - **Linux**: Use your package manager:
     ```bash
     sudo apt install git  # Ubuntu/Debian
     sudo yum install git  # CentOS/RHEL
     ```

3. **Configure Git:**
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your.email@example.com"
   ```

4. **Verify Installation:**
   ```bash
   git --version
   ```

### 4. MongoDB

**What is MongoDB?**
MongoDB is a NoSQL database that stores data in flexible, JSON-like documents.

**Installation Options:**

#### Option 1: Local Installation (Recommended for Learning)

1. **Download MongoDB Community Server:**
   - Visit [mongodb.com/try/download/community](https://www.mongodb.com/try/download/community)
   - Select your operating system and download

2. **Install MongoDB:**
   - **Windows**: Run the `.msi` installer
   - **macOS**: Use Homebrew: `brew tap mongodb/brew && brew install mongodb-community`
   - **Linux**: Follow the official documentation for your distribution

3. **Start MongoDB:**
   - **Windows**: Start MongoDB service from Services
   - **macOS**: `brew services start mongodb-community`
   - **Linux**: `sudo systemctl start mongod`

#### Option 2: MongoDB Atlas (Cloud-based)

1. **Sign up for free:**
   - Visit [cloud.mongodb.com](https://cloud.mongodb.com)
   - Create a free account

2. **Create a cluster:**
   - Choose the free M0 tier
   - Select a cloud provider and region closest to you

3. **Get connection string:**
   - Click "Connect" → "Connect your application"
   - Copy the connection string (you'll need this later)

---

## 💻 Terminal Basics

### Essential Commands

**Navigation:**
```bash
pwd                    # Print Working Directory - shows where you are
cd /path/to/directory  # Change Directory
cd ..                  # Go up one directory
cd ~                   # Go to home directory
cd -                   # Go to previous directory
```

**File Operations:**
```bash
ls                     # List files and directories
ls -la                 # List with details (including hidden files)
mkdir folder-name      # Create new directory
touch filename.txt     # Create new empty file
rm filename.txt        # Remove file
rm -rf folder-name     # Remove folder and all contents (use carefully!)
```

**File Content:**
```bash
cat filename.txt       # Display file content
less filename.txt      # View file content (scrollable)
head filename.txt      # Show first 10 lines
tail filename.txt      # Show last 10 lines
```

**Useful Tips:**
- Use `Tab` to autocomplete file and directory names
- Use `↑` and `↓` arrows to navigate command history
- Use `Ctrl+C` to cancel a running command
- Use `Ctrl+L` to clear the screen

---

## ⚙️ VS Code Configuration

### Recommended Settings

Create a settings file at `~/.vscode/settings.json`:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "emmet.includeLanguages": {
    "javascript": "javascriptreact"
  },
  "files.associations": {
    "*.js": "javascriptreact"
  },
  "terminal.integrated.shell.osx": "/bin/zsh",
  "terminal.integrated.shell.linux": "/bin/bash"
}
```

### Useful VS Code Shortcuts

- `Ctrl+P` (or `Cmd+P`): Quick file search
- `Ctrl+Shift+P` (or `Cmd+Shift+P`): Command palette
- `Ctrl+` (backtick): Toggle terminal
- `Ctrl+Shift+E` (or `Cmd+Shift+E`): Toggle file explorer
- `Ctrl+,` (or `Cmd+,`): Open settings
- `F12`: Go to definition
- `Shift+F12`: Find all references

---

## 🧪 Test Your Setup

### Create a Test Project

Let's verify everything is working by creating a simple test project:

1. **Create project directory:**
   ```bash
   mkdir mern-test
   cd mern-test
   ```

2. **Initialize Node.js project:**
   ```bash
   npm init -y
   ```

3. **Create a simple server:**
   ```bash
   touch server.js
   ```

4. **Open in VS Code:**
   ```bash
   code .
   ```

5. **Add this code to `server.js`:**
   ```javascript
   const express = require('express');
   const app = express();
   const port = 3000;

   app.get('/', (req, res) => {
     res.send('Hello MERN Stack!');
   });

   app.listen(port, () => {
     console.log(`Server running at http://localhost:${port}`);
   });
   ```

6. **Install Express:**
   ```bash
   npm install express
   ```

7. **Run the server:**
   ```bash
   node server.js
   ```

8. **Test it:**
   - Open your browser and go to `http://localhost:3000`
   - You should see "Hello MERN Stack!"
   - Press `Ctrl+C` to stop the server

---

## 🔧 Common Setup Issues & Solutions

### Node.js Issues
- **"node command not found"**: Restart your terminal or computer after installation
- **Permission errors**: Try using `nvm` (Node Version Manager) instead

### Git Issues
- **"git command not found"**: Ensure Git is in your system's PATH
- **SSH key issues**: Generate a new SSH key for GitHub

### MongoDB Issues
- **"Connection refused"**: Make sure MongoDB service is running
- **Port 27017 already in use**: Another MongoDB instance might be running

### VS Code Issues
- **Extensions not working**: Restart VS Code
- **Terminal not working**: Check your shell configuration

---

## 📚 Next Steps

Now that your environment is set up:
1. Practice the terminal commands
2. Explore VS Code and its extensions
3. Create a few test files and folders
4. Familiarize yourself with the command line
5. Tomorrow we'll dive into Git basics!

---

## ✅ Daily Checklist

- [ ] I have successfully installed Node.js and verified the version
- [ ] I have installed Visual Studio Code and essential extensions
- [ ] I have installed Git and configured my user information
- [ ] I have installed MongoDB (local or Atlas)
- [ ] I can navigate directories using terminal commands
- [ ] I can create, edit, and delete files from the terminal
- [ ] I have created and tested a simple Node.js server
- [ ] I understand the purpose of each development tool
- [ ] My development environment is ready for MERN development
