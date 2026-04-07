# Git Commands

## Essential Git Commands

### Initialization

```bash
# Initialize a new Git repository in current directory
git init

# Clone an existing repository
git clone <repository-url>

# Clone into a specific directory
git clone <repository-url> directory-name
```

### Basic Workflow

```bash
# Check status of working directory
git status

# View commit history
git log

# View compact commit history
git log --oneline

# View detailed commit history with changes
git log -p

# View last N commits
git log -n 5
```

### Staging Changes

```bash
# Add specific file to staging area
git add filename.txt

# Add all changes in current directory
git add .

# Add all changes including deleted files
git add -A

# Add all files with specific extension
git add *.js

# View staged changes
git diff --staged

# Unstage a file
git reset filename.txt

# Unstage all files
git reset
```

### Committing Changes

```bash
# Commit staged changes with message
git commit -m "Your commit message"

# Commit all changes (staging + committing)
git commit -am "Your commit message"

# Amend last commit (change message or add files)
git commit --amend -m "New commit message"

# Commit without amending (opens editor)
git commit
```

### Viewing Changes

```bash
# Show changes between working directory and last commit
git diff

# Show changes in staging area
git diff --staged

# Show changes for specific file
git diff filename.txt

# Show who changed what in a file
git blame filename.txt
```

### Branching

```bash
# List all branches
git branch

# List all branches including remote
git branch -a

# Create new branch
git branch branch-name

# Switch to branch
git checkout branch-name

# Create and switch to new branch
git checkout -b branch-name

# Newer syntax for switching branches
git switch branch-name

# Create and switch to new branch (newer syntax)
git switch -c branch-name

# Merge branch into current branch
git merge branch-name

# Delete local branch
git branch -d branch-name

# Force delete branch (even if not merged)
git branch -D branch-name
```

### Remote Operations

```bash
# List remote repositories
git remote

# List remotes with URLs
git remote -v

# Add remote repository
git remote add origin <url>

# Remove remote
git remote remove origin

# Fetch changes from remote (don't merge)
git fetch origin

# Pull changes and merge with current branch
git pull origin branch-name

# Push changes to remote
git push origin branch-name

# Push and set upstream (first time)
git push -u origin main

# Force push (be careful!)
git push --force origin branch-name

# Delete remote branch
git push origin --delete branch-name
```

### Undoing Changes

```bash
# Discard changes in working directory
git checkout -- filename.txt

# Discard all changes in working directory
git checkout .

# Unstage file but keep changes
git reset filename.txt

# Reset to previous commit (keeps changes)
git reset HEAD~1

# Reset to previous commit (discards changes)
git reset --hard HEAD~1

# Revert a specific commit (creates new commit)
git revert commit-hash
```

### Tags

```bash
# List tags
git tag

# Create tag for current commit
git tag v1.0.0

# Create tag for specific commit
git tag v1.0.0 commit-hash

# Push tags to remote
git push origin --tags

# Delete local tag
git tag -d v1.0.0

# Delete remote tag
git push origin --delete v1.0.0
```

### Stashing

```bash
# Save changes without committing
git stash

# Save with message
git stash save "message"

# List stashes
git stash list

# Apply stash (keep in list)
git stash apply

# Apply and remove stash
git stash pop

# Drop specific stash
git stash drop stash@{0}

# Clear all stashes
git stash clear
```

## Git Configuration

```bash
# Set user name
git config --global user.name "Your Name"

# Set user email
git config --global user.email "your.email@example.com"

# View all configuration
git config --list

# Set default branch name
git config --global init.defaultBranch main

# Set default editor
git config --global core.editor "code --wait"
```

## Best Practices

### Commit Messages

- Use clear, descriptive messages
- Start with capital letter
- Use imperative mood ("Add feature" not "Added feature")
- Keep first line under 50 characters
- Add details in body if needed

```bash
# Good commit message
git commit -m "Add user authentication feature

- Implement JWT token generation
- Add login and register endpoints
- Update user model with password hashing"
```

### .gitignore

Create a `.gitignore` file to exclude files from version control:

```bash
# Dependencies
node_modules/

# Environment variables
.env

# Build output
dist/
build/

# OS files
.DS_Store
Thumbs.db

# IDE files
.vscode/
.idea/

# Log files
*.log

# Coverage reports
coverage/
```

## Common Workflows

### Starting a New Project

```bash
# Create project directory
mkdir my-project
cd my-project

# Initialize Git
git init

# Create .gitignore
echo "node_modules/" > .gitignore
echo ".env" >> .gitignore

# Create initial files
touch README.md

# First commit
git add .
git commit -m "Initial commit"

# Connect to remote (GitHub, GitLab, etc.)
git remote add origin https://github.com/username/my-project.git

# Push to remote
git push -u origin main
```

### Daily Workflow

```bash
# Start of day - get latest changes
git pull origin main

# Create feature branch
git checkout -b feature/new-feature

# Work on feature...

# Stage and commit changes
git add .
git commit -m "Implement new feature"

# Push feature branch
git push origin feature/new-feature

# After merge, switch back to main
git checkout main
git pull origin main
git branch -d feature/new-feature
```

## Key Takeaways

- `git init` - Initialize repository
- `git add` - Stage changes
- `git commit` - Save changes
- `git push` - Upload to remote
- `git pull` - Download from remote
- `git branch` - Manage branches
- `git merge` - Combine branches
- `git status` - Check repository state
- Practice makes perfect - use Git daily