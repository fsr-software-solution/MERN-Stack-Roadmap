# Day 2: REST API Design

## Learning Objectives

By the end of this lesson, you will be able to:
- Understand REST principles and best practices
- Design RESTful routes using proper HTTP methods
- Implement appropriate HTTP status codes
- Build complete CRUD operations for your API
- Test API endpoints effectively

---

## Introduction

REST (Representational State Transfer) is an architectural style for designing networked applications. Today, we'll learn how to design and implement RESTful APIs that are clean, scalable, and follow industry standards.

---

## 1. Understanding REST Principles

### What is REST?

REST is a set of architectural constraints, not a protocol or standard. When an API is designed following REST principles, it's called "RESTful."

### Key REST Principles

#### **1. Client-Server Architecture**
- Client and server are separate concerns
- Server provides resources, client consumes them
- Allows for independent evolution of each component

#### **2. Statelessness**
- Each request from client contains all information needed
- Server doesn't store client session state
- Simplifies server design and improves scalability

#### **3. Cacheability**
- Responses should define themselves as cacheable or not
- Improves performance and reduces server load

#### **4. Uniform Interface**
- Standardized interface between components
- Makes the system simpler and more decoupled

#### **5. Layered System**
- Architecture can be composed of multiple layers
- Each layer only sees the layer it interacts with

---

## 2. HTTP Methods and Their Meanings

### Common HTTP Methods

| Method | Operation | Idempotent | Safe | Description |
|--------|-----------|------------|------|-------------|
| **GET** | Read | ✅ | ✅ | Retrieve resource data |
| **POST** | Create | ❌ | ❌ | Create new resource |
| **PUT** | Update/Replace | ✅ | ❌ | Update entire resource |
| **PATCH** | Partial Update | ❌ | ❌ | Update part of resource |
| **DELETE** | Delete | ✅ | ❌ | Remove resource |

### Understanding Idempotency

- **Idempotent**: Multiple identical requests have same effect as one request
- **Safe**: Request doesn't modify server state
- **Important for**: Network retries, caching, and reliability

---

## 3. RESTful Route Design

### Resource Naming Conventions

#### **✅ Good Practices**
- Use nouns, not verbs: `/users` not `/getUsers`
- Use plural nouns: `/users` not `/user`
- Use lowercase letters: `/blog-posts` not `/BlogPosts`
- Use hyphens for multi-word resources: `/blog-posts` not `/blogPosts`

#### **❌ Avoid**
- `/getAllUsers`
- `/user-data`
- `/BlogPosts`
- `/users/get`

### Standard RESTful Routes

| HTTP Method | Route | Action | Example |
|-------------|-------|--------|---------|
| GET | `/users` | Get all users | `GET /api/users` |
| GET | `/users/:id` | Get specific user | `GET /api/users/123` |
| POST | `/users` | Create new user | `POST /api/users` |
| PUT | `/users/:id` | Update entire user | `PUT /api/users/123` |
| PATCH | `/users/:id` | Partial update | `PATCH /api/users/123` |
| DELETE | `/users/:id` | Delete user | `DELETE /api/users/123` |

### Nested Resources

For related resources, nest them logically:

```
GET /api/users/123/posts          # Get all posts by user 123
POST /api/users/123/posts         # Create post for user 123
GET /api/posts/456/comments       # Get comments for post 456
POST /api/posts/456/comments      # Add comment to post 456
```

---

## 4. HTTP Status Codes

### Common Status Code Categories

| Range | Category | Description |
|-------|----------|-------------|
| 2xx | Success | Request was successfully received, understood, and accepted |
| 3xx | Redirection | Further action needs to be taken to complete the request |
| 4xx | Client Error | Request contains bad syntax or cannot be fulfilled |
| 5xx | Server Error | Server failed to fulfill an apparently valid request |

### Most Important Status Codes

#### **Success Codes (2xx)**
- **200 OK**: Request successful
- **201 Created**: Resource successfully created
- **204 No Content**: Request successful, no content to return

#### **Client Error Codes (4xx)**
- **400 Bad Request**: Invalid request syntax
- **401 Unauthorized**: Authentication required
- **403 Forbidden**: No permission to access
- **404 Not Found**: Resource doesn't exist
- **409 Conflict**: Request conflicts with current state

#### **Server Error Codes (5xx)**
- **500 Internal Server Error**: Unexpected server error
- **502 Bad Gateway**: Invalid response from upstream server
- **503 Service Unavailable**: Server temporarily unavailable

---

## 5. Building CRUD Operations

### Step 1: Create the Model

```javascript
// src/models/User.js
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Name is required'],
    trim: true
  },
  email: {
    type: String,
    required: [true, 'Email is required'],
    unique: true,
    lowercase: true
  },
  age: {
    type: Number,
    min: [0, 'Age cannot be negative']
  }
}, {
  timestamps: true
});

module.exports = mongoose.model('User', userSchema);
```

### Step 2: Create the Controller

```javascript
// src/controllers/userController.js
const User = require('../models/User');

// Get all users
const getAllUsers = async (req, res) => {
  try {
    const users = await User.find();
    res.status(200).json({
      success: true,
      count: users.length,
      data: users
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: 'Server Error',
      error: error.message
    });
  }
};

// Get single user
const getUserById = async (req, res) => {
  try {
    const user = await User.findById(req.params.id);
    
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
  } catch (error) {
    res.status(500).json({
      success: false,
      message: 'Server Error',
      error: error.message
    });
  }
};

// Create user
const createUser = async (req, res) => {
  try {
    const user = await User.create(req.body);
    
    res.status(201).json({
      success: true,
      message: 'User created successfully',
      data: user
    });
  } catch (error) {
    if (error.code === 11000) {
      return res.status(400).json({
        success: false,
        message: 'Email already exists'
      });
    }
    
    res.status(400).json({
      success: false,
      message: 'Invalid data',
      error: error.message
    });
  }
};

// Update user
const updateUser = async (req, res) => {
  try {
    const user = await User.findByIdAndUpdate(
      req.params.id,
      req.body,
      { new: true, runValidators: true }
    );
    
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
  } catch (error) {
    res.status(400).json({
      success: false,
      message: 'Invalid data',
      error: error.message
    });
  }
};

// Delete user
const deleteUser = async (req, res) => {
  try {
    const user = await User.findByIdAndDelete(req.params.id);
    
    if (!user) {
      return res.status(404).json({
        success: false,
        message: 'User not found'
      });
    }
    
    res.status(200).json({
      success: true,
      message: 'User deleted successfully'
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: 'Server Error',
      error: error.message
    });
  }
};

module.exports = {
  getAllUsers,
  getUserById,
  createUser,
  updateUser,
  deleteUser
};
```

### Step 3: Create the Routes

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

// Route: GET /api/users
router.get('/', getAllUsers);

// Route: GET /api/users/:id
router.get('/:id', getUserById);

// Route: POST /api/users
router.post('/', createUser);

// Route: PUT /api/users/:id
router.put('/:id', updateUser);

// Route: DELETE /api/users/:id
router.delete('/:id', deleteUser);

module.exports = router;
```

### Step 4: Update Main App File

```javascript
// src/app.js
require('dotenv').config();
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const mongoose = require('mongoose');

const userRoutes = require('./routes/userRoutes');

const app = express();

// Middleware
app.use(helmet());
app.use(cors());
app.use(express.json());

// Database connection
mongoose.connect(process.env.MONGODB_URI)
  .then(() => console.log('Connected to MongoDB'))
  .catch(err => console.error('MongoDB connection error:', err));

// Routes
app.use('/api/users', userRoutes);

// Health check endpoint
app.get('/api/health', (req, res) => {
  res.status(200).json({
    success: true,
    message: 'API is running'
  });
});

// 404 handler
app.use('*', (req, res) => {
  res.status(404).json({
    success: false,
    message: 'Route not found'
  });
});

module.exports = app;
```

---

## 6. Testing Your API

### Using Postman/Thunder Client

#### **Test All Endpoints**

1. **GET All Users**
   - Method: GET
   - URL: `http://localhost:5000/api/users`
   - Expected: 200 OK with array of users

2. **Create User**
   - Method: POST
   - URL: `http://localhost:5000/api/users`
   - Body (JSON):
   ```json
   {
     "name": "John Doe",
     "email": "john@example.com",
     "age": 25
   }
   ```
   - Expected: 201 Created with user data

3. **Get Single User**
   - Method: GET
   - URL: `http://localhost:5000/api/users/{user_id}`
   - Expected: 200 OK with user data

4. **Update User**
   - Method: PUT
   - URL: `http://localhost:5000/api/users/{user_id}`
   - Body (JSON):
   ```json
   {
     "name": "John Updated",
     "age": 26
   }
   ```
   - Expected: 200 OK with updated user

5. **Delete User**
   - Method: DELETE
   - URL: `http://localhost:5000/api/users/{user_id}`
   - Expected: 200 OK with success message

### Testing Error Cases

- **Get non-existent user**: Should return 404
- **Create user with invalid data**: Should return 400
- **Create duplicate email**: Should return 400
- **Update non-existent user**: Should return 404

---

## 7. API Response Best Practices

### Consistent Response Format

```javascript
// Success Response
{
  "success": true,
  "message": "Operation completed successfully",
  "data": { /* actual data */ },
  "count": 10  // optional, for arrays
}

// Error Response
{
  "success": false,
  "message": "Error description",
  "error": "Detailed error message"  // optional
}
```

### Pagination for Large Datasets

```javascript
const getAllUsers = async (req, res) => {
  try {
    const page = parseInt(req.query.page) || 1;
    const limit = parseInt(req.query.limit) || 10;
    const skip = (page - 1) * limit;
    
    const users = await User.find()
      .skip(skip)
      .limit(limit)
      .sort({ createdAt: -1 });
    
    const total = await User.countDocuments();
    
    res.status(200).json({
      success: true,
      data: users,
      pagination: {
        page,
        limit,
        total,
        pages: Math.ceil(total / limit)
      }
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: 'Server Error',
      error: error.message
    });
  }
};
```

---

## 8. Common REST API Mistakes

### ❌ Don't Do These

1. **Using verbs in endpoints**: `/getUsers` instead of `/users`
2. **Inconsistent naming**: `/users` and `/getPosts`
3. **Wrong HTTP methods**: Using GET for creating data
4. **Missing proper status codes**: Always returning 200
5. **No error handling**: Letting errors crash the server
6. **Sending sensitive data**: Including passwords in responses

### ✅ Do These Instead

1. **Use nouns for resources**: `/users`, `/posts`, `/comments`
2. **Be consistent**: Follow the same pattern throughout
3. **Use proper HTTP methods**: GET for read, POST for create, etc.
4. **Use appropriate status codes**: 200, 201, 400, 404, 500
5. **Handle errors gracefully**: Return meaningful error messages
6. **Filter sensitive data**: Never send passwords or secrets

---

## 📝 Checklists

- [ ] **REST Principles Understood**: Can explain client-server, statelessness, and uniform interface
- [ ] **HTTP Methods Mastered**: Know when to use GET, POST, PUT, PATCH, DELETE
- [ ] **Proper Route Design**: Using nouns, plural form, and logical structure
- [ ] **Status Codes Correct**: Using appropriate 2xx, 4xx, and 5xx codes
- [ ] **CRUD Operations Complete**: All create, read, update, delete operations implemented
- [ ] **Error Handling**: Proper error responses with meaningful messages
- [ ] **API Testing**: All endpoints tested with Postman or similar tool
- [ ] **Consistent Responses**: Using standardized response format
- [ ] **Database Integration**: Models, controllers, and routes properly connected
- [ ] **Validation**: Input validation and error handling implemented

---

## 🎯 Summary

Today you learned how to design and implement RESTful APIs following industry best practices. You can now create scalable, maintainable APIs with proper HTTP methods, status codes, and error handling.

**Next Up**: Tomorrow we'll explore middleware to add functionality like logging, authentication, and error handling to our APIs!
