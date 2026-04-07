# Version Control Concepts

## What is Version Control?

Version control is a system that records changes to files over time so that you can recall specific versions later. It's an essential tool for developers that allows you to track history, collaborate with others, and recover from mistakes.

## Why Use Version Control?

- **Track Changes** - See what changed, when, and by whom
- **Undo Mistakes** - Revert to previous working versions
- **Collaboration** - Multiple people can work on the same project
- **Backup** - Your code is safely stored and can be recovered
- **Experimentation** - Create branches to try new features safely
- **Accountability** - Know who made each change

## Types of Version Control Systems

### 1. Local Version Control

The simplest form - tracks changes in a local database.

```
┌─────────────────┐
│   Local Files   │
│                 │
│  ┌───────────┐  │
│  │   RCS     │  │  ← Local database
│  │ Database  │  │
│  └───────────┘  │
└─────────────────┘
```

**Limitations:**
- Only works on one computer
- No collaboration
- Single point of failure

### 2. Centralized Version Control (CVCS)

Uses a central server to store all versions of files.

```
┌─────────────────┐
│  Central Server │
│                 │
│  ┌───────────┐  │
│  │ Repository│  │
│  └───────────┘  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
┌───▼───┐ ┌──▼────┐
│Client1│ │Client2│
└───────┘ └───────┘
```

**Examples:** SVN, Perforce, CVS

**Advantages:**
- Everyone can see what others are doing
- Administrators have control over who can do what

**Disadvantages:**
- Single point of failure (if server goes down)
- Must be connected to server for most operations

### 3. Distributed Version Control (DVCS)

Each user has a complete copy of the repository, including full history.

```
┌─────────────────┐
│  Remote Server  │
│  (e.g., GitHub) │
└────────┬────────┘
         │ push/pull
    ┌────┴────────────────┐
    │                     │
┌───▼───────────┐   ┌─────▼──────────┐
│   Developer 1 │   │   Developer 2  │
│               │   │                │
│ ┌───────────┐ │   │ ┌────────────┐ │
│ │  Full     │ │   │ │   Full     │ │
│ │ Repository│ │   │ │  Repository│ │
│ └───────────┘ │   │ └────────────┘ │
└───────────────┘   └────────────────┘
```

**Examples:** Git, Mercurial

**Advantages:**
- Work offline
- Fast operations
- No single point of failure
- Easy to branch and merge

## Key Concepts

### Repository (Repo)

A directory where your project files and version history are stored.

### Commit

A snapshot of your files at a specific point in time. Each commit has:
- Unique ID (hash)
- Author information
- Timestamp
- Commit message
- Reference to parent commit(s)

### Branch

A parallel version of your repository. Allows you to work on features independently.

```
main:    ──●────●────●────●
            \
feature:     ──●────●────●
```

### Merge

Combining changes from different branches.

### Clone

Creating a local copy of a remote repository.

### Remote

A version of your repository hosted on the internet or network (e.g., GitHub, GitLab).

## Git Workflow Basics

```
1. Create/Modify files
        ↓
2. Stage changes (git add)
        ↓
3. Commit changes (git commit)
        ↓
4. Push to remote (git push)
```

## Common Terminology

| Term | Definition |
|------|------------|
| **Working Directory** | Your current project files |
| **Staging Area** | Where you prepare changes for commit |
| **Commit** | A saved snapshot of staged changes |
| **Branch** | An independent line of development |
| **HEAD** | Reference to current branch/commit |
| **Remote** | Shared repository on a server |
| **Pull** | Fetch and merge changes from remote |
| **Push** | Send local commits to remote |
| **Merge Conflict** | When Git can't automatically merge changes |

## Key Takeaways

- Version control tracks changes to files over time
- Git is a distributed version control system
- Commits are snapshots of your work
- Branches allow parallel development
- Remotes enable collaboration
- Essential for modern software development