# Final Project: Blog App - Project Planning Guide

## Overview

The final project is your opportunity to build a complete MERN stack application from scratch. This guide focuses on building a Blog Application as an example project.

## Project: Blog Application

A full-featured blogging platform where users can create, read, update, and delete blog posts.

### Features

**Core Features (MVP):**
- User registration and authentication
- Create, read, update, delete blog posts
- View all posts on homepage
- View single post details
- User profile page

**Additional Features:**
- Categories and tags
- Comments on posts
- Like/unlike posts
- Search functionality
- Rich text editor
- Image uploads

### Database Schema

```javascript
// User Schema
{
    name: String,
    email: String,
    password: String (hashed),
    role: String (user/admin),
    createdAt: Date
}

// Post Schema
{
    title: String,
    content: String,
    author: ObjectId (ref: User),
    category: String,
    tags: [String],
    status: String (draft/published),
    likes: [ObjectId],
    comments: [ObjectId],
    createdAt: Date,
    updatedAt: Date
}

// Comment Schema (optional)
{
    content: String,
    author: ObjectId (ref: User),
    post: ObjectId (ref: Post),
    createdAt: Date
}
```

### API Endpoints

```
# Auth
POST /api/auth/register
POST /api/auth/login
GET /api/auth/me
GET /api/auth/logout

# Posts
GET /api/posts              # Get all published posts
GET /api/posts/:id          # Get single post
POST /api/posts             # Create new post (auth required)
PUT /api/posts/:id          # Update post (author only)
DELETE /api/posts/:id       # Delete post (author only)

# Comments (optional)
POST /api/posts/:postId/comments    # Add comment
DELETE /api/comments/:id            # Delete comment
```

### Frontend Pages

- Home (list of posts)
- Post Detail
- Login
- Register
- Dashboard (user's posts)
- Create/Edit Post
- Profile

### Project Structure

Follow the same structure as outlined in the Backend Implementation and Frontend Implementation guides.

## Development Timeline

- **Day 1**: Project Planning (this guide)
- **Day 2**: Backend Implementation
- **Day 3**: Frontend Implementation
- **Day 4**: Deployment + Polish

## Key Takeaways

- Start with a clear plan
- Build backend first, then frontend
- Test each feature as you build
- Keep your code organized
- Use version control (Git)
- Focus on MVP first, then add features