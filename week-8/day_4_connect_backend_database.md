# Day 4: Connect Backend to Database

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Connect Node.js + Express server to MongoDB database
- Create Mongoose schemas and models
- Build a complete CRUD API with database operations
- Implement proper error handling for database operations
- Structure a backend project with proper organization
- Test API endpoints with real database interactions

---

## 📚 Bringing It All Together

### What We've Learned So Far

1. **Day 1**: MongoDB Basics - Database operations with mongosh
2. **Day 2**: Node.js + Mongoose - Connecting to MongoDB programmatically
3. **Day 3**: Express.js - Building web servers and APIs

### Today's Goal

Combine all technologies to create a **complete backend API** that:
- Uses Express.js for routing and middleware
- Connects to MongoDB with Mongoose
- Performs CRUD operations on a real database
- Follows proper project structure and best practices

---

## 🏗️ Project Structure

### Complete Backend Structure

```
mern-backend/
├── controllers/          # Route handlers
│   ├── userController.js
│   └── postController.js
├── models/              # Mongoose schemas
│   ├── User.js
│   └── Post.js
├── routes/              # Express routes
│   ├── userRoutes.js
│   └── postRoutes.js
├── config/              # Configuration files
│   └── db.js
├── middleware/          # Custom middleware
│   └── errorHandler.js
├── utils/               # Utility functions
│   └── asyncHandler.js
├── .env                 # Environment variables
├── .gitignore
├── package.json
└── server.js            # Main server file
```

---

## 🛠️ Setting Up the Complete Project

### Step 1: Initialize Project

```bash
# Create project directory
mkdir mern-backend
cd mern-backend

# Initialize npm project
npm init -y

# Install dependencies
npm install express mongoose dotenv cors helmet morgan

# Install development dependencies
npm install --save-dev nodemon
```

### Step 2: Configure package.json

```json
{
  "name": "mern-backend",
  "version": "1.0.0",
  "description": "Complete MERN backend API",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^7.5.0",
    "dotenv": "^16.3.1",
    "cors": "^2.8.5",
    "helmet": "^7.0.0",
    "morgan": "^1.10.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
```

### Step 3: Create Environment Variables

```bash
# .env file
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/mern_app
```

### Step 4: Create .gitignore

```
# Dependencies
node_modules

# Environment variables
.env

# Logs
logs
*.log

# Runtime data
pids
*.pid
*.seed
*.pid.lock
```

---

## 🔗 Database Connection

### Database Configuration

```javascript
// config/db.js
const mongoose = require('mongoose');

const connectDB = async () => {
  try {
    const conn = await mongoose.connect(process.env.MONGODB_URI, {
      useNewUrlParser: true,
      useUnifiedTopology: true,
    });

    console.log(`✅ MongoDB Connected: ${conn.connection.host}`);
    console.log(`📊 Database: ${conn.connection.name}`);
  } catch (error) {
    console.error('❌ Database connection error:', error.message);
    process.exit(1);
  }
};

// Handle connection events
mongoose.connection.on('connected', () => {
  console.log('🔗 Mongoose connected to MongoDB');
});

mongoose.connection.on('error', (err) => {
  console.error('❌ Mongoose connection error:', err);
});

mongoose.connection.on('disconnected', () => {
  console.log('🔌 Mongoose disconnected from MongoDB');
});

module.exports = connectDB;
```

---

## 📋 Create Models

### User Model

```javascript
// models/User.js
const mongoose = require('mongoose');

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
    match: [/\S+@\S+\.\S+/, 'Please enter a valid email']
  },
  password: {
    type: String,
    required: [true, 'Password is required'],
    minlength: [6, 'Password must be at least 6 characters']
  },
  profile: {
    firstName: {
      type: String,
      required: [true, 'First name is required']
    },
    lastName: {
      type: String,
      required: [true, 'Last name is required']
    },
    bio: {
      type: String,
      maxlength: [500, 'Bio cannot exceed 500 characters']
    },
    avatar: {
      type: String,
      default: ''
    }
  },
  skills: [{
    type: String,
    enum: ['JavaScript', 'React', 'Node.js', 'MongoDB', 'CSS', 'HTML', 'TypeScript', 'Vue.js']
  }],
  isActive: {
    type: Boolean,
    default: true
  }
}, {
  timestamps: true,
  toJSON: { virtuals: true },
  toObject: { virtuals: true }
});

// Virtual for full name
userSchema.virtual('fullName').get(function() {
  return `${this.profile.firstName} ${this.profile.lastName}`;
});

// Virtual for posts count (will be populated later)
userSchema.virtual('postsCount', {
  ref: 'Post',
  localField: '_id',
  foreignField: 'author',
  count: true
});

// Index for better query performance
userSchema.index({ username: 1 });
userSchema.index({ email: 1 });

const User = mongoose.model('User', userSchema);

module.exports = User;
```

### Post Model

```javascript
// models/Post.js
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
  category: {
    type: String,
    enum: ['Technology', 'Programming', 'Tutorial', 'News', 'Opinion'],
    default: 'Technology'
  },
  published: {
    type: Boolean,
    default: false
  },
  likes: [{
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User'
  }],
  comments: [{
    author: {
      type: mongoose.Schema.Types.ObjectId,
      ref: 'User',
      required: true
    },
    content: {
      type: String,
      required: true,
      maxlength: [500, 'Comment cannot exceed 500 characters']
    },
    createdAt: {
      type: Date,
      default: Date.now
    }
  }]
}, {
  timestamps: true,
  toJSON: { virtuals: true },
  toObject: { virtuals: true }
});

// Virtual for comments count
postSchema.virtual('commentsCount').get(function() {
  return this.comments.length;
});

// Virtual for likes count
postSchema.virtual('likesCount').get(function() {
  return this.likes.length;
});

// Index for better query performance
postSchema.index({ title: 'text', content: 'text' });
postSchema.index({ author: 1 });
postSchema.index({ tags: 1 });
postSchema.index({ createdAt: -1 });

const Post = mongoose.model('Post', postSchema);

module.exports = Post;
```

---

## 🎮 Create Controllers

### User Controller

```javascript
// controllers/userController.js
const User = require('../models/User');
const asyncHandler = require('../utils/asyncHandler');

// @desc    Get all users
// @route   GET /api/users
// @access  Public
const getUsers = asyncHandler(async (req, res) => {
  const { page = 1, limit = 10, search } = req.query;
  
  // Build query
  const query = {};
  if (search) {
    query.$or = [
      { username: { $regex: search, $options: 'i' } },
      { 'profile.firstName': { $regex: search, $options: 'i' } },
      { 'profile.lastName': { $regex: search, $options: 'i' } }
    ];
  }

  const users = await User.find(query)
    .select('-password')
    .limit(limit * 1)
    .skip((page - 1) * limit)
    .sort({ createdAt: -1 });

  const total = await User.countDocuments(query);

  res.status(200).json({
    success: true,
    count: users.length,
    total,
    pages: Math.ceil(total / limit),
    currentPage: page,
    data: users
  });
});

// @desc    Get single user
// @route   GET /api/users/:id
// @access  Public
const getUser = asyncHandler(async (req, res) => {
  const user = await User.findById(req.params.id)
    .select('-password')
    .populate('postsCount');

  if (!user) {
    return res.status(404).json({
      success: false,
      error: 'User not found'
    });
  }

  res.status(200).json({
    success: true,
    data: user
  });
});

// @desc    Create new user
// @route   POST /api/users
// @access  Public
const createUser = asyncHandler(async (req, res) => {
  const { username, email, password, profile, skills } = req.body;

  // Check if user already exists
  const existingUser = await User.findOne({
    $or: [{ email }, { username }]
  });

  if (existingUser) {
    return res.status(400).json({
      success: false,
      error: 'User with this email or username already exists'
    });
  }

  const user = await User.create({
    username,
    email,
    password,
    profile,
    skills
  });

  // Remove password from response
  user.password = undefined;

  res.status(201).json({
    success: true,
    data: user
  });
});

// @desc    Update user
// @route   PUT /api/users/:id
// @access  Public
const updateUser = asyncHandler(async (req, res) => {
  const { profile, skills, isActive } = req.body;

  const user = await User.findByIdAndUpdate(
    req.params.id,
    { profile, skills, isActive },
    {
      new: true,
      runValidators: true
    }
  ).select('-password');

  if (!user) {
    return res.status(404).json({
      success: false,
      error: 'User not found'
    });
  }

  res.status(200).json({
    success: true,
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
      error: 'User not found'
    });
  }

  // Also delete user's posts
  await Post.deleteMany({ author: req.params.id });

  res.status(200).json({
    success: true,
    message: 'User and associated posts deleted successfully'
  });
});

module.exports = {
  getUsers,
  getUser,
  createUser,
  updateUser,
  deleteUser
};
```

### Post Controller

```javascript
// controllers/postController.js
const Post = require('../models/Post');
const User = require('../models/User');
const asyncHandler = require('../utils/asyncHandler');

// @desc    Get all posts
// @route   GET /api/posts
// @access  Public
const getPosts = asyncHandler(async (req, res) => {
  const { 
    page = 1, 
    limit = 10, 
    search, 
    author, 
    tags, 
    category,
    published 
  } = req.query;

  // Build query
  const query = {};
  
  if (search) {
    query.$text = { $search: search };
  }
  
  if (author) {
    query.author = author;
  }
  
  if (tags) {
    query.tags = { $in: tags.split(',') };
  }
  
  if (category) {
    query.category = category;
  }
  
  if (published !== undefined) {
    query.published = published === 'true';
  }

  const posts = await Post.find(query)
    .populate('author', 'username profile.firstName profile.lastName')
    .limit(limit * 1)
    .skip((page - 1) * limit)
    .sort({ createdAt: -1 });

  const total = await Post.countDocuments(query);

  res.status(200).json({
    success: true,
    count: posts.length,
    total,
    pages: Math.ceil(total / limit),
    currentPage: page,
    data: posts
  });
});

// @desc    Get single post
// @route   GET /api/posts/:id
// @access  Public
const getPost = asyncHandler(async (req, res) => {
  const post = await Post.findById(req.params.id)
    .populate('author', 'username profile.firstName profile.lastName')
    .populate('comments.author', 'username profile.firstName profile.lastName');

  if (!post) {
    return res.status(404).json({
      success: false,
      error: 'Post not found'
    });
  }

  res.status(200).json({
    success: true,
    data: post
  });
});

// @desc    Create new post
// @route   POST /api/posts
// @access  Public
const createPost = asyncHandler(async (req, res) => {
  const { title, content, author, tags, category, published } = req.body;

  // Verify author exists
  const user = await User.findById(author);
  if (!user) {
    return res.status(400).json({
      success: false,
      error: 'Invalid author ID'
    });
  }

  const post = await Post.create({
    title,
    content,
    author,
    tags,
    category,
    published
  });

  const populatedPost = await Post.findById(post._id)
    .populate('author', 'username profile.firstName profile.lastName');

  res.status(201).json({
    success: true,
    data: populatedPost
  });
});

// @desc    Update post
// @route   PUT /api/posts/:id
// @access  Public
const updatePost = asyncHandler(async (req, res) => {
  const { title, content, tags, category, published } = req.body;

  const post = await Post.findByIdAndUpdate(
    req.params.id,
    { title, content, tags, category, published },
    {
      new: true,
      runValidators: true
    }
  ).populate('author', 'username profile.firstName profile.lastName');

  if (!post) {
    return res.status(404).json({
      success: false,
      error: 'Post not found'
    });
  }

  res.status(200).json({
    success: true,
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
      error: 'Post not found'
    });
  }

  res.status(200).json({
    success: true,
    message: 'Post deleted successfully'
  });
});

// @desc    Add comment to post
// @route   POST /api/posts/:id/comments
// @access  Public
const addComment = asyncHandler(async (req, res) => {
  const { author, content } = req.body;

  // Verify author exists
  const user = await User.findById(author);
  if (!user) {
    return res.status(400).json({
      success: false,
      error: 'Invalid author ID'
    });
  }

  const post = await Post.findById(req.params.id);
  if (!post) {
    return res.status(404).json({
      success: false,
      error: 'Post not found'
    });
  }

  post.comments.push({ author, content });
  await post.save();

  const updatedPost = await Post.findById(post._id)
    .populate('comments.author', 'username profile.firstName profile.lastName');

  res.status(201).json({
    success: true,
    data: updatedPost.comments[updatedPost.comments.length - 1]
  });
});

module.exports = {
  getPosts,
  getPost,
  createPost,
  updatePost,
  deletePost,
  addComment
};
```

---

## 🛣️ Create Routes

### User Routes

```javascript
// routes/userRoutes.js
const express = require('express');
const router = express.Router();
const {
  getUsers,
  getUser,
  createUser,
  updateUser,
  deleteUser
} = require('../controllers/userController');

router.route('/')
  .get(getUsers)
  .post(createUser);

router.route('/:id')
  .get(getUser)
  .put(updateUser)
  .delete(deleteUser);

module.exports = router;
```

### Post Routes

```javascript
// routes/postRoutes.js
const express = require('express');
const router = express.Router();
const {
  getPosts,
  getPost,
  createPost,
  updatePost,
  deletePost,
  addComment
} = require('../controllers/postController');

router.route('/')
  .get(getPosts)
  .post(createPost);

router.route('/:id')
  .get(getPost)
  .put(updatePost)
  .delete(deletePost);

router.route('/:id/comments')
  .post(addComment);

module.exports = router;
```

---

## 🔧 Utility Functions

### Async Handler

```javascript
// utils/asyncHandler.js
const asyncHandler = (fn) => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next);
};

module.exports = asyncHandler;
```

### Error Handler

```javascript
// middleware/errorHandler.js
const errorHandler = (err, req, res, next) => {
  let error = { ...err };
  error.message = err.message;

  // Log error
  console.error(err);

  // Mongoose bad ObjectId
  if (err.name === 'CastError') {
    const message = 'Resource not found';
    error = { message, statusCode: 404 };
  }

  // Mongoose duplicate key
  if (err.code === 11000) {
    const message = 'Duplicate field value entered';
    error = { message, statusCode: 400 };
  }

  // Mongoose validation error
  if (err.name === 'ValidationError') {
    const message = Object.values(err.errors).map(val => val.message).join(', ');
    error = { message, statusCode: 400 };
  }

  res.status(error.statusCode || 500).json({
    success: false,
    error: error.message || 'Server Error'
  });
};

module.exports = errorHandler;
```

---

## 🖥️ Main Server File

```javascript
// server.js
require('dotenv').config();
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const morgan = require('morgan');
const connectDB = require('./config/db');
const errorHandler = require('./middleware/errorHandler');

// Import routes
const userRoutes = require('./routes/userRoutes');
const postRoutes = require('./routes/postRoutes');

// Connect to database
connectDB();

const app = express();
const PORT = process.env.PORT || 5000;

// Middleware
app.use(helmet()); // Security headers
app.use(cors()); // Enable CORS
app.use(morgan('combined')); // HTTP request logger
app.use(express.json()); // Parse JSON bodies
app.use(express.urlencoded({ extended: true })); // Parse URL-encoded bodies

// Health check endpoint
app.get('/health', (req, res) => {
  res.status(200).json({
    success: true,
    message: 'Server is running',
    timestamp: new Date().toISOString()
  });
});

// API routes
app.use('/api/users', userRoutes);
app.use('/api/posts', postRoutes);

// 404 handler
app.use('*', (req, res) => {
  res.status(404).json({
    success: false,
    error: 'Route not found'
  });
});

// Error handling middleware (must be last)
app.use(errorHandler);

// Start server
app.listen(PORT, () => {
  console.log(`🚀 Server running in ${process.env.NODE_ENV} mode on port ${PORT}`);
  console.log(`📊 Health check: http://localhost:${PORT}/health`);
});

// Handle unhandled promise rejections
process.on('unhandledRejection', (err, promise) => {
  console.error(`❌ Unhandled Rejection: ${err.message}`);
  // Close server & exit process
  server.close(() => process.exit(1));
});

// Handle uncaught exceptions
process.on('uncaughtException', (err) => {
  console.error(`❌ Uncaught Exception: ${err.message}`);
  process.exit(1);
});
```

---

## 🧪 Testing the Complete API

### Start the Server

```bash
# Make sure MongoDB is running
# Start the development server
npm run dev
```

### Test with curl Commands

```bash
# Health check
curl http://localhost:5000/health

# Create a user
curl -X POST http://localhost:5000/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "username": "johndoe",
    "email": "john@example.com",
    "password": "password123",
    "profile": {
      "firstName": "John",
      "lastName": "Doe",
      "bio": "Full-stack developer"
    },
    "skills": ["JavaScript", "React", "Node.js"]
  }'

# Get all users
curl http://localhost:5000/api/users

# Get single user
curl http://localhost:5000/api/users/[USER_ID]

# Create a post
curl -X POST http://localhost:5000/api/posts \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Getting Started with MERN",
    "content": "The MERN stack is a powerful combination of MongoDB, Express, React, and Node.js...",
    "author": "[USER_ID]",
    "tags": ["mern", "javascript", "webdev"],
    "category": "Tutorial",
    "published": true
  }'

# Get all posts
curl http://localhost:5000/api/posts

# Get posts by author
curl "http://localhost:5000/api/posts?author=[USER_ID]"

# Add comment to post
curl -X POST http://localhost:5000/api/posts/[POST_ID]/comments \
  -H "Content-Type: application/json" \
  -d '{
    "author": "[USER_ID]",
    "content": "Great article! Very helpful for beginners."
  }'
```

---

## 🎯 Complete CRUD Operations Summary

### Users API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users` | Get all users (with pagination, search) |
| GET | `/api/users/:id` | Get single user by ID |
| POST | `/api/users` | Create new user |
| PUT | `/api/users/:id` | Update user |
| DELETE | `/api/users/:id` | Delete user and associated posts |

### Posts API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/posts` | Get all posts (with filters, pagination) |
| GET | `/api/posts/:id` | Get single post by ID |
| POST | `/api/posts` | Create new post |
| PUT | `/api/posts/:id` | Update post |
| DELETE | `/api/posts/:id` | Delete post |
| POST | `/api/posts/:id/comments` | Add comment to post |

---

## 🔍 Advanced Features Implemented

### 1. **Pagination**
```javascript
// Query parameters: ?page=1&limit=10
const page = parseInt(req.query.page) || 1;
const limit = parseInt(req.query.limit) || 10;
const skip = (page - 1) * limit;
```

### 2. **Search Functionality**
```javascript
// Text search across multiple fields
if (search) {
  query.$text = { $search: search };
}
```

### 3. **Population**
```javascript
// Automatically populate related data
.populate('author', 'username profile.firstName profile.lastName')
```

### 4. **Error Handling**
```javascript
// Comprehensive error handling for all scenarios
const errorHandler = (err, req, res, next) => {
  // Handle different types of errors
};
```

### 5. **Validation**
```javascript
// Schema validation with custom error messages
username: {
  type: String,
  required: [true, 'Username is required'],
  minlength: [3, 'Username must be at least 3 characters']
}
```

---

## 🎯 Key Takeaways

1. **Complete Integration**: Successfully combined MongoDB, Mongoose, Node.js, and Express.js
2. **Proper Structure**: Organized code with controllers, models, routes, and middleware
3. **CRUD Operations**: Implemented full Create, Read, Update, Delete functionality
4. **Error Handling**: Comprehensive error handling for database and validation errors
5. **Advanced Features**: Pagination, search, population, and filtering
6. **Best Practices**: Environment variables, security middleware, logging
7. **Real-world Ready**: Production-ready structure and error handling

---

## ✅ Checklists

- [ ] **Set up complete project structure** with all necessary folders
- [ ] **Configure environment variables** for database connection and server settings
- [ ] **Create database connection** with proper error handling
- [ ] **Define User and Post models** with validation and relationships
- [ ] **Implement user controllers** with all CRUD operations
- [ ] **Implement post controllers** with advanced features
- [ ] **Create Express routes** for both users and posts
- [ ] **Set up middleware** for security, CORS, logging, and error handling
- [ ] **Build main server file** with proper startup and shutdown handling
- [ ] **Test all API endpoints** using curl or Postman
- [ ] **Verify database operations** by checking MongoDB directly
- [ ] **Test error scenarios** like invalid IDs, validation errors, etc.
- [ ] **Experiment with advanced features** like pagination, search, and filtering
- [ ] **Review code organization** and understand the MVC pattern
- [ ] **Understand the complete data flow** from request to database response

---

## 🚀 What's Next?

Congratulations! You've built a complete backend API using the full MERN stack. You now have:

- ✅ **MongoDB** for data storage
- ✅ **Express.js** for API routing and middleware
- ✅ **Node.js** for server-side JavaScript
- ✅ **Mongoose** for database modeling

**Next Week**: We'll dive into **Advanced Backend Development** including:
- REST API best practices
- Advanced middleware
- Authentication and JWT
- Security best practices
- Deployment strategies

You're ready to connect this backend to a React frontend and build full-stack applications!

---

## 💡 Additional Resources

- [Mongoose Population Guide](https://mongoosejs.com/docs/populate.html)
- [Express.js Best Practices](https://expressjs.com/en/advanced/best-practice-performance.html)
- [MongoDB Indexing Guide](https://docs.mongodb.com/manual/indexes/)
- [REST API Design Guide](https://restfulapi.net/)
- [Node.js Error Handling Best Practices](https://joyent.com/node-js/production/design/errors)
