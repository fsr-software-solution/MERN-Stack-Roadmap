# Pushing to GitHub

## Overview

Pushing to GitHub means uploading your local Git repository commits to a remote repository on GitHub. This makes your code accessible online and enables collaboration.

## Prerequisites

- Git installed and configured
- GitHub account created
- Local Git repository with at least one commit

## Step-by-Step Guide

### Step 1: Create Repository on GitHub

1. Log in to [github.com](https://github.com)
2. Click the "+" icon in the top right
3. Select "New repository"
4. Enter repository name (e.g., "my-first-project")
5. Add optional description
6. Choose visibility:
   - **Public** - Anyone can see (good for portfolio)
   - **Private** - Only you can see
7. **Do NOT** initialize with README (we already have local files)
8. Click "Create repository"

### Step 2: Connect Local Repository to GitHub

```bash
# Navigate to your project directory
cd path/to/your/project

# Check current remotes (should be empty for new repos)
git remote -v

# Add GitHub repository as remote
git remote add origin https://github.com/yourusername/my-first-project.git

# Verify remote was added
git remote -v
# Should show:
# origin  https://github.com/yourusername/my-first-project.git (fetch)
# origin  https://github.com/yourusername/my-first-project.git (push)
```

### Step 3: Push to GitHub

```bash
# Check current branch name
git branch
# Should show: * main (or master)

# Push to GitHub
git push -u origin main

# Or if your branch is named 'master':
git push -u origin master
```

The `-u` flag sets the upstream tracking, so future pushes can use just `git push`.

### Step 4: Verify on GitHub

1. Refresh your GitHub repository page
2. You should see your files and commit history

## Common Scenarios

### First Time Push (with authentication)

When pushing for the first time, you'll be asked to authenticate:

**Option 1: HTTPS with Personal Access Token (Recommended)**

GitHub no longer accepts account passwords for Git operations. Use a Personal Access Token:

1. Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click "Generate new token" → "Generate new token (classic)"
3. Give it a name and select scopes (check `repo`)
4. Click "Generate token"
5. **Copy the token immediately** - you won't see it again
6. Use token as password when pushing

```bash
# When prompted for password, paste your token
Username: yourusername
Password: <paste your token>
```

**Option 2: SSH (More Secure, No Password Needed)**

Set up SSH keys for password-less authentication:

```bash
# Generate SSH key (if you haven't already)
ssh-keygen -t ed25519 -C "your.email@example.com"

# Copy the public key
cat ~/.ssh/id_ed25519.pub

# Add to GitHub: Settings → SSH and GPG keys → New SSH key
# Paste your public key and save

# Change remote URL to SSH
git remote set-url origin git@github.com:yourusername/my-first-project.git

# Now push without password
git push -u origin main
```

## Troubleshooting

### Error: "remote: Repository not found"

- Check repository URL is correct
- Ensure you have access to the repository
- Verify username in URL matches your GitHub username

### Error: "failed to push some refs"

```bash
# This often happens when remote has commits you don't have locally
# Pull first, then push
git pull origin main
git push origin main
```

### Error: "permission denied"

- Check your authentication is set up correctly
- For HTTPS, ensure you're using a Personal Access Token
- For SSH, ensure your SSH key is added to GitHub

### Branch name mismatch

If GitHub default branch is `master` but your local is `main`:

```bash
# Rename local branch
git branch -M main

# Push
git push -u origin main
```

## Updating Your Repository

After the initial push, use these commands to update:

```bash
# Check what changed
git status

# Stage changes
git add .

# Commit changes
git commit -m "Description of changes"

# Push to GitHub
git push
```

## Best Practices

1. **Commit frequently** - Small, focused commits
2. **Write meaningful commit messages** - Explain what and why
3. **Push regularly** - Don't wait too long between pushes
4. **Pull before pushing** - Get latest changes first
5. **Use branches** - Work on features in separate branches

## Key Takeaways

- `git remote add origin <url>` - Connect local to GitHub
- `git push -u origin main` - Push and set upstream
- Use Personal Access Tokens or SSH for authentication
- Always pull before pushing to avoid conflicts
- Push regularly to keep your GitHub up to date