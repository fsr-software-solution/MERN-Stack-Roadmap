# GitHub Account Setup

## What is GitHub?

GitHub is a web-based platform for version control and collaboration. It hosts Git repositories and provides tools for project management, code review, and team collaboration.

## Why Use GitHub?

- **Host your code** - Store repositories in the cloud
- **Collaboration** - Work with others on projects
- **Portfolio** - Showcase your work to employers
- **Open source** - Contribute to community projects
- **Backup** - Your code is safely stored online
- **CI/CD** - Automate testing and deployment

## Creating a GitHub Account

### Step 1: Sign Up

1. Visit [github.com](https://github.com)
2. Click "Sign up" button
3. Enter your email address
4. Create a password
5. Enter a username (this will be your GitHub identity)
6. Solve the puzzle to verify you're human
7. Click "Create account"

### Step 2: Verify Email

1. Check your email inbox
2. Click the verification link from GitHub
3. You'll be redirected back to GitHub

### Step 3: Complete Profile

1. Add a profile picture
2. Add your name and bio
3. Optionally connect with colleagues
4. Choose your plan (Free is perfect for learning)

## GitHub Profile Setup

### Essential Profile Elements

1. **Profile Photo** - Professional or recognizable image
2. **Bio** - Brief description of who you are
3. **Location** - Your city/country
4. **Company/School** - Where you work/study
5. **Links** - Personal website, LinkedIn, etc.

### Profile README

GitHub allows you to create a special README that appears on your profile:

1. Create a repository with the same name as your username
2. Add a README.md file
3. Customize with your skills, projects, and contact info

Example:
```markdown
# Hi, I'm [Your Name]! 👋

## I'm a Full Stack Developer

- 🔭 I'm working on MERN stack applications
- 🌱 I'm learning React and Node.js
- 📫 How to reach me: email@example.com
- ⚡ Fun fact: I love coding!

## Skills

- **Frontend:** HTML, CSS, JavaScript, React
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Tools:** Git, GitHub, VS Code

## Projects

- [Project 1](link)
- [Project 2](link)
```

## GitHub Desktop vs Web vs CLI

### GitHub Website

- Manage repositories
- View code and history
- Create issues and pull requests
- Collaborate with teams

### GitHub Desktop

A graphical application for managing Git repositories.

**Installation:**
1. Visit [desktop.github.com](https://desktop.github.com)
2. Download for your OS
3. Install and sign in with GitHub account

**Benefits:**
- Visual interface
- Easy for beginners
- No command line needed

### Git Command Line

- Full control over Git
- Works on all platforms
- Essential for advanced workflows

## Creating Your First Repository

### On GitHub Website

1. Click the "+" icon in top right
2. Select "New repository"
3. Enter repository name
4. Add description (optional)
5. Choose visibility:
   - **Public** - Anyone can see
   - **Private** - Only you can see
6. Initialize with README (recommended)
7. Click "Create repository"

### From Local Computer

```bash
# Navigate to your project
cd my-project

# Initialize Git (if not already)
git init

# Create initial commit
echo "# My Project" > README.md
git add README.md
git commit -m "Initial commit"

# Connect to GitHub repository
git remote add origin https://github.com/username/repo-name.git

# Push to GitHub
git push -u origin main
```

## Understanding Repository Structure

```
Repository
├── Code files
├── README.md (documentation)
├── .gitignore (files to ignore)
├── LICENSE (usage terms)
├── Issues (bugs and features)
├── Pull Requests (proposed changes)
├── Actions (CI/CD workflows)
└── Settings (repository configuration)
```

## Key GitHub Features

### Issues

Track bugs, feature requests, and tasks.

- Create issues with descriptions
- Assign to team members
- Add labels for categorization
- Link to pull requests

### Pull Requests (PR)

Propose and review changes before merging.

1. Create a branch
2. Make changes
3. Open a pull request
4. Request reviews
5. Discuss and iterate
6. Merge when approved

### Branches

Work on features independently.

- Default branch: `main` (or `master`)
- Create feature branches
- Merge when complete

### Releases

Mark specific points in history as important.

- Version your software
- Add release notes
- Distribute binaries

## GitHub Security

### Two-Factor Authentication (2FA)

Enable 2FA for account security:

1. Go to Settings → Password and authentication
2. Enable two-factor authentication
3. Choose method: SMS or authenticator app
4. Save backup codes

### SSH Keys

Secure connection to GitHub without entering password:

```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "your.email@example.com"

# Start SSH agent
eval "$(ssh-agent -s)"

# Add key to agent
ssh-add ~/.ssh/id_ed25519

# Copy public key
cat ~/.ssh/id_ed25519.pub

# Add to GitHub: Settings → SSH and GPG keys → New SSH key
```

## GitHub for Students

GitHub offers free benefits for students:

- **GitHub Student Developer Pack** - Free tools and services
- **GitHub Education** - Learning resources
- **Private repositories** - Free for individuals

Apply at: [education.github.com](https://education.github.com)

## Best Practices

1. **Use meaningful repository names** - Clear and descriptive
2. **Write good README files** - Explain your project
3. **Commit frequently** - Small, focused commits
4. **Write clear commit messages** - Explain what and why
5. **Use branches** - Never work directly on main
6. **Review code** - Use pull requests
7. **Keep repositories organized** - Clean structure

## Key Takeaways

- GitHub is essential for modern development
- Create account at github.com
- Build your profile and showcase projects
- Use repositories to store and share code
- Learn to use issues and pull requests
- Enable security features (2FA, SSH)
- Contribute to open source projects