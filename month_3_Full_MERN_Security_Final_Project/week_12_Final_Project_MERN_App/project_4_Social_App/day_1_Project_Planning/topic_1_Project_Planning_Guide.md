# Social App: Project Planning Guide

## Overview

A simple social media application where users can create posts, follow other users, and interact with content through likes and comments.

## Project: Social App (Simple)

### Features

**Core Features (MVP):**
- User registration and authentication
- Create and delete posts
- Follow/unfollow users
- Like and comment on posts
- User profiles with bio and avatar
- Feed showing posts from followed users

**Additional Features:**
- Image uploads for posts
- Hashtags
- Notifications
- Direct messaging
- Save/bookmark posts
- User search

### Database Schema

```javascript
// User Schema
{
    username: String,
    email: String,
    password: String (hashed),
    bio: String,
    avatar: String,
    followers: [ObjectId] (ref: User),
    following: [ObjectId] (ref: User),
    createdAt: Date
}

// Post Schema
{
    author: ObjectId (ref: User),
    content: String,
    image: String,
    likes: [ObjectId] (ref: User),
    comments: [{
        author: ObjectId (ref: User),
        content: String,
        createdAt: Date
    }],
    hashtags: [String],
    createdAt: Date
}

// Notification Schema
{
    recipient: ObjectId (ref: User),
    from: ObjectId (ref: User),
    type: String (like/comment/follow),
    post: ObjectId (ref: Post),
    read: Boolean,
    createdAt: Date
}
```

### API Endpoints

```
# Auth
POST /api/auth/register
POST /api/auth/login
GET /api/auth/me
PUT /api/auth/profile

# Users
GET /api/users
GET /api/users/:id
GET /api/users/:id/posts
POST /api/users/:id/follow
DELETE /api/users/:id/follow

# Posts
GET /api/posts
GET /api/posts/feed
GET /api/posts/:id
POST /api/posts
DELETE /api/posts/:id
POST /api/posts/:id/like
DELETE /api/posts/:id/like
POST /api/posts/:id/comments
DELETE /api/posts/:id/comments/:commentId

# Notifications
GET /api/notifications
PUT /api/notifications/:id/read
```

### Frontend Pages

- Home/Feed
- Explore/Trending
- Notifications
- Profile
- Create Post Modal
- Login/Register
- User Search

## Development Timeline

- Day 1: Project Planning
- Day 2: Backend Implementation
- Day 3: Frontend Implementation
- Day 4: Deployment + Polish

## Key Takeaways

- Focus on core social features first
- Implement efficient feed algorithms
- Handle real-time updates (optional with Socket.io)
- Consider image optimization for uploads