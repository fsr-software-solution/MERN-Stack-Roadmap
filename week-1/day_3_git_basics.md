# Day 3: Git Basics

## 🎯 Learning Objectives

By the end of this lesson, you will understand:
- What version control is and why it's essential
- How to create and manage a Git repository
- Basic Git commands for tracking changes
- How to commit changes and view project history

---

## 🔄 What is Version Control?

### The Problem Version Control Solves

Imagine you're working on a project and:
- You want to try a new feature but don't want to break the current version
- You accidentally delete important code and need to get it back
- You're working with others and need to merge your changes
- You want to see who changed what and when

**Version control** is the solution to all these problems!

### What is Git?

**Git** is a distributed version control system that:
- Tracks changes in your code over time
- Allows multiple people to work on the same project
- Helps you collaborate without overwriting each other's work
- Provides a complete history of your project

### Key Git Concepts

- **Repository (Repo)**: A project's folder with Git tracking
- **Commit**: A snapshot of your project at a specific time
- **Branch**: A separate version of your project for experimentation
- **Clone**: A copy of a remote repository on your local machine
- **Push/Pull**: Sharing changes between local and remote repositories

---

## 🌐 Creating a GitHub Account

### Why GitHub?

**GitHub** is a platform that hosts Git repositories and provides:
- Cloud storage for your code
- Collaboration tools
- A portfolio of your work
- Integration with development tools

### Creating Your Account

1. **Sign Up:**
   - Visit [github.com](https://github.com)
   - Click "Sign up"
   - Choose a username (this will be your professional identity!)
   - Use your professional email address

2. **Verify Your Email:**
   - Check your email for a verification link
   - Click the link to verify your account

3. **Set Up Your Profile:**
   - Add a profile picture
   - Write a short bio
   - Add your location and website (if you have one)

4. **Choose Your Plan:**
   - Start with the **Free** plan
   - You can upgrade later if needed

### GitHub Security

**Set up Two-Factor Authentication (2FA):**
1. Go to Settings → Security
2. Click "Enable two-factor authentication"
3. Choose an authentication method (app or SMS)
4. Follow the setup instructions

---

## 📁 Creating Your First Git Repository

### Initialize a Repository

Let's create a new project and initialize Git:

1. **Create a project directory:**
   ```bash
   mkdir my-first-git-project
   cd my-first-git-project
   ```

2. **Initialize Git:**
   ```bash
   git init
   ```
   You'll see: `Initialized empty Git repository in /path/to/my-first-git-project/.git/`

3. **Check the status:**
   ```bash
   git status
   ```
   This shows you're on the `main` branch with no commits yet.

### Understanding the Git Workflow

Git has three main areas:

1. **Working Directory**: Where you edit your files
2. **Staging Area**: Where you prepare changes for commit
3. **Repository**: Where Git permanently stores your commits

```
Working Directory → git add → Staging Area → git commit → Repository
```

---

## 🛠️ Essential Git Commands

### 1. `git status` - Check Repository Status

Shows the current state of your repository:
- Which files are modified
- Which files are staged for commit
- Which files are not being tracked

```bash
git status
```

### 2. `git add` - Stage Changes

Moves files from working directory to staging area:

```bash
# Add a specific file
git add filename.txt

# Add multiple files
git add file1.txt file2.txt

# Add all files in current directory
git add .

# Add all files recursively
git add -A
```

### 3. `git commit` - Save Changes

Creates a permanent snapshot of your staged changes:

```bash
# Commit with a message
git commit -m "Your descriptive commit message here"

# Open editor to write longer message
git commit
```

**Good Commit Messages:**
- Start with a verb (Add, Fix, Update, Remove)
- Be descriptive but concise
- Use present tense ("Add feature" not "Added feature")
- Examples:
  - "Add user authentication feature"
  - "Fix responsive design bug on mobile"
  - "Update README with installation instructions"

### 4. `git log` - View Commit History

Shows all commits in the repository:

```bash
# Basic log
git log

# Compact view
git log --oneline

# Show file changes
git log --stat

# Show specific number of commits
git log -3

# Graph view with branches
git log --graph --oneline --all
```

---

## 🎯 Practical Exercise

Let's practice Git with a real project:

### Step 1: Create a Project

```bash
mkdir todo-app
cd todo-app
git init
```

### Step 2: Create Your First File

```bash
touch index.html
```

Add this content to `index.html`:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Todo App</title>
</head>
<body>
    <h1>My Todo App</h1>
    <p>Welcome to my todo application!</p>
</body>
</html>
```

### Step 3: Track and Commit Changes

```bash
# Check status (should show untracked file)
git status

# Add the file to staging
git add index.html

# Commit the changes
git commit -m "Add initial HTML structure"
```

### Step 4: Make More Changes

Create a CSS file:
```bash
touch style.css
```

Add this content to `style.css`:
```css
body {
    font-family: Arial, sans-serif;
    max-width: 800px;
    margin: 0 auto;
    padding: 20px;
}

h1 {
    color: #333;
    text-align: center;
}
```

Update `index.html` to include the CSS:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Todo App</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>My Todo App</h1>
    <p>Welcome to my todo application!</p>
</body>
</html>
```

### Step 5: Commit the New Changes

```bash
# Check status (should show modified and new files)
git status

# Add all changes
git add .

# Commit with descriptive message
git commit -m "Add CSS styling and link stylesheet"
```

### Step 6: View Your History

```bash
# See all your commits
git log --oneline
```

You should see something like:
```
2a3b4c5 Add CSS styling and link stylesheet
1d2e3f4 Add initial HTML structure
```

---

## 🔍 Advanced Git Commands

### `git diff` - View Changes

Shows differences between working directory and staging area:

```bash
# Show unstaged changes
git diff

# Show staged changes
git diff --staged

# Show changes between commits
git diff HEAD~1 HEAD
```

### `git rm` - Remove Files

Remove files from Git tracking:

```bash
# Remove file and delete from disk
git rm filename.txt

# Remove from Git but keep on disk
git rm --cached filename.txt
```

### `git mv` - Move/Rename Files

Rename or move files:

```bash
git mv oldname.txt newname.txt
```

### `git restore` - Restore Files

Restore files to previous state:

```bash
# Restore file to last committed version
git restore filename.txt

# Restore all files
git restore .

# Restore staged file
git restore --staged filename.txt
```

---

## 🚨 Common Git Problems & Solutions

### Problem: "Nothing to commit, working tree clean"

**Cause**: All changes are already committed

**Solution**: Make some changes to your files before trying to commit

### Problem: "Changes not staged for commit"

**Cause**: You've made changes but haven't added them to staging area

**Solution**: Use `git add .` to stage all changes

### Problem: Accidentally committed wrong files

**Solution**: 
```bash
# Remove last commit but keep changes
git reset --soft HEAD~1

# Remove last commit and changes
git reset --hard HEAD~1
```

### Problem: Want to change last commit message

**Solution**:
```bash
git commit --amend -m "New commit message"
```

---

## 📚 Best Practices

### Commit Often, Commit Small
- Make frequent, small commits
- Each commit should represent one logical change
- Don't wait until the end of the day to commit

### Write Good Commit Messages
- Be descriptive and clear
- Use consistent formatting
- Include why you made the change, not just what

### Don't Commit Sensitive Data
- Never commit API keys, passwords, or secrets
- Use environment variables for sensitive information
- Add sensitive files to `.gitignore`

### Review Before Committing
- Always check `git status` before committing
- Review your changes with `git diff`
- Make sure you're only committing what you intend to

---

## 🎯 Summary

Today you learned:
- What version control is and why Git is essential
- How to create a GitHub account
- Basic Git commands: `init`, `add`, `commit`, `status`, `log`
- How to track changes in your projects
- Best practices for using Git effectively

Git is a fundamental skill for any developer. Practice these commands regularly until they become second nature!

---

## ✅ Daily Checklist

- [ ] I have created a GitHub account with a professional username
- [ ] I understand what version control is and why it's important
- [ ] I can initialize a Git repository using `git init`
- [ ] I can check repository status using `git status`
- [ ] I can stage files using `git add`
- [ ] I can commit changes using `git commit`
- [ ] I can view commit history using `git log`
- [ ] I have created a practice project and made multiple commits
- [ ] I understand the Git workflow (working directory → staging → repository)
- [ ] I can write descriptive commit messages
- [ ] I'm ready to learn about GitHub collaboration tomorrow!
