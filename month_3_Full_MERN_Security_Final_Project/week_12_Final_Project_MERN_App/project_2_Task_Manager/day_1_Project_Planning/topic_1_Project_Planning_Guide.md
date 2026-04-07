# Task Manager: Project Planning Guide

## Overview

A comprehensive task management application where users can create, organize, and track their tasks and projects.

## Project: Task Manager

### Features

**Core Features (MVP):**
- User registration and authentication
- Create, update, delete tasks
- Organize tasks into projects
- Mark tasks as complete
- Set due dates and priorities

**Additional Features:**
- Task categories/tags
- Search and filter tasks
- Task assignments (for team features)
- Notifications for due dates
- Task comments

### Database Schema

```javascript
// User Schema
{
    name: String,
    email: String,
    password: String (hashed),
    createdAt: Date
}

// Project Schema
{
    name: String,
    description: String,
    user: ObjectId (ref: User),
    createdAt: Date
}

// Task Schema
{
    title: String,
    description: String,
    project: ObjectId (ref: Project),
    user: ObjectId (ref: User),
    status: String (todo/in-progress/done),
    priority: String (low/medium/high),
    dueDate: Date,
    createdAt: Date
}
```

### API Endpoints

```
# Auth
POST /api/auth/register
POST /api/auth/login
GET /api/auth/me

# Projects
GET /api/projects
POST /api/projects
PUT /api/projects/:id
DELETE /api/projects/:id

# Tasks
GET /api/tasks
POST /api/tasks
PUT /api/tasks/:id
DELETE /api/tasks/:id
```

### Frontend Pages

- Home/Dashboard
- Projects List
- Project Detail (with tasks)
- Task Form
- Login/Register

## Development Timeline

- Day 1: Project Planning
- Day 2: Backend Implementation
- Day 3: Frontend Implementation
- Day 4: Deployment + Polish

## Key Takeaways

- Start with MVP features
- Build backend first
- Test thoroughly
- Deploy and iterate