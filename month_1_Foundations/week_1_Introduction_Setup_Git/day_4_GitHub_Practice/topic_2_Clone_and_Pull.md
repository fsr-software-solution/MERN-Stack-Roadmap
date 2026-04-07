# Clone and Pull

## Overview

Cloning and pulling are fundamental Git operations for working with remote repositories. 

- **Clone** - Create a local copy of a remote repository
- **Pull** - Download and merge changes from remote to local

## Cloning a Repository

### What is Cloning?

Cloning creates a complete copy of a repository, including all files, branches, and commit history.

### How to Clone

```bash
# Basic clone
git clone <repository-url>

# Example
git clone https://github.com/username/project-name.git
```

### Clone into Specific Directory

```bash
# Clone into a folder with a specific name
git clone <repository-url> custom-folder-name

# Example
git clone https://github.com/username/project.git my-project
```

### Clone a Specific Branch

```bash
# Clone only a specific branch
git clone -b branch-name <repository-url>

# Example
git clone -b develop https://github.com/username/project.git
```

### Clone with SSH

```bash
# Using SSH URL (requires SSH key setup)
git clone git@github.com:username/project.git
```

### What Happens When You Clone

```
1. Creates new directory with repository name
2. Initializes .git folder (hidden)
3. Checks out default branch (usually main)
4. Sets up remote 'origin' pointing to source
5. Downloads all files and history
```

### Verify Clone

```bash
# Enter cloned directory
cd project-name

# Check remote
git remote -v
# Should show origin pointing to GitHub

# Check branches
git branch -a
# Shows local and remote branches

# Check status
git status
# Should show "On branch main, nothing to commit"
```

## Pulling Changes

### What is Pulling?

Pulling downloads changes from a remote repository and merges them into your local branch.

```
git pull = git fetch + git merge
```

### Basic Pull

```bash
# Pull changes from origin/main into current branch
git pull origin main
```

### Pull with Rebase

Instead of merging, rebase your local changes on top of remote:

```bash
# Pull and rebase
git pull --rebase origin main
```

### When to Pull

- **Before starting work** - Get latest changes
- **Before pushing** - Avoid conflicts
- **When collaborating** - Stay in sync with team

## Common Workflows

### Starting Work on a Cloned Repository

```bash
# 1. Clone the repository
git clone https://github.com/username/project.git

# 2. Enter directory
cd project

# 3. Create feature branch
git checkout -b feature/new-feature

# 4. Make changes...

# 5. Commit changes
git add .
git commit -m "Add new feature"

# 6. Pull latest changes (in case others pushed)
git pull origin main

# 7. Push your branch
git push -u origin feature/new-feature
```

### Keeping Fork Up to Date

If you forked a repository and want to sync with original:

```bash
# Add upstream remote
git remote add upstream https://github.com/original-owner/repo.git

# Fetch upstream changes
git fetch upstream

# Checkout your main branch
git checkout main

# Merge upstream changes
git merge upstream/main

# Push to your fork
git push origin main
```

## Handling Merge Conflicts

### What Causes Conflicts?

Conflicts occur when:
- Two people edit the same line differently
- Someone deletes a file you're editing
- Branch histories have diverged

### Resolving Conflicts

```bash
# 1. Pull changes
git pull origin main

# 2. Git will show conflicting files
# CONFLICT (content): Merge conflict in filename.js

# 3. Open conflicting file in editor
code filename.js

# 4. Look for conflict markers
<<<<<<< HEAD
Your changes
=======
Their changes
>>>>>>> branch-name

# 5. Edit to resolve (keep what you want)
Keep your changes or their changes or both

# 6. Mark as resolved
git add filename.js

# 7. Commit the merge
git commit -m "Resolve merge conflict"
```

## Useful Commands Summary

| Command | Purpose |
|---------|---------|
| `git clone <url>` | Copy remote repository locally |
| `git pull` | Download and merge remote changes |
| `git pull --rebase` | Download and rebase on remote |
| `git fetch` | Download without merging |
| `git remote -v` | Show remote URLs |
| `git branch -a` | List all branches |

## Best Practices

1. **Pull before you start working** - Start with latest code
2. **Pull before you push** - Avoid rejected pushes
3. **Commit before pulling** - Save your work first
4. **Use feature branches** - Don't work directly on main
5. **Resolve conflicts promptly** - Don't let them pile up

## Troubleshooting

### "fatal: repository not found"

- Check URL is correct
- Ensure you have access permissions
- Verify repository exists

### "error: failed to push some refs"

```bash
# Usually means remote has changes you don't have
git pull origin main
git push origin main
```

### "merge conflict"

- Open conflicting files
- Look for `<<<<<<<`, `=======`, `>>>>>>>` markers
- Edit to resolve
- `git add` resolved files
- `git commit` to complete merge

## Key Takeaways

- `git clone` - Download entire repository
- `git pull` - Update local with remote changes
- Always pull before pushing
- Resolve conflicts by editing marked sections
- Use branches to avoid conflicts
- Practice makes perfect