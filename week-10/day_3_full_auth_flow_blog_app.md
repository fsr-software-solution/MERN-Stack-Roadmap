# Day 3: Full Auth Flow (Blog App) Implementation

## Overview

Today we'll build a complete blog application that demonstrates a full authentication flow. We'll create a system where users can sign up, log in, create blog posts, comment on posts, and manage their content - all protected by authentication. This project will bring together everything we've learned about JWT, React, Node.js, and MongoDB.

## Learning Objectives

By the end of this lesson, you will be able to:
- Build a complete blog application with authentication
- Implement CRUD operations for blog posts and comments
- Create user-specific content management
- Handle authorization (users can only edit their own content)
- Implement real-time authentication state management
- Build a polished, production-ready UI

---

## 1. Project Structure & Setup

### Backend Structure
```
backend/
├── models/
│   ├── User.js
│   ├── Post.js
│   └── Comment.js
├── routes/
│   ├── auth.js
│   ├── posts.js
│   └── comments.js
├── controllers/
│   ├── authController.js
│   ├── postController.js
│   └── commentController.js
├── middleware/
│   ├── auth.js
│   └── errorHandler.js
├── config/
│   └── database.js
├── .env
├── package.json
└── server.js
```

### Frontend Structure
```
frontend/
├── src/
│   ├── components/
│   │   ├── auth/
│   │   ├── blog/
│   │   ├── common/
│   │   └── layout/
│   ├── pages/
│   │   ├── auth/
│   │   ├── blog/
│   │   └── dashboard/
│   ├── services/
│   ├── context/
│   ├── hooks/
│   └── utils/
├── public/
└── package.json
```

---

## 2. Backend Models & Database Setup

### User Model
```javascript
// backend/models/User.js
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const userSchema = new mongoose.Schema({
  username: {
    type: String,
    required: [true, 'Username is required'],
    unique: true,
    trim: true,
    minlength: [3, 'Username must be at least 3 characters'],
    maxlength: [30, 'Username cannot exceed 30 characters']
  },
  email: {
    type: String,
    required: [true, 'Email is required'],
    unique: true,
    lowercase: true,
    match: [/^\w+([.-]?\w+)*@\w+([.-]?\w+)*(\.\w{2,3})+$/, 'Please enter a valid email']
  },
  password: {
    type: String,
    required: [true, 'Password is required'],
    minlength: [6, 'Password must be at least 6 characters']
  },
  bio: {
    type: String,
    maxlength: [500, 'Bio cannot exceed 500 characters'],
    default: ''
  },
  avatar: {
    type: String,
    default: ''
  }
}, {
  timestamps: true
});

// Hash password before saving
userSchema.pre('save', async function(next) {
  if (!this.isModified('password')) return next();
  
  try {
    const salt = await bcrypt.genSalt(10);
    this.password = await bcrypt.hash(this.password, salt);
    next();
  } catch (error) {
    next(error);
  }
});

// Compare password method
userSchema.methods.comparePassword = async function(candidatePassword) {
  return await bcrypt.compare(candidatePassword, this.password);
};

// Remove password from JSON output
userSchema.methods.toJSON = function() {
  const user = this.toObject();
  delete user.password;
  return user;
};

module.exports = mongoose.model('User', userSchema);
```

### Post Model
```javascript
// backend/models/Post.js
const mongoose = require('mongoose');

const postSchema = new mongoose.Schema({
  title: {
    type: String,
    required: [true, 'Title is required'],
    trim: true,
    maxlength: [100, 'Title cannot exceed 100 characters']
  },
  content: {
    type: String,
    required: [true, 'Content is required'],
    minlength: [10, 'Content must be at least 10 characters']
  },
  author: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true
  },
  tags: [{
    type: String,
    trim: true,
    lowercase: true
  }],
  likes: [{
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User'
  }],
  featuredImage: {
    type: String,
    default: ''
  },
  status: {
    type: String,
    enum: ['draft', 'published'],
    default: 'published'
  },
  readTime: {
    type: Number,
    default: 0 // in minutes
  }
}, {
  timestamps: true
});

// Create index for search functionality
postSchema.index({ title: 'text', content: 'text' });

// Calculate read time before saving
postSchema.pre('save', function(next) {
  if (this.isModified('content')) {
    const wordsPerMinute = 200;
    const wordCount = this.content.split(/\s+/).length;
    this.readTime = Math.ceil(wordCount / wordsPerMinute);
  }
  next();
});

// Virtual for comment count
postSchema.virtual('commentCount', {
  ref: 'Comment',
  localField: '_id',
  foreignField: 'post',
  count: true
});

module.exports = mongoose.model('Post', postSchema);
```

### Comment Model
```javascript
// backend/models/Comment.js
const mongoose = require('mongoose');

const commentSchema = new mongoose.Schema({
  content: {
    type: String,
    required: [true, 'Comment content is required'],
    trim: true,
    minlength: [1, 'Comment cannot be empty'],
    maxlength: [1000, 'Comment cannot exceed 1000 characters']
  },
  author: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true
  },
  post: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Post',
    required: true
  },
  parent: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Comment',
    default: null
  },
  likes: [{
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User'
  }],
  status: {
    type: String,
    enum: ['pending', 'approved', 'rejected'],
    default: 'approved'
  }
}, {
  timestamps: true
});

// Populate author and post when querying
commentSchema.pre(/^find/, function(next) {
  this.populate({
    path: 'author',
    select: 'username avatar'
  });
  next();
});

module.exports = mongoose.model('Comment', commentSchema);
```

---

## 3. Backend Controllers

### Auth Controller
```javascript
// backend/controllers/authController.js
const jwt = require('jsonwebtoken');
const User = require('../models/User');

const generateToken = (userId) => {
  return jwt.sign({ userId }, process.env.JWT_SECRET, {
    expiresIn: process.env.JWT_EXPIRES_IN || '7d'
  });
};

const authController = {
  // Register new user
  register: async (req, res) => {
    try {
      const { username, email, password, bio } = req.body;

      // Check if user already exists
      const existingUser = await User.findOne({
        $or: [{ email }, { username }]
      });

      if (existingUser) {
        return res.status(400).json({
          error: existingUser.email === email ? 'Email already exists' : 'Username already exists'
        });
      }

      // Create new user
      const user = new User({
        username,
        email,
        password,
        bio
      });

      await user.save();

      // Generate token
      const token = generateToken(user._id);

      res.status(201).json({
        message: 'User registered successfully',
        token,
        user: {
          id: user._id,
          username: user.username,
          email: user.email,
          bio: user.bio,
          avatar: user.avatar
        }
      });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  },

  // Login user
  login: async (req, res) => {
    try {
      const { email, password } = req.body;

      // Find user by email
      const user = await User.findOne({ email });
      if (!user) {
        return res.status(401).json({ error: 'Invalid credentials' });
      }

      // Check password
      const isMatch = await user.comparePassword(password);
      if (!isMatch) {
        return res.status(401).json({ error: 'Invalid credentials' });
      }

      // Generate token
      const token = generateToken(user._id);

      res.json({
        message: 'Login successful',
        token,
        user: {
          id: user._id,
          username: user.username,
          email: user.email,
          bio: user.bio,
          avatar: user.avatar
        }
      });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  },

  // Get current user profile
  getProfile: async (req, res) => {
    try {
      const user = await User.findById(req.userId);
      if (!user) {
        return res.status(404).json({ error: 'User not found' });
      }

      res.json({
        user: {
          id: user._id,
          username: user.username,
          email: user.email,
          bio: user.bio,
          avatar: user.avatar,
          createdAt: user.createdAt
        }
      });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  },

  // Update user profile
  updateProfile: async (req, res) => {
    try {
      const { username, bio, avatar } = req.body;
      const userId = req.userId;

      // Check if username is already taken by another user
      if (username) {
        const existingUser = await User.findOne({ 
          username, 
          _id: { $ne: userId } 
        });
        if (existingUser) {
          return res.status(400).json({ error: 'Username already exists' });
        }
      }

      const updatedUser = await User.findByIdAndUpdate(
        userId,
        { username, bio, avatar },
        { new: true, runValidators: true }
      );

      res.json({
        message: 'Profile updated successfully',
        user: {
          id: updatedUser._id,
          username: updatedUser.username,
          email: updatedUser.email,
          bio: updatedUser.bio,
          avatar: updatedUser.avatar
        }
      });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }
};

module.exports = authController;
```

### Post Controller
```javascript
// backend/controllers/postController.js
const Post = require('../models/Post');
const Comment = require('../models/Comment');

const postController = {
  // Get all posts with pagination
  getAllPosts: async (req, res) => {
    try {
      const page = parseInt(req.query.page) || 1;
      const limit = parseInt(req.query.limit) || 10;
      const skip = (page - 1) * limit;
      const status = req.query.status || 'published';

      const posts = await Post.find({ status })
        .populate('author', 'username avatar bio')
        .sort({ createdAt: -1 })
        .skip(skip)
        .limit(limit);

      const total = await Post.countDocuments({ status });

      res.json({
        posts,
        pagination: {
          page,
          limit,
          total,
          pages: Math.ceil(total / limit)
        }
      });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  },

  // Get single post by ID
  getPostById: async (req, res) => {
    try {
      const post = await Post.findById(req.params.id)
        .populate('author', 'username avatar bio')
        .populate({
          path: 'comments',
          populate: {
            path: 'author',
            select: 'username avatar'
          }
        });

      if (!post) {
        return res.status(404).json({ error: 'Post not found' });
      }

      res.json({ post });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  },

  // Create new post
  createPost: async (req, res) => {
    try {
      const { title, content, tags, featuredImage, status } = req.body;
      const author = req.userId;

      const post = new Post({
        title,
        content,
        author,
        tags: tags || [],
        featuredImage: featuredImage || '',
        status: status || 'published'
      });

      await post.save();
      await post.populate('author', 'username avatar bio');

      res.status(201).json({
        message: 'Post created successfully',
        post
      });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  },

  // Update post (only author can update)
  updatePost: async (req, res) => {
    try {
      const { title, content, tags, featuredImage, status } = req.body;
      const postId = req.params.id;
      const userId = req.userId;

      const post = await Post.findById(postId);
      if (!post) {
        return res.status(404).json({ error: 'Post not found' });
      }

      // Check if user is the author
      if (post.author.toString() !== userId) {
        return res.status(403).json({ error: 'Not authorized to update this post' });
      }

      const updatedPost = await Post.findByIdAndUpdate(
        postId,
        { title, content, tags, featuredImage, status },
        { new: true, runValidators: true }
      ).populate('author', 'username avatar bio');

      res.json({
        message: 'Post updated successfully',
        post: updatedPost
      });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  },

  // Delete post (only author can delete)
  deletePost: async (req, res) => {
    try {
      const postId = req.params.id;
      const userId = req.userId;

      const post = await Post.findById(postId);
      if (!post) {
        return res.status(404).json({ error: 'Post not found' });
      }

      // Check if user is the author
      if (post.author.toString() !== userId) {
        return res.status(403).json({ error: 'Not authorized to delete this post' });
      }

      // Delete post and associated comments
      await Post.findByIdAndDelete(postId);
      await Comment.deleteMany({ post: postId });

      res.json({ message: 'Post deleted successfully' });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  },

  // Like/unlike post
  toggleLike: async (req, res) => {
    try {
      const postId = req.params.id;
      const userId = req.userId;

      const post = await Post.findById(postId);
      if (!post) {
        return res.status(404).json({ error: 'Post not found' });
      }

      const likeIndex = post.likes.indexOf(userId);
      if (likeIndex > -1) {
        // Unlike
        post.likes.splice(likeIndex, 1);
      } else {
        // Like
        post.likes.push(userId);
      }

      await post.save();

      res.json({
        message: likeIndex > -1 ? 'Post unliked' : 'Post liked',
        likes: post.likes.length
      });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  },

  // Get posts by current user
  getUserPosts: async (req, res) => {
    try {
      const userId = req.userId;
      const page = parseInt(req.query.page) || 1;
      const limit = parseInt(req.query.limit) || 10;
      const skip = (page - 1) * limit;

      const posts = await Post.find({ author: userId })
        .populate('author', 'username avatar bio')
        .sort({ createdAt: -1 })
        .skip(skip)
        .limit(limit);

      const total = await Post.countDocuments({ author: userId });

      res.json({
        posts,
        pagination: {
          page,
          limit,
          total,
          pages: Math.ceil(total / limit)
        }
      });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }
};

module.exports = postController;
```

### Comment Controller
```javascript
// backend/controllers/commentController.js
const Comment = require('../models/Comment');
const Post = require('../models/Post');

const commentController = {
  // Get comments for a post
  getPostComments: async (req, res) => {
    try {
      const postId = req.params.postId;
      const page = parseInt(req.query.page) || 1;
      const limit = parseInt(req.query.limit) || 20;
      const skip = (page - 1) * limit;

      const comments = await Comment.find({ 
        post: postId, 
        parent: null,
        status: 'approved'
      })
        .populate('author', 'username avatar')
        .populate({
          path: 'replies',
          match: { status: 'approved' },
          populate: {
            path: 'author',
            select: 'username avatar'
          }
        })
        .sort({ createdAt: -1 })
        .skip(skip)
        .limit(limit);

      const total = await Comment.countDocuments({ 
        post: postId, 
        parent: null,
        status: 'approved'
      });

      res.json({
        comments,
        pagination: {
          page,
          limit,
          total,
          pages: Math.ceil(total / limit)
        }
      });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  },

  // Create new comment
  createComment: async (req, res) => {
    try {
      const { content, parent } = req.body;
      const postId = req.params.postId;
      const author = req.userId;

      // Check if post exists
      const post = await Post.findById(postId);
      if (!post) {
        return res.status(404).json({ error: 'Post not found' });
      }

      // If it's a reply, check if parent comment exists
      if (parent) {
        const parentComment = await Comment.findById(parent);
        if (!parentComment || parentComment.post.toString() !== postId) {
          return res.status(404).json({ error: 'Parent comment not found' });
        }
      }

      const comment = new Comment({
        content,
        author,
        post: postId,
        parent: parent || null
      });

      await comment.save();
      await comment.populate('author', 'username avatar');

      res.status(201).json({
        message: 'Comment created successfully',
        comment
      });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  },

  // Update comment (only author can update)
  updateComment: async (req, res) => {
    try {
      const { content } = req.body;
      const commentId = req.params.id;
      const userId = req.userId;

      const comment = await Comment.findById(commentId);
      if (!comment) {
        return res.status(404).json({ error: 'Comment not found' });
      }

      // Check if user is the author
      if (comment.author.toString() !== userId) {
        return res.status(403).json({ error: 'Not authorized to update this comment' });
      }

      comment.content = content;
      await comment.save();
      await comment.populate('author', 'username avatar');

      res.json({
        message: 'Comment updated successfully',
        comment
      });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  },

  // Delete comment (only author can delete)
  deleteComment: async (req, res) => {
    try {
      const commentId = req.params.id;
      const userId = req.userId;

      const comment = await Comment.findById(commentId);
      if (!comment) {
        return res.status(404).json({ error: 'Comment not found' });
      }

      // Check if user is the author
      if (comment.author.toString() !== userId) {
        return res.status(403).json({ error: 'Not authorized to delete this comment' });
      }

      // Delete comment and its replies
      await Comment.findByIdAndDelete(commentId);
      await Comment.deleteMany({ parent: commentId });

      res.json({ message: 'Comment deleted successfully' });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  },

  // Like/unlike comment
  toggleLike: async (req, res) => {
    try {
      const commentId = req.params.id;
      const userId = req.userId;

      const comment = await Comment.findById(commentId);
      if (!comment) {
        return res.status(404).json({ error: 'Comment not found' });
      }

      const likeIndex = comment.likes.indexOf(userId);
      if (likeIndex > -1) {
        // Unlike
        comment.likes.splice(likeIndex, 1);
      } else {
        // Like
        comment.likes.push(userId);
      }

      await comment.save();

      res.json({
        message: likeIndex > -1 ? 'Comment unliked' : 'Comment liked',
        likes: comment.likes.length
      });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }
};

module.exports = commentController;
```

---

## 4. Backend Routes

### Auth Routes
```javascript
// backend/routes/auth.js
const express = require('express');
const router = express.Router();
const authController = require('../controllers/authController');
const authMiddleware = require('../middleware/auth');

// Public routes
router.post('/register', authController.register);
router.post('/login', authController.login);

// Protected routes
router.get('/profile', authMiddleware, authController.getProfile);
router.put('/profile', authMiddleware, authController.updateProfile);

module.exports = router;
```

### Post Routes
```javascript
// backend/routes/posts.js
const express = require('express');
const router = express.Router();
const postController = require('../controllers/postController');
const authMiddleware = require('../middleware/auth');

// Public routes
router.get('/', postController.getAllPosts);
router.get('/:id', postController.getPostById);

// Protected routes
router.post('/', authMiddleware, postController.createPost);
router.put('/:id', authMiddleware, postController.updatePost);
router.delete('/:id', authMiddleware, postController.deletePost);
router.post('/:id/like', authMiddleware, postController.toggleLike);
router.get('/user/my-posts', authMiddleware, postController.getUserPosts);

module.exports = router;
```

### Comment Routes
```javascript
// backend/routes/comments.js
const express = require('express');
const router = express.Router();
const commentController = require('../controllers/commentController');
const authMiddleware = require('../middleware/auth');

// Public routes
router.get('/post/:postId', commentController.getPostComments);

// Protected routes
router.post('/post/:postId', authMiddleware, commentController.createComment);
router.put('/:id', authMiddleware, commentController.updateComment);
router.delete('/:id', authMiddleware, commentController.deleteComment);
router.post('/:id/like', authMiddleware, commentController.toggleLike);

module.exports = router;
```

---

## 5. Frontend Services

### Blog Service
```javascript
// src/services/blogService.js
import api from './api';

export const blogService = {
  // Posts
  getAllPosts: async (page = 1, limit = 10) => {
    const response = await api.get(`/posts?page=${page}&limit=${limit}`);
    return response.data;
  },

  getPostById: async (postId) => {
    const response = await api.get(`/posts/${postId}`);
    return response.data;
  },

  createPost: async (postData) => {
    const response = await api.post('/posts', postData);
    return response.data;
  },

  updatePost: async (postId, postData) => {
    const response = await api.put(`/posts/${postId}`, postData);
    return response.data;
  },

  deletePost: async (postId) => {
    const response = await api.delete(`/posts/${postId}`);
    return response.data;
  },

  toggleLikePost: async (postId) => {
    const response = await api.post(`/posts/${postId}/like`);
    return response.data;
  },

  getUserPosts: async (page = 1, limit = 10) => {
    const response = await api.get(`/posts/user/my-posts?page=${page}&limit=${limit}`);
    return response.data;
  },

  // Comments
  getPostComments: async (postId, page = 1, limit = 20) => {
    const response = await api.get(`/comments/post/${postId}?page=${page}&limit=${limit}`);
    return response.data;
  },

  createComment: async (postId, commentData) => {
    const response = await api.post(`/comments/post/${postId}`, commentData);
    return response.data;
  },

  updateComment: async (commentId, commentData) => {
    const response = await api.put(`/comments/${commentId}`, commentData);
    return response.data;
  },

  deleteComment: async (commentId) => {
    const response = await api.delete(`/comments/${commentId}`);
    return response.data;
  },

  toggleLikeComment: async (commentId) => {
    const response = await api.post(`/comments/${commentId}/like`);
    return response.data;
  }
};
```

---

## 6. Frontend Components

### Blog Post Card Component
```javascript
// src/components/blog/BlogPostCard.js
import React from 'react';
import { Link } from 'react-router-dom';
import { formatDistanceToNow } from 'date-fns';
import { useAuth } from '../../context/AuthContext';

const BlogPostCard = ({ post, onLike, onDelete }) => {
  const { user } = useAuth();
  const isAuthor = user?.id === post.author._id;
  const isLiked = post.likes.includes(user?.id);

  const handleLike = async (e) => {
    e.preventDefault();
    if (onLike) {
      await onLike(post._id);
    }
  };

  const handleDelete = async (e) => {
    e.preventDefault();
    if (window.confirm('Are you sure you want to delete this post?')) {
      if (onDelete) {
        await onDelete(post._id);
      }
    }
  };

  return (
    <div className="blog-post-card">
      <div className="post-header">
        <div className="author-info">
          <img 
            src={post.author.avatar || '/default-avatar.png'} 
            alt={post.author.username}
            className="author-avatar"
          />
          <div>
            <h4 className="author-name">{post.author.username}</h4>
            <span className="post-date">
              {formatDistanceToNow(new Date(post.createdAt), { addSuffix: true })}
            </span>
          </div>
        </div>
        
        {isAuthor && (
          <div className="post-actions">
            <Link to={`/edit-post/${post._id}`} className="edit-btn">
              Edit
            </Link>
            <button onClick={handleDelete} className="delete-btn">
              Delete
            </button>
          </div>
        )}
      </div>

      <Link to={`/post/${post._id}`} className="post-content-link">
        <h2 className="post-title">{post.title}</h2>
        <p className="post-excerpt">
          {post.content.substring(0, 150)}...
        </p>
      </Link>

      {post.tags.length > 0 && (
        <div className="post-tags">
          {post.tags.map((tag, index) => (
            <span key={index} className="tag">
              #{tag}
            </span>
          ))}
        </div>
      )}

      <div className="post-footer">
        <span className="read-time">{post.readTime} min read</span>
        <div className="post-stats">
          <button 
            onClick={handleLike}
            className={`like-btn ${isLiked ? 'liked' : ''}`}
          >
            ❤️ {post.likes.length}
          </button>
          <span className="comment-count">
            💬 {post.commentCount || 0}
          </span>
        </div>
      </div>
    </div>
  );
};

export default BlogPostCard;
```

### Create Post Form
```javascript
// src/components/blog/CreatePostForm.js
import React, { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import { blogService } from '../../services/blogService';
import { useForm } from '../../hooks/useForm';

const CreatePostForm = ({ initialData = null, postId = null }) => {
  const navigate = useNavigate();
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [error, setError] = useState('');
  const isEditing = !!initialData;

  const validationSchema = {
    title: (value) => {
      if (!value) return 'Title is required';
      if (value.length < 3) return 'Title must be at least 3 characters';
      if (value.length > 100) return 'Title cannot exceed 100 characters';
      return '';
    },
    content: (value) => {
      if (!value) return 'Content is required';
      if (value.length < 10) return 'Content must be at least 10 characters';
      return '';
    },
    tags: (value) => {
      if (value && value.length > 5) return 'Maximum 5 tags allowed';
      return '';
    }
  };

  const initialValues = {
    title: initialData?.title || '',
    content: initialData?.content || '',
    tags: initialData?.tags?.join(', ') || '',
    status: initialData?.status || 'published'
  };

  const {
    values,
    errors,
    touched,
    handleChange,
    handleBlur,
    validate,
    resetForm
  } = useForm(initialValues, validationSchema);

  const handleSubmit = async (e) => {
    e.preventDefault();
    
    if (!validate()) return;
    
    setIsSubmitting(true);
    setError('');
    
    try {
      const postData = {
        title: values.title,
        content: values.content,
        tags: values.tags.split(',').map(tag => tag.trim()).filter(tag => tag),
        status: values.status
      };

      let response;
      if (isEditing) {
        response = await blogService.updatePost(postId, postData);
      } else {
        response = await blogService.createPost(postData);
      }

      navigate(`/post/${response.post._id}`);
    } catch (error) {
      setError(error.response?.data?.error || 'Failed to save post');
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <div className="create-post-form">
      <h2>{isEditing ? 'Edit Post' : 'Create New Post'}</h2>
      
      {error && <div className="error-message">{error}</div>}
      
      <form onSubmit={handleSubmit}>
        <div className="form-group">
          <label htmlFor="title">Title</label>
          <input
            type="text"
            id="title"
            name="title"
            value={values.title}
            onChange={handleChange}
            onBlur={handleBlur}
            className={touched.title && errors.title ? 'error' : ''}
            placeholder="Enter your post title..."
          />
          {touched.title && errors.title && (
            <span className="error-text">{errors.title}</span>
          )}
        </div>

        <div className="form-group">
          <label htmlFor="content">Content</label>
          <textarea
            id="content"
            name="content"
            value={values.content}
            onChange={handleChange}
            onBlur={handleBlur}
            className={touched.content && errors.content ? 'error' : ''}
            rows={15}
            placeholder="Write your post content here..."
          />
          {touched.content && errors.content && (
            <span className="error-text">{errors.content}</span>
          )}
        </div>

        <div className="form-group">
          <label htmlFor="tags">Tags (comma-separated)</label>
          <input
            type="text"
            id="tags"
            name="tags"
            value={values.tags}
            onChange={handleChange}
            onBlur={handleBlur}
            placeholder="react, javascript, web-development"
          />
          {touched.tags && errors.tags && (
            <span className="error-text">{errors.tags}</span>
          )}
        </div>

        <div className="form-group">
          <label htmlFor="status">Status</label>
          <select
            id="status"
            name="status"
            value={values.status}
            onChange={handleChange}
          >
            <option value="published">Published</option>
            <option value="draft">Draft</option>
          </select>
        </div>

        <div className="form-actions">
          <button
            type="button"
            onClick={() => navigate(-1)}
            className="cancel-btn"
          >
            Cancel
          </button>
          <button
            type="submit"
            disabled={isSubmitting}
            className="submit-btn"
          >
            {isSubmitting ? 'Saving...' : (isEditing ? 'Update Post' : 'Publish Post')}
          </button>
        </div>
      </form>
    </div>
  );
};

export default CreatePostForm;
```

### Comment Section Component
```javascript
// src/components/blog/CommentSection.js
import React, { useState, useEffect } from 'react';
import { blogService } from '../../services/blogService';
import { useAuth } from '../../context/AuthContext';
import CommentItem from './CommentItem';
import { formatDistanceToNow } from 'date-fns';

const CommentSection = ({ postId, onCommentUpdate }) => {
  const { user, isAuthenticated } = useAuth();
  const [comments, setComments] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState('');
  const [newComment, setNewComment] = useState('');
  const [submitting, setSubmitting] = useState(false);
  const [pagination, setPagination] = useState(null);

  useEffect(() => {
    fetchComments();
  }, [postId]);

  const fetchComments = async (page = 1) => {
    try {
      setLoading(true);
      const response = await blogService.getPostComments(postId, page);
      setComments(response.comments);
      setPagination(response.pagination);
    } catch (error) {
      setError('Failed to load comments');
    } finally {
      setLoading(false);
    }
  };

  const handleSubmitComment = async (e) => {
    e.preventDefault();
    
    if (!newComment.trim()) return;
    
    setSubmitting(true);
    setError('');
    
    try {
      const response = await blogService.createComment(postId, {
        content: newComment.trim()
      });
      
      setComments(prev => [response.comment, ...prev]);
      setNewComment('');
      
      if (onCommentUpdate) {
        onCommentUpdate();
      }
    } catch (error) {
      setError(error.response?.data?.error || 'Failed to post comment');
    } finally {
      setSubmitting(false);
    }
  };

  const handleCommentAction = async (action, commentId, data) => {
    try {
      let response;
      
      switch (action) {
        case 'like':
          response = await blogService.toggleLikeComment(commentId);
          break;
        case 'update':
          response = await blogService.updateComment(commentId, data);
          break;
        case 'delete':
          await blogService.deleteComment(commentId);
          setComments(prev => prev.filter(c => c._id !== commentId));
          if (onCommentUpdate) {
            onCommentUpdate();
          }
          return;
        default:
          return;
      }
      
      if (response) {
        setComments(prev => prev.map(comment => 
          comment._id === commentId ? response.comment : comment
        ));
      }
    } catch (error) {
      setError(error.response?.data?.error || 'Failed to perform action');
    }
  };

  if (loading) {
    return <div className="loading">Loading comments...</div>;
  }

  return (
    <div className="comment-section">
      <h3>Comments ({comments.length})</h3>
      
      {error && <div className="error-message">{error}</div>}
      
      {isAuthenticated && (
        <form onSubmit={handleSubmitComment} className="comment-form">
          <textarea
            value={newComment}
            onChange={(e) => setNewComment(e.target.value)}
            placeholder="Write a comment..."
            rows={3}
            className="comment-input"
          />
          <button
            type="submit"
            disabled={submitting || !newComment.trim()}
            className="submit-comment-btn"
          >
            {submitting ? 'Posting...' : 'Post Comment'}
          </button>
        </form>
      )}
      
      {!isAuthenticated && (
        <div className="login-prompt">
          <p>Please <Link to="/login">log in</Link> to leave a comment.</p>
        </div>
      )}
      
      <div className="comments-list">
        {comments.length === 0 ? (
          <p className="no-comments">No comments yet. Be the first to comment!</p>
        ) : (
          comments.map(comment => (
            <CommentItem
              key={comment._id}
              comment={comment}
              onAction={handleCommentAction}
              currentUserId={user?.id}
            />
          ))
        )}
      </div>
      
      {pagination && pagination.pages > 1 && (
        <div className="pagination">
          <button
            onClick={() => fetchComments(pagination.page - 1)}
            disabled={pagination.page === 1}
            className="pagination-btn"
          >
            Previous
          </button>
          <span className="page-info">
            Page {pagination.page} of {pagination.pages}
          </span>
          <button
            onClick={() => fetchComments(pagination.page + 1)}
            disabled={pagination.page === pagination.pages}
            className="pagination-btn"
          >
            Next
          </button>
        </div>
      )}
    </div>
  );
};

export default CommentSection;
```

---

## 7. Frontend Pages

### Blog Dashboard Page
```javascript
// src/pages/blog/BlogDashboard.js
import React, { useState, useEffect } from 'react';
import { Link } from 'react-router-dom';
import { blogService } from '../../services/blogService';
import { useAuth } from '../../context/AuthContext';
import BlogPostCard from '../../components/blog/BlogPostCard';
import LoadingSpinner from '../../components/common/LoadingSpinner';

const BlogDashboard = () => {
  const { user } = useAuth();
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState('');
  const [pagination, setPagination] = useState(null);
  const [filter, setFilter] = useState('all'); // all, published, draft

  useEffect(() => {
    fetchPosts();
  }, [filter]);

  const fetchPosts = async (page = 1) => {
    try {
      setLoading(true);
      const response = await blogService.getUserPosts(page, 10);
      setPosts(response.posts);
      setPagination(response.pagination);
    } catch (error) {
      setError('Failed to load your posts');
    } finally {
      setLoading(false);
    }
  };

  const handleLikePost = async (postId) => {
    try {
      const response = await blogService.toggleLikePost(postId);
      setPosts(prev => prev.map(post => 
        post._id === postId 
          ? { ...post, likes: response.likes }
          : post
      ));
    } catch (error) {
      setError('Failed to like post');
    }
  };

  const handleDeletePost = async (postId) => {
    try {
      await blogService.deletePost(postId);
      setPosts(prev => prev.filter(post => post._id !== postId));
    } catch (error) {
      setError('Failed to delete post');
    }
  };

  if (loading) {
    return <LoadingSpinner />;
  }

  return (
    <div className="blog-dashboard">
      <div className="dashboard-header">
        <h1>My Blog Dashboard</h1>
        <Link to="/create-post" className="create-post-btn">
          Write New Post
        </Link>
      </div>

      {error && <div className="error-message">{error}</div>}

      <div className="dashboard-stats">
        <div className="stat-card">
          <h3>{posts.length}</h3>
          <p>Total Posts</p>
        </div>
        <div className="stat-card">
          <h3>{posts.filter(p => p.status === 'published').length}</h3>
          <p>Published</p>
        </div>
        <div className="stat-card">
          <h3>{posts.filter(p => p.status === 'draft').length}</h3>
          <p>Drafts</p>
        </div>
        <div className="stat-card">
          <h3>{posts.reduce((sum, post) => sum + post.likes.length, 0)}</h3>
          <p>Total Likes</p>
        </div>
      </div>

      <div className="posts-container">
        {posts.length === 0 ? (
          <div className="empty-state">
            <h2>No posts yet</h2>
            <p>Start writing your first blog post!</p>
            <Link to="/create-post" className="create-post-btn">
              Create Your First Post
            </Link>
          </div>
        ) : (
          posts.map(post => (
            <BlogPostCard
              key={post._id}
              post={post}
              onLike={handleLikePost}
              onDelete={handleDeletePost}
            />
          ))
        )}
      </div>

      {pagination && pagination.pages > 1 && (
        <div className="pagination">
          <button
            onClick={() => fetchPosts(pagination.page - 1)}
            disabled={pagination.page === 1}
            className="pagination-btn"
          >
            Previous
          </button>
          <span className="page-info">
            Page {pagination.page} of {pagination.pages}
          </span>
          <button
            onClick={() => fetchPosts(pagination.page + 1)}
            disabled={pagination.page === pagination.pages}
            className="pagination-btn"
          >
            Next
          </button>
        </div>
      )}
    </div>
  );
};

export default BlogDashboard;
```

---

## 8. Styling the Blog Application

### Blog Styles CSS
```css
/* src/components/blog/BlogPostCard.css */
.blog-post-card {
  background: white;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  margin-bottom: 1.5rem;
  transition: transform 0.2s, box-shadow 0.2s;
}

.blog-post-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

.post-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.author-info {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.author-avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  object-fit: cover;
}

.author-name {
  font-size: 0.9rem;
  font-weight: 600;
  margin: 0;
}

.post-date {
  font-size: 0.8rem;
  color: #666;
}

.post-actions {
  display: flex;
  gap: 0.5rem;
}

.edit-btn, .delete-btn {
  padding: 0.25rem 0.75rem;
  border-radius: 4px;
  font-size: 0.8rem;
  border: none;
  cursor: pointer;
  transition: background-color 0.2s;
}

.edit-btn {
  background-color: #007bff;
  color: white;
}

.edit-btn:hover {
  background-color: #0056b3;
}

.delete-btn {
  background-color: #dc3545;
  color: white;
}

.delete-btn:hover {
  background-color: #c82333;
}

.post-content-link {
  text-decoration: none;
  color: inherit;
}

.post-title {
  font-size: 1.5rem;
  font-weight: 700;
  margin: 0 0 0.75rem 0;
  color: #333;
}

.post-excerpt {
  color: #666;
  line-height: 1.6;
  margin: 0 0 1rem 0;
}

.post-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.tag {
  background-color: #e9ecef;
  color: #495057;
  padding: 0.25rem 0.5rem;
  border-radius: 12px;
  font-size: 0.8rem;
}

.post-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 1rem;
  border-top: 1px solid #eee;
}

.read-time {
  font-size: 0.9rem;
  color: #666;
}

.post-stats {
  display: flex;
  gap: 1rem;
}

.like-btn {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 0.9rem;
  color: #666;
  transition: color 0.2s;
}

.like-btn:hover {
  color: #dc3545;
}

.like-btn.liked {
  color: #dc3545;
}

.comment-count {
  font-size: 0.9rem;
  color: #666;
}

/* Dashboard Styles */
.blog-dashboard {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

.dashboard-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
}

.dashboard-header h1 {
  margin: 0;
  color: #333;
}

.create-post-btn {
  background-color: #28a745;
  color: white;
  padding: 0.75rem 1.5rem;
  border-radius: 6px;
  text-decoration: none;
  font-weight: 500;
  transition: background-color 0.2s;
}

.create-post-btn:hover {
  background-color: #218838;
}

.dashboard-stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
  margin-bottom: 2rem;
}

.stat-card {
  background: white;
  padding: 1.5rem;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  text-align: center;
}

.stat-card h3 {
  font-size: 2rem;
  margin: 0 0 0.5rem 0;
  color: #007bff;
}

.stat-card p {
  margin: 0;
  color: #666;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.empty-state h2 {
  color: #666;
  margin-bottom: 1rem;
}

.empty-state p {
  color: #999;
  margin-bottom: 2rem;
}

.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1rem;
  margin-top: 2rem;
}

.pagination-btn {
  padding: 0.5rem 1rem;
  border: 1px solid #ddd;
  background: white;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.2s;
}

.pagination-btn:hover:not(:disabled) {
  background-color: #f8f9fa;
}

.pagination-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.page-info {
  color: #666;
}
```

---

## 9. Testing the Complete Application

### Testing Checklist
1. **Authentication Flow**
   - [ ] User registration with validation
   - [ ] User login with correct credentials
   - [ ] Protected route redirection
   - [ ] Logout functionality

2. **Blog Post Management**
   - [ ] Create new blog post
   - [ ] Edit own blog post
   - [ ] Delete own blog post
   - [ ] View blog posts list
   - [ ] View single blog post

3. **Authorization Testing**
   - [ ] Try to edit another user's post (should fail)
   - [ ] Try to delete another user's post (should fail)
   - [ ] Verify only author can see edit/delete buttons

4. **Comment System**
   - [ ] Add comments to posts
   - [ ] Reply to comments
   - [ ] Edit own comments
   - [ ] Delete own comments
   - [ ] Like/unlike posts and comments

5. **UI/UX Testing**
   - [ ] Responsive design on mobile
   - [ ] Loading states during API calls
   - [ ] Error messages display correctly
   - [ ] Form validation works properly

### Debugging Common Issues
- **CORS errors**: Check backend CORS configuration
- **Authentication failures**: Verify JWT token is being sent
- **Authorization errors**: Check user ID comparison logic
- **Database connection**: Ensure MongoDB is running
- **Environment variables**: Verify all required variables are set

---

## Summary

Today we built a complete blog application with full authentication:

✅ **Backend Models** - User, Post, and Comment models with relationships
✅ **API Controllers** - Complete CRUD operations for all entities
✅ **Authorization** - Users can only modify their own content
✅ **Frontend Integration** - React components consuming API endpoints
✅ **Real-time Updates** - Like/unlike functionality with immediate UI updates
✅ **Comment System** - Nested comments with replies
✅ **Dashboard** - User-specific content management
✅ **Responsive Design** - Mobile-friendly UI components

The application demonstrates a complete full-stack authentication flow with proper authorization, data management, and user experience considerations.

---

## 📋 Checklists

- [ ] Set up backend models (User, Post, Comment) with proper relationships
- [ ] Implement authentication controllers with JWT handling
- [ ] Create post and comment controllers with CRUD operations
- [ ] Set up protected routes with authorization checks
- [ ] Build frontend services for API communication
- [ ] Create React components for blog posts and comments
- [ ] Implement user dashboard for content management
- [ ] Add like/unlike functionality for posts and comments
- [ ] Test authorization (users can only edit their own content)
- [ ] Implement responsive design for mobile devices
- [ ] Add loading states and error handling
- [ ] Test complete application flow end-to-end
- [ ] Verify form validation on both frontend and backend
- [ ] Test pagination for posts and comments
- [ ] Implement proper error messages and user feedback

---

## 🚀 Next Steps

1. **Enhance Features**: Add search functionality, post categories, user profiles
2. **Real-time Updates**: Implement WebSocket for real-time comments and notifications
3. **Media Upload**: Add image upload for post featured images and user avatars
4. **SEO Optimization**: Add meta tags, structured data, and server-side rendering
5. **Performance**: Implement caching, lazy loading, and code splitting
6. **Testing**: Write unit tests and integration tests
7. **Analytics**: Add Google Analytics and user behavior tracking

Tomorrow we'll learn how to deploy this complete application to production platforms like Vercel, Netlify, and Railway!
