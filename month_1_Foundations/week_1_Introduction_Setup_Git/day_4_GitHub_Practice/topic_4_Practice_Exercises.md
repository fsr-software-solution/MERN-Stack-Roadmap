# Practice Exercises

## Overview

Practice is essential for mastering Git and GitHub. These exercises will help you apply what you've learned and build confidence with version control workflows.

## Exercise 1: Create Your First Repository

### Objective
Create a GitHub account and your first repository.

### Steps

1. Go to [github.com](https://github.com) and sign up
2. Verify your email address
3. Create a new repository named "my-first-repo"
4. Make it public
5. Initialize with a README

### Success Criteria
- Repository created on GitHub
- README.md file visible on repository page

---

## Exercise 2: Initialize a Local Repository

### Objective
Set up a local Git repository and make your first commit.

### Steps

```bash
# 1. Create a project directory
mkdir my-mern-project
cd my-mern-project

# 2. Initialize Git
git init

# 3. Create a README file
echo "# My MERN Project" > README.md

# 4. Check status
git status

# 5. Add file to staging
git add README.md

# 6. Commit
git commit -m "Add README file"

# 7. View commit history
git log
```

### Success Criteria
- `.git` folder created
- Commit history shows your first commit

---

## Exercise 3: Connect Local to GitHub

### Objective
Push your local repository to GitHub.

### Steps

```bash
# 1. Add remote repository
git remote add origin https://github.com/yourusername/my-mern-project.git

# 2. Push to GitHub
git push -u origin main

# 3. Verify on GitHub
# Refresh your repository page on GitHub
```

### Success Criteria
- Local repository connected to GitHub
- Files visible on GitHub

---

## Exercise 4: Make Multiple Commits

### Objective
Practice the add-commit-push workflow.

### Steps

```bash
# 1. Create a new file
echo "console.log('Hello World');" > index.js

# 2. Stage and commit
git add index.js
git commit -m "Add index.js file"

# 3. Push
git push

# 4. Create another file
echo "module.exports = {};" > package.json

# 5. Stage, commit, and push
git add .
git commit -m "Add package.json"
git push

# 6. Check GitHub to see updates
```

### Success Criteria
- Multiple commits in history
- All files pushed to GitHub

---

## Exercise 5: Work with Branches

### Objective
Learn to create and switch between branches.

### Steps

```bash
# 1. Check current branch
git branch

# 2. Create new branch
git branch feature-login

# 3. Switch to branch
git checkout feature-login

# Or create and switch in one command
git checkout -b feature-signup

# 4. Make changes on this branch
echo "// Login component" > Login.js

# 5. Commit on branch
git add .
git commit -m "Add Login component"

# 6. Switch back to main
git checkout main

# 7. Notice Login.js is gone (it's on the feature branch)
ls

# 8. Merge feature branch
git merge feature-login

# 9. Now Login.js should be present
ls
```

### Success Criteria
- Created and switched between branches
- Merged changes back to main

---

## Exercise 6: Clone and Pull

### Objective
Practice cloning a repository and pulling changes.

### Steps

```bash
# 1. Navigate to a different directory
cd ..

# 2. Clone your repository
git clone https://github.com/yourusername/my-mern-project.git

# 3. Enter cloned directory
cd my-mern-project

# 4. Make a change in original repo
cd ../my-mern-project
echo "// New feature" > feature.js
git add .
git commit -m "Add new feature"
git push

# 5. Go to cloned repo and pull
cd ../my-mern-project
git pull origin main

# 6. Verify new file is present
ls
```

### Success Criteria
- Successfully cloned repository
- Pulled changes from remote

---

## Exercise 7: Write a Good README

### Objective
Create a comprehensive README for your project.

### Steps

1. Open your README.md file
2. Add the following sections:
   - Project title and description
   - Features list
   - Installation instructions
   - Usage examples
   - Technologies used
   - License

### Example Structure

```markdown
# My MERN Project

## Description
A brief description of what this project does.

## Features
- Feature 1
- Feature 2

## Installation
Steps to install and run the project.

## Usage
How to use the application.

## Technologies
- MongoDB
- Express.js
- React
- Node.js

## License
MIT
```

### Success Criteria
- README with all essential sections
- Clear and well-formatted

---

## Exercise 8: Complete Project Workflow

### Objective
Simulate a real-world development workflow.

### Scenario
You're building a task management app.

### Steps

```bash
# 1. Create project
mkdir task-manager
cd task-manager
git init

# 2. Initial setup
touch README.md
echo "node_modules/" > .gitignore
git add .
git commit -m "Initial project setup"

# 3. Create feature branch for user authentication
git checkout -b feature/auth

# 4. Create auth files
mkdir src
touch src/auth.js
echo "// Authentication logic" > src/auth.js
git add .
git commit -m "Add authentication module"

# 5. Create another feature branch
git checkout -b feature/tasks
touch src/tasks.js
echo "// Task management logic" > src/tasks.js
git add .
git commit -m "Add task management module"

# 6. Merge features to main
git checkout main
git merge feature/auth
git merge feature/tasks

# 7. Push everything
git push -u origin main
```

### Success Criteria
- Complete project structure
- Multiple branches created and merged
- All changes pushed to GitHub

---

## Challenge Exercises

### Challenge 1: Resolve a Merge Conflict

```bash
# 1. Create conflict scenario
echo "Line 1" > file.txt
git add .
git commit -m "First version"

# 2. Create branch and modify
git checkout -b branch1
echo "Line 1 from branch1" > file.txt
git add .
git commit -m "Update from branch1"

# 3. Switch back and modify differently
git checkout main
echo "Line 1 from main" > file.txt
git add .
git commit -m "Update from main"

# 4. Try to merge (will conflict)
git merge branch1

# 5. Resolve the conflict
# Open file.txt, edit to resolve
git add file.txt
git commit -m "Resolve merge conflict"
```

### Challenge 2: Contribute to Open Source

1. Find a beginner-friendly repository on GitHub
2. Fork the repository
3. Clone your fork
4. Make a small improvement (fix typo, improve docs)
5. Commit and push to your fork
6. Create a Pull Request

---

## Checklist for Completion

- [ ] GitHub account created
- [ ] First repository created
- [ ] Local repository initialized
- [ ] First commit made
- [ ] Repository pushed to GitHub
- [ ] Multiple commits created
- [ ] Branches created and merged
- [ ] Repository cloned
- [ ] Changes pulled from remote
- [ ] README.md written
- [ ] Complete project workflow practiced

## Key Takeaways

- Practice regularly to build muscle memory
- Start with simple exercises and progress to complex workflows
- Don't be afraid to make mistakes - that's how you learn
- Use Git for all your projects, even small ones
- Contribute to open source to gain real-world experience