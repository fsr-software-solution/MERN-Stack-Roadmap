# Day 4: Simple CRUD Mini Project

## Learning Objectives

By the end of this lesson, you will be able to:
- Build a complete Blog CRUD API from scratch
- Create related models with references between them
- Implement all CRUD operations for multiple resources
- Test API endpoints systematically
- Apply all concepts learned throughout the week

---

## Introduction

Today we'll put everything together by building a complete Blog CRUD API. This project will demonstrate how to create related models, implement proper CRUD operations, and apply all the best practices we've learned about project structure, REST API design, and middleware.

---

## 1. Project Overview

### Project Requirements

We'll build a Blog API with three main resources:
- **Users**: Blog authors with authentication
- **Posts**: Blog posts with content and metadata
- **Comments**: Comments on blog posts

### Features to Implement

1. **User Management**
   - Create user accounts
   - Get user profiles
   - Update user information
   - Delete user accounts

2. **Blog Posts**
   - Create, read, update, delete posts
   - Link posts to authors
   - Tag system for categorization
   - Timestamps for tracking

3. **Comments System**
   - Add comments to posts
   - Link comments to users and posts
   - Delete comments
   - Timestamp tracking

---

## 2. Database Models

### User Model

```javascript
// src/models/User.js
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
    minlength: [6, 'Password must be at least 6 characters'],
    select: false  // Don't include password in queries by default
  },
  bio: {
    type: String,
    maxlength: [500, 'Bio cannot exceed 500 characters'],
    default: ''
  }
}, {
  timestamps: true,
  toJSON: { virtuals: true },
  toObject: { virtuals: true }
});

// Virtual for user's posts
userSchema.virtual('posts', {
  ref: 'Post',
  localField: '_id',
  foreignField: 'author'
});

// Hash password before saving
userSchema.pre('save', async function(next) {
  // Only hash password if it's modified
  if (!this.isModified('password')) return next();
  
  // Hash password with cost of 12
  this.password = await bcrypt.hash(this.password, 12);
  next();
});

// Method to check password
userSchema.methods.comparePassword = async function(candidatePassword) {
  return await bcrypt.compare(candidatePassword, this.password);
};

module.exports = mongoose.model('User', userSchema);
```

### Post Model

```javascript
// src/models/Post.js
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
    required: [true, 'Author is required']
  },
  tags: [{
    type: String,
    trim: true,
    lowercase: true
  }],
  published: {
    type: Boolean,
    default: false
  },
  readTime: {
    type: Number,  // in minutes
    default: 0
  }
}, {
  timestamps: true,
  toJSON: { virtuals: true },
  toObject: { virtuals: true }
});

// Virtual for post's comments
postSchema.virtual('comments', {
  ref: 'Comment',
  localField: '_id',
  foreignField: 'post'
});

// Calculate read time before saving (assuming 200 words per minute)
postSchema.pre('save', function(next) {
  if (this.isModified('content')) {
    const wordCount = this.content.split(/\s+/).length;
    this.readTime = Math.ceil(wordCount / 200);
  }
  next();
});

// Add text search index
postSchema.index({ title: 'text', content: 'text' });

module.exports = mongoose.model('Post', postSchema);
```

### Comment Model

```javascript
// src/models/Comment.js
const mongoose = require('mongoose');

const commentSchema = new mongoose.Schema({
  content: {
    type: String,
    required: [true, 'Comment content is required'],
    trim: true,
    maxlength: [1000, 'Comment cannot exceed 1000 characters']
  },
  author: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: [true, 'Author is required']
  },
  post: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Post',
    required: [true, 'Post is required']
  },
  parentComment: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Comment',
    default: null  // null for top-level comments
  }
}, {
  timestamps: true,
  toJSON: { virtuals: true },
  toObject: { virtuals: true }
});

// Virtual for nested comments (replies)
commentSchema.virtual('replies', {
  ref: 'Comment',
  localField: '_id',
  foreignField: 'parentComment'
});

// Compound index to prevent duplicate comments
commentSchema.index({ author: 1, post: 1, content: 1 }, { unique: true });

module.exports = mongoose.model('Comment', commentSchema);
```

---

## 3. Controllers

### User Controller

```javascript
// src/controllers/userController.js
const User = require('../models/User');
const asyncHandler = require('../middleware/async');

// @desc    Get all users
// @route   GET /api/users
// @access  Public
const getAllUsers = asyncHandler(async (req, res) => {
  const page = parseInt(req.query.page) || 1;
  const limit = parseInt(req.query.limit) || 10;
  const skip = (page - 1) * limit;

  const users = await User.find()
    .select('-password')  // Exclude password
    .skip(skip)
    .limit(limit)
    .sort({ createdAt: -1 });

  const total = await User.countDocuments();

  res.status(200).json({
    success: true,
    count: users.length,
    data: users,
    pagination: {
      page,
      limit,
      total,
      pages: Math.ceil(total / limit)
    }
  });
});

// @desc    Get single user
// @route   GET /api/users/:id
// @access  Public
const getUserById = asyncHandler(async (req, res) => {
  const user = await User.findById(req.params.id)
    .select('-password')
    .populate({
      path: 'posts',
      select: 'title published createdAt readTime'
    });

  if (!user) {
    return res.status(404).json({
      success: false,
      message: 'User not found'
    });
  }

  res.status(200).json({
    success: true,
    data: user
  });
});

// @desc    Create user
// @route   POST /api/users
// @access  Public
const createUser = asyncHandler(async (req, res) => {
  const user = await User.create(req.body);

  // Don't send password back
  user.password = undefined;

  res.status(201).json({
    success: true,
    message: 'User created successfully',
    data: user
  });
});

// @desc    Update user
// @route   PUT /api/users/:id
// @access  Public
const updateUser = asyncHandler(async (req, res) => {
  const { password, ...updateData } = req.body;

  // Don't allow password update through this endpoint
  if (password) {
    return res.status(400).json({
      success: false,
      message: 'Use dedicated endpoint to update password'
    });
  }

  const user = await User.findByIdAndUpdate(
    req.params.id,
    updateData,
    { new: true, runValidators: true }
  ).select('-password');

  if (!user) {
    return res.status(404).json({
      success: false,
      message: 'User not found'
    });
  }

  res.status(200).json({
    success: true,
    message: 'User updated successfully',
    data: user
  });
});

// @desc    Delete user
// @route   DELETE /api/users/:id
// @access  Public
const deleteUser = asyncHandler(async (req, res) => {
  const user = await User.findByIdAndDelete(req.params.id);

  if (!user) {
    return res.status(404).json({
      success: false,
      message: 'User not found'
    });
  }

  // TODO: Also delete user's posts and comments or reassign them

  res.status(200).json({
    success: true,
    message: 'User deleted successfully'
  });
});

module.exports = {
  getAllUsers,
  getUserById,
  createUser,
  updateUser,
  deleteUser
};
```

### Post Controller

```javascript
// src/controllers/postController.js
const Post = require('../models/Post');
const asyncHandler = require('../middleware/async');

// @desc    Get all posts
// @route   GET /api/posts
// @access  Public
const getAllPosts = asyncHandler(async (req, res) => {
  const page = parseInt(req.query.page) || 1;
  const limit = parseInt(req.query.limit) || 10;
  const skip = (page - 1) * limit;

  // Build query
  const query = {};
  
  // Filter by published status
  if (req.query.published !== undefined) {
    query.published = req.query.published === 'true';
  }

  // Filter by author
  if (req.query.author) {
    query.author = req.query.author;
  }

  // Filter by tags
  if (req.query.tags) {
    const tags = req.query.tags.split(',');
    query.tags = { $in: tags };
  }

  // Search functionality
  if (req.query.search) {
    query.$text = { $search: req.query.search };
  }

  const posts = await Post.find(query)
    .populate('author', 'username email')
    .skip(skip)
    .limit(limit)
    .sort({ createdAt: -1 });

  const total = await Post.countDocuments(query);

  res.status(200).json({
    success: true,
    count: posts.length,
    data: posts,
    pagination: {
      page,
      limit,
      total,
      pages: Math.ceil(total / limit)
    }
  });
});

// @desc    Get single post
// @route   GET /api/posts/:id
// @access  Public
const getPostById = asyncHandler(async (req, res) => {
  const post = await Post.findById(req.params.id)
    .populate('author', 'username email bio')
    .populate({
      path: 'comments',
      populate: {
        path: 'author',
        select: 'username'
      }
    });

  if (!post) {
    return res.status(404).json({
      success: false,
      message: 'Post not found'
    });
  }

  res.status(200).json({
    success: true,
    data: post
  });
});

// @desc    Create post
// @route   POST /api/posts
// @access  Public
const createPost = asyncHandler(async (req, res) => {
  // Add author from request body or authenticated user
  const postData = {
    ...req.body,
    author: req.body.author || req.user?.id
  };

  const post = await Post.create(postData);
  
  const populatedPost = await Post.findById(post._id)
    .populate('author', 'username email');

  res.status(201).json({
    success: true,
    message: 'Post created successfully',
    data: populatedPost
  });
});

// @desc    Update post
// @route   PUT /api/posts/:id
// @access  Public
const updatePost = asyncHandler(async (req, res) => {
  const post = await Post.findByIdAndUpdate(
    req.params.id,
    req.body,
    { new: true, runValidators: true }
  ).populate('author', 'username email');

  if (!post) {
    return res.status(404).json({
      success: false,
      message: 'Post not found'
    });
  }

  res.status(200).json({
    success: true,
    message: 'Post updated successfully',
    data: post
  });
});

// @desc    Delete post
// @route   DELETE /api/posts/:id
// @access  Public
const deletePost = asyncHandler(async (req, res) => {
  const post = await Post.findByIdAndDelete(req.params.id);

  if (!post) {
    return res.status(404).json({
      success: false,
      message: 'Post not found'
    });
  }

  // TODO: Also delete all comments on this post

  res.status(200).json({
    success: true,
    message: 'Post deleted successfully'
  });
});

// @desc    Get posts by author
// @route   GET /api/users/:userId/posts
// @access  Public
const getPostsByAuthor = asyncHandler(async (req, res) => {
  const page = parseInt(req.query.page) || 1;
  const limit = parseInt(req.query.limit) || 10;
  const skip = (page - 1) * limit;

  const posts = await Post.find({ author: req.params.userId })
    .populate('author', 'username email')
    .skip(skip)
    .limit(limit)
    .sort({ createdAt: -1 });

  const total = await Post.countDocuments({ author: req.params.userId });

  res.status(200).json({
    success: true,
    count: posts.length,
    data: posts,
    pagination: {
      page,
      limit,
      total,
      pages: Math.ceil(total / limit)
    }
  });
});

module.exports = {
  getAllPosts,
  getPostById,
  createPost,
  updatePost,
  deletePost,
  getPostsByAuthor
};
```

### Comment Controller

```javascript
// src/controllers/commentController.js
const Comment = require('../models/Comment');
const Post = require('../models/Post');
const asyncHandler = require('../middleware/async');

// @desc    Get all comments for a post
// @route   GET /api/posts/:postId/comments
// @access  Public
const getCommentsByPost = asyncHandler(async (req, res) => {
  const page = parseInt(req.query.page) || 1;
  const limit = parseInt(req.query.limit) || 20;
  const skip = (page - 1) * limit;

  // Verify post exists
  const post = await Post.findById(req.params.postId);
  if (!post) {
    return res.status(404).json({
      success: false,
      message: 'Post not found'
    });
  }

  const comments = await Comment.find({ 
    post: req.params.postId,
    parentComment: null  // Only top-level comments
  })
    .populate('author', 'username')
    .populate({
      path: 'replies',
      populate: {
        path: 'author',
        select: 'username'
      }
    })
    .skip(skip)
    .limit(limit)
    .sort({ createdAt: -1 });

  const total = await Comment.countDocuments({ 
    post: req.params.postId,
    parentComment: null 
  });

  res.status(200).json({
    success: true,
    count: comments.length,
    data: comments,
    pagination: {
      page,
      limit,
      total,
      pages: Math.ceil(total / limit)
    }
  });
});

// @desc    Get single comment
// @route   GET /api/comments/:id
// @access  Public
const getCommentById = asyncHandler(async (req, res) => {
  const comment = await Comment.findById(req.params.id)
    .populate('author', 'username email')
    .populate('post', 'title')
    .populate({
      path: 'replies',
      populate: {
        path: 'author',
        select: 'username'
      }
    });

  if (!comment) {
    return res.status(404).json({
      success: false,
      message: 'Comment not found'
    });
  }

  res.status(200).json({
    success: true,
    data: comment
  });
});

// @desc    Create comment
// @route   POST /api/posts/:postId/comments
// @access  Public
const createComment = asyncHandler(async (req, res) => {
  const { content, parentComment } = req.body;

  // Verify post exists
  const post = await Post.findById(req.params.postId);
  if (!post) {
    return res.status(404).json({
      success: false,
      message: 'Post not found'
    });
  }

  // If it's a reply, verify parent comment exists
  if (parentComment) {
    const parent = await Comment.findById(parentComment);
    if (!parent || parent.post.toString() !== req.params.postId) {
      return res.status(400).json({
        success: false,
        message: 'Invalid parent comment'
      });
    }
  }

  const commentData = {
    content,
    author: req.body.author || req.user?.id,
    post: req.params.postId,
    parentComment: parentComment || null
  };

  const comment = await Comment.create(commentData);

  const populatedComment = await Comment.findById(comment._id)
    .populate('author', 'username')
    .populate('parentComment', 'content author');

  res.status(201).json({
    success: true,
    message: 'Comment created successfully',
    data: populatedComment
  });
});

// @desc    Update comment
// @route   PUT /api/comments/:id
// @access  Public
const updateComment = asyncHandler(async (req, res) => {
  const comment = await Comment.findByIdAndUpdate(
    req.params.id,
    { content: req.body.content },  // Only allow content updates
    { new: true, runValidators: true }
  ).populate('author', 'username');

  if (!comment) {
    return res.status(404).json({
      success: false,
      message: 'Comment not found'
    });
  }

  res.status(200).json({
    success: true,
    message: 'Comment updated successfully',
    data: comment
  });
});

// @desc    Delete comment
// @route   DELETE /api/comments/:id
// @access  Public
const deleteComment = asyncHandler(async (req, res) => {
  const comment = await Comment.findByIdAndDelete(req.params.id);

  if (!comment) {
    return res.status(404).json({
      success: false,
      message: 'Comment not found'
    });
  }

  // TODO: Also delete all replies to this comment or reassign them

  res.status(200).json({
    success: true,
    message: 'Comment deleted successfully'
  });
});

module.exports = {
  getCommentsByPost,
  getCommentById,
  createComment,
  updateComment,
  deleteComment
};
```

---

## 4. Routes

### User Routes

```javascript
// src/routes/userRoutes.js
const express = require('express');
const router = express.Router();
const {
  getAllUsers,
  getUserById,
  createUser,
  updateUser,
  deleteUser
} = require('../controllers/userController');

// User CRUD routes
router.route('/')
  .get(getAllUsers)
  .post(createUser);

router.route('/:id')
  .get(getUserById)
  .put(updateUser)
  .delete(deleteUser);

// Nested route for user's posts
router.use('/:userId/posts', require('./postRoutes'));

module.exports = router;
```

### Post Routes

```javascript
// src/routes/postRoutes.js
const express = require('express');
const router = express.Router();
const {
  getAllPosts,
  getPostById,
  createPost,
  updatePost,
  deletePost,
  getPostsByAuthor
} = require('../controllers/postController');

// Post CRUD routes
router.route('/')
  .get(getAllPosts)
  .post(createPost);

router.route('/:id')
  .get(getPostById)
  .put(updatePost)
  .delete(deletePost);

// Nested route for post comments
router.use('/:postId/comments', require('./commentRoutes'));

module.exports = router;
```

### Comment Routes

```javascript
// src/routes/commentRoutes.js
const express = require('express');
const router = express.Router();
const {
  getCommentsByPost,
  getCommentById,
  createComment,
  updateComment,
  deleteComment
} = require('../controllers/commentController');

// Comments for specific post
router.route('/')
  .get(getCommentsByPost)
  .post(createComment);

// Individual comment operations
router.route('/:id')
  .get(getCommentById)
  .put(updateComment)
  .delete(deleteComment);

module.exports = router;
```

---

## 5. Validation Middleware

```javascript
// src/middleware/validation.js
const { body, param, validationResult } = require('express-validator');

// User validation
const validateUser = [
  body('username')
    .isLength({ min: 3, max: 30 })
    .withMessage('Username must be between 3 and 30 characters')
    .matches(/^[a-zA-Z0-9_]+$/)
    .withMessage('Username can only contain letters, numbers, and underscores'),
  
  body('email')
    .isEmail()
    .withMessage('Please provide a valid email')
    .normalizeEmail(),
  
  body('password')
    .isLength({ min: 6 })
    .withMessage('Password must be at least 6 characters'),
  
  body('bio')
    .optional()
    .isLength({ max: 500 })
    .withMessage('Bio cannot exceed 500 characters'),
  
  handleValidationErrors
];

// Post validation
const validatePost = [
  body('title')
    .isLength({ min: 1, max: 100 })
    .withMessage('Title must be between 1 and 100 characters')
    .trim(),
  
  body('content')
    .isLength({ min: 10 })
    .withMessage('Content must be at least 10 characters')
    .trim(),
  
  body('author')
    .isMongoId()
    .withMessage('Invalid author ID'),
  
  body('tags')
    .optional()
    .isArray()
    .withMessage('Tags must be an array'),
  
  body('tags.*')
    .optional()
    .isLength({ min: 1, max: 20 })
    .withMessage('Each tag must be between 1 and 20 characters'),
  
  body('published')
    .optional()
    .isBoolean()
    .withMessage('Published must be a boolean'),
  
  handleValidationErrors
];

// Comment validation
const validateComment = [
  body('content')
    .isLength({ min: 1, max: 1000 })
    .withMessage('Comment must be between 1 and 1000 characters')
    .trim(),
  
  body('author')
    .isMongoId()
    .withMessage('Invalid author ID'),
  
  body('parentComment')
    .optional()
    .isMongoId()
    .withMessage('Invalid parent comment ID'),
  
  handleValidationErrors
];

// MongoDB ID validation
const validateMongoId = (paramName = 'id') => [
  param(paramName)
    .isMongoId()
    .withMessage(`Invalid ${paramName}`),
  handleValidationErrors
];

// Error handler for validation
function handleValidationErrors(req, res, next) {
  const errors = validationResult(req);
  if (!errors.isEmpty()) {
    return res.status(400).json({
      success: false,
      message: 'Validation failed',
      errors: errors.array().map(error => ({
        field: error.param,
        message: error.msg,
        value: error.value
      }))
    });
  }
  next();
}

module.exports = {
  validateUser,
  validatePost,
  validateComment,
  validateMongoId
};
```

---

## 6. Updated Main App File

```javascript
// src/app.js
require('dotenv').config();
const express = require('express');
const mongoose = require('mongoose');
const path = require('path');

// Security middleware
const helmet = require('helmet');
const cors = require('cors');

// Performance middleware
const compression = require('compression');
const morgan = require('morgan');

// Custom middleware
const errorHandler = require('./middleware/errorHandler');
const notFound = require('./middleware/notFound');
const rateLimiter = require('./middleware/rateLimiter');
const logger = require('./middleware/logger');

// Routes
const userRoutes = require('./routes/userRoutes');
const postRoutes = require('./routes/postRoutes');
const commentRoutes = require('./routes/commentRoutes');

const app = express();

// Trust proxy for rate limiting
app.set('trust proxy', 1);

// Security middleware
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      scriptSrc: ["'self'"],
      imgSrc: ["'self'", "data:", "https:"]
    }
  }
}));

app.use(cors({
  origin: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000'],
  credentials: true
}));

// Rate limiting
app.use(rateLimiter(100, 15 * 60 * 1000)); // 100 requests per 15 minutes

// Body parsing middleware
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true }));

// Performance middleware
app.use(compression());

// Logging middleware
if (process.env.NODE_ENV === 'development') {
  app.use(morgan('dev'));
} else {
  app.use(logger);
}

// Static files
app.use(express.static(path.join(__dirname, '../public')));

// API routes
app.use('/api/users', userRoutes);
app.use('/api/posts', postRoutes);
app.use('/api/comments', commentRoutes);

// Health check endpoint
app.get('/api/health', (req, res) => {
  res.status(200).json({
    success: true,
    message: 'Blog API is running',
    version: '1.0.0',
    timestamp: new Date().toISOString(),
    environment: process.env.NODE_ENV || 'development'
  });
});

// API documentation endpoint
app.get('/api/docs', (req, res) => {
  res.json({
    success: true,
    message: 'Blog API Documentation',
    endpoints: {
      users: {
        'GET /api/users': 'Get all users',
        'GET /api/users/:id': 'Get single user',
        'POST /api/users': 'Create user',
        'PUT /api/users/:id': 'Update user',
        'DELETE /api/users/:id': 'Delete user'
      },
      posts: {
        'GET /api/posts': 'Get all posts',
        'GET /api/posts/:id': 'Get single post',
        'POST /api/posts': 'Create post',
        'PUT /api/posts/:id': 'Update post',
        'DELETE /api/posts/:id': 'Delete post'
      },
      comments: {
        'GET /api/posts/:postId/comments': 'Get comments for post',
        'POST /api/posts/:postId/comments': 'Create comment',
        'GET /api/comments/:id': 'Get single comment',
        'PUT /api/comments/:id': 'Update comment',
        'DELETE /api/comments/:id': 'Delete comment'
      }
    }
  });
});

// 404 handler
app.use(notFound);

// Global error handler
app.use(errorHandler);

// Database connection
mongoose.connect(process.env.MONGODB_URI)
  .then(() => console.log('Connected to MongoDB'))
  .catch(err => console.error('MongoDB connection error:', err));

module.exports = app;
```

---

## 7. Testing the API

### Test with Postman/Thunder Client

#### **1. Create a User**
```http
POST http://localhost:5000/api/users
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "password123",
  "bio": "Passionate writer and tech enthusiast"
}
```

#### **2. Create a Post**
```http
POST http://localhost:5000/api/posts
Content-Type: application/json

{
  "title": "Getting Started with Node.js",
  "content": "Node.js is a powerful JavaScript runtime built on Chrome's V8 JavaScript engine. It allows developers to run JavaScript on the server-side, opening up a world of possibilities for web development...",
  "author": "USER_ID_FROM_STEP_1",
  "tags": ["nodejs", "javascript", "backend"],
  "published": true
}
```

#### **3. Add a Comment**
```http
POST http://localhost:5000/api/posts/POST_ID_FROM_STEP_2/comments
Content-Type: application/json

{
  "content": "Great article! This really helped me understand Node.js better.",
  "author": "USER_ID_FROM_STEP_1"
}
```

#### **4. Get All Posts with Filters**
```http
GET http://localhost:5000/api/posts?published=true&page=1&limit=5&tags=nodejs
```

#### **5. Get Post with Comments**
```http
GET http://localhost:5000/api/posts/POST_ID_FROM_STEP_2
```

#### **6. Search Posts**
```http
GET http://localhost:5000/api/posts?search=Node.js
```

### Test All CRUD Operations

Create a comprehensive test checklist:

```javascript
// tests/api.test.js (Example test structure)
describe('Blog API Tests', () => {
  let userId, postId, commentId;

  // User Tests
  describe('Users', () => {
    test('POST /api/users - Create user', async () => { /* ... */ });
    test('GET /api/users - Get all users', async () => { /* ... */ });
    test('GET /api/users/:id - Get single user', async () => { /* ... */ });
    test('PUT /api/users/:id - Update user', async () => { /* ... */ });
    test('DELETE /api/users/:id - Delete user', async () => { /* ... */ });
  });

  // Post Tests
  describe('Posts', () => {
    test('POST /api/posts - Create post', async () => { /* ... */ });
    test('GET /api/posts - Get all posts', async () => { /* ... */ });
    test('GET /api/posts/:id - Get single post', async () => { /* ... */ });
    test('PUT /api/posts/:id - Update post', async () => { /* ... */ });
    test('DELETE /api/posts/:id - Delete post', async () => { /* ... */ });
  });

  // Comment Tests
  describe('Comments', () => {
    test('POST /api/posts/:postId/comments - Create comment', async () => { /* ... */ });
    test('GET /api/posts/:postId/comments - Get post comments', async () => { /* ... */ });
    test('PUT /api/comments/:id - Update comment', async () => { /* ... */ });
    test('DELETE /api/comments/:id - Delete comment', async () => { /* ... */ });
  });
});
```

---

## 8. Project Structure

Final project structure should look like this:

```
blog-api/
├── src/
│   ├── controllers/
│   │   ├── userController.js
│   │   ├── postController.js
│   │   └── commentController.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Post.js
│   │   └── Comment.js
│   ├── routes/
│   │   ├── userRoutes.js
│   │   ├── postRoutes.js
│   │   └── commentRoutes.js
│   ├── middleware/
│   │   ├── auth.js
│   │   ├── errorHandler.js
│   │   ├── logger.js
│   │   ├── notFound.js
│   │   ├── rateLimiter.js
│   │   ├── validation.js
│   │   └── async.js
│   ├── utils/
│   │   └── helpers.js
│   ├── config/
│   │   └── database.js
│   └── app.js
├── tests/
│   ├── api.test.js
│   └── middleware.test.js
├── .env
├── .env.example
├── .gitignore
├── package.json
├── server.js
└── README.md
```

---

## 9. Common Issues and Solutions

### Issue: Population Not Working
**Problem**: Related data not showing up in queries
**Solution**: Ensure you're using `.populate()` and the field names match

### Issue: Validation Errors
**Problem**: Data not being validated properly
**Solution**: Check validation middleware order and error handling

### Issue: CORS Errors
**Problem**: Frontend can't access the API
**Solution**: Configure CORS with correct origins and credentials

### Issue: Rate Limiting Too Strict
**Problem**: Legitimate requests being blocked
**Solution**: Adjust rate limits based on your application needs

---

## 📝 Checklists

- [ ] **Project Structure Complete**: All folders and files created according to best practices
- [ ] **Database Models Defined**: User, Post, and Comment models with proper relationships
- [ ] **CRUD Operations Implemented**: All create, read, update, delete operations for all models
- [ ] **Controllers Created**: Business logic separated into controller functions
- [ ] **Routes Configured**: RESTful routes with proper HTTP methods
- [ ] **Validation Added**: Input validation for all API endpoints
- [ ] **Error Handling**: Comprehensive error handling with meaningful messages
- [ ] **Security Middleware**: Helmet, CORS, and rate limiting implemented
- [ ] **Population Working**: Related data properly populated in queries
- [ ] **API Tested**: All endpoints tested with Postman or similar tool
- [ ] **Documentation**: API endpoints documented and accessible
- [ ] **Environment Variables**: Proper configuration with .env files
- [ ] **Database Connection**: MongoDB connection working correctly
- [ ] **Pagination**: Implemented for list endpoints
- [ ] **Search Functionality**: Text search working for posts
- [ ] **Nested Comments**: Reply system working correctly

---

## 🎯 Summary

Congratulations! You've built a complete Blog CRUD API that demonstrates all the concepts we've learned this week:

- **Project Structure**: Organized, scalable backend architecture
- **REST API Design**: Proper HTTP methods, status codes, and routing
- **Middleware**: Security, logging, validation, and error handling
- **Database Design**: Related models with proper relationships
- **CRUD Operations**: Complete create, read, update, delete functionality
- **Testing**: Systematic testing of all API endpoints

This project serves as a solid foundation for building more complex applications and integrating with frontend frameworks in the coming weeks!

**Next Up**: Next week we'll dive into authentication, JWT tokens, and connecting our frontend to this backend API!
