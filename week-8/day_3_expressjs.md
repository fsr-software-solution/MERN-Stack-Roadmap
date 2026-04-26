# Day 3: Express.js

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Understand what Express.js is and its role in web development
- Create a basic Express server
- Implement routing for different HTTP methods
- Handle requests and responses
- Use middleware functions
- Build a simple API with multiple endpoints
- Understand RESTful API principles

---

## 📚 What is Express.js?

### Introduction

Express.js is a **minimal and flexible Node.js web application framework** that provides a robust set of features for web and mobile applications. It's essentially a wrapper around Node.js's built-in HTTP module that makes building web servers much easier.

### Why Express.js?

1. **Simplicity**: Minimalist framework with easy-to-use API
2. **Middleware Architecture**: Modular components for handling requests
3. **Routing**: Easy URL routing and HTTP method handling
4. **Flexibility**: Unopinionated - build applications your way
5. **Large Ecosystem**: Extensive middleware and plugins available
6. **Industry Standard**: Most popular Node.js framework

### Express in the MERN Stack

```
React (Frontend) ←→ Express.js (Backend API) ←→ MongoDB (Database)
```

Express.js serves as the **backend API layer** that:
- Receives HTTP requests from React frontend
- Processes business logic
- Interacts with MongoDB database
- Returns JSON responses

---

## 🏗️ Express.js Fundamentals

### Core Concepts

1. **Application**: The main Express app instance
2. **Request (req)**: Incoming HTTP request object
3. **Response (res)**: Outgoing HTTP response object
4. **Routing**: Mapping URLs to handler functions
5. **Middleware**: Functions that process requests

### HTTP Methods

```javascript
GET    // Retrieve data
POST   // Create new data
PUT    // Update existing data (replace entire resource)
PATCH  // Update existing data (partial update)
DELETE // Remove data
```

---

## 🛠️ Setting Up Your First Express Server

### Step 1: Install Express

```bash
# Create new project
mkdir my-express-app
cd my-express-app

# Initialize npm project
npm init -y

# Install Express
npm install express

# Install development dependencies
npm install --save-dev nodemon
```

### Step 2: Create Basic Server

```javascript
// server.js
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;

// Basic route
app.get('/', (req, res) => {
  res.send('Hello, Express!');
});

// Start server
app.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}`);
});
```

### Step 3: Update package.json Scripts

```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  }
}
```

### Step 4: Run Your Server

```bash
# Development mode (auto-restart on changes)
npm run dev

# Production mode
npm start
```

Visit `http://localhost:3000` in your browser to see "Hello, Express!"

---

## 🛣️ Routing in Express

### Basic Routing

```javascript
const express = require('express');
const app = express();

// GET request to root
app.get('/', (req, res) => {
  res.send('Home Page');
});

// GET request to /about
app.get('/about', (req, res) => {
  res.send('About Page');
});

// GET request with parameters
app.get('/users/:username', (req, res) => {
  const username = req.params.username;
  res.send(`User profile: ${username}`);
});

// POST request
app.post('/users', (req, res) => {
  res.send('Create new user');
});

// PUT request
app.put('/users/:id', (req, res) => {
  const id = req.params.id;
  res.send(`Update user ${id}`);
});

// DELETE request
app.delete('/users/:id', (req, res) => {
  const id = req.params.id;
  res.send(`Delete user ${id}`);
});
```

### Route Parameters

```javascript
// Single parameter
app.get('/products/:productId', (req, res) => {
  const productId = req.params.productId;
  res.json({ productId });
});

// Multiple parameters
app.get('/users/:userId/posts/:postId', (req, res) => {
  const { userId, postId } = req.params;
  res.json({ userId, postId });
});

// Query parameters
app.get('/search', (req, res) => {
  const { q, limit, page } = req.query;
  res.json({ query: q, limit, page });
});

// Example: /search?q=nodejs&limit=10&page=1
```

### Route Handlers

```javascript
// Multiple handlers for same route
app.get('/api/users', 
  (req, res, next) => {
    console.log('First handler');
    next(); // Pass to next handler
  },
  (req, res) => {
    res.json({ users: [] });
  }
);

// Separate handler functions
const getUsers = (req, res) => {
  res.json({ users: [] });
};

const createUser = (req, res) => {
  res.json({ message: 'User created' });
};

app.get('/api/users', getUsers);
app.post('/api/users', createUser);
```

---

## 🔧 Middleware Functions

### What is Middleware?

Middleware functions are functions that have access to the **request (req)**, **response (res)**, and **next function** in the application's request-response cycle.

### Built-in Middleware

```javascript
const express = require('express');
const app = express();

// Parse JSON bodies (built-in middleware)
app.use(express.json());

// Parse URL-encoded bodies (built-in middleware)
app.use(express.urlencoded({ extended: true }));

// Serve static files (built-in middleware)
app.use(express.static('public'));

// Example: Access static files at http://localhost:3000/styles.css
// if styles.css is in the public folder
```

### Custom Middleware

```javascript
// Logger middleware
const logger = (req, res, next) => {
  console.log(`${req.method} ${req.path} - ${new Date().toISOString()}`);
  next();
};

// Authentication middleware
const authenticate = (req, res, next) => {
  const token = req.header('Authorization');
  
  if (!token) {
    return res.status(401).json({ error: 'Access denied' });
  }
  
  // Verify token logic here
  req.user = { id: 1, username: 'john' }; // Mock user
  next();
};

// Error handling middleware
const errorHandler = (err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ error: 'Something went wrong!' });
};

// Apply middleware globally
app.use(logger);

// Apply middleware to specific routes
app.use('/api/protected', authenticate);

// Apply error handling middleware (must be last)
app.use(errorHandler);
```

### Third-party Middleware

```bash
# Install popular middleware
npm install cors helmet morgan
```

```javascript
const cors = require('cors');
const helmet = require('helmet');
const morgan = require('morgan');

// Enable CORS (Cross-Origin Resource Sharing)
app.use(cors());

// Security headers
app.use(helmet());

// HTTP request logger
app.use(morgan('combined'));

// Custom CORS configuration
app.use(cors({
  origin: 'http://localhost:3000', // Allow only this origin
  methods: ['GET', 'POST'],        // Allow only these methods
  allowedHeaders: ['Content-Type', 'Authorization']
}));
```

---

## 📡 Building a RESTful API

### API Structure

```
/api/
├── /users
│   ├── GET    /api/users        # Get all users
│   ├── GET    /api/users/:id    # Get user by ID
│   ├── POST   /api/users        # Create new user
│   ├── PUT    /api/users/:id    # Update user
│   └── DELETE /api/users/:id    # Delete user
├── /posts
│   ├── GET    /api/posts        # Get all posts
│   ├── GET    /api/posts/:id    # Get post by ID
│   ├── POST   /api/posts        # Create new post
│   ├── PUT    /api/posts/:id    # Update post
│   └── DELETE /api/posts/:id    # Delete post
└── /comments
    ├── GET    /api/comments     # Get all comments
    ├── POST   /api/comments     # Create new comment
    └── DELETE /api/comments/:id # Delete comment
```

### Complete API Example

```javascript
// server.js
const express = require('express');
const cors = require('cors');
const app = express();
const PORT = 3000;

// Middleware
app.use(cors());
app.use(express.json());

// Mock data
let users = [
  { id: 1, name: 'John Doe', email: 'john@example.com' },
  { id: 2, name: 'Jane Smith', email: 'jane@example.com' }
];

let posts = [
  { id: 1, title: 'First Post', content: 'This is my first post', userId: 1 },
  { id: 2, title: 'Second Post', content: 'This is my second post', userId: 2 }
];

// Users routes
app.get('/api/users', (req, res) => {
  res.json(users);
});

app.get('/api/users/:id', (req, res) => {
  const user = users.find(u => u.id === parseInt(req.params.id));
  if (!user) return res.status(404).json({ error: 'User not found' });
  res.json(user);
});

app.post('/api/users', (req, res) => {
  const { name, email } = req.body;
  
  if (!name || !email) {
    return res.status(400).json({ error: 'Name and email are required' });
  }
  
  const newUser = {
    id: users.length + 1,
    name,
    email
  };
  
  users.push(newUser);
  res.status(201).json(newUser);
});

app.put('/api/users/:id', (req, res) => {
  const user = users.find(u => u.id === parseInt(req.params.id));
  if (!user) return res.status(404).json({ error: 'User not found' });
  
  const { name, email } = req.body;
  if (name) user.name = name;
  if (email) user.email = email;
  
  res.json(user);
});

app.delete('/api/users/:id', (req, res) => {
  const userIndex = users.findIndex(u => u.id === parseInt(req.params.id));
  if (userIndex === -1) return res.status(404).json({ error: 'User not found' });
  
  users.splice(userIndex, 1);
  res.status(204).send();
});

// Posts routes
app.get('/api/posts', (req, res) => {
  res.json(posts);
});

app.get('/api/posts/:id', (req, res) => {
  const post = posts.find(p => p.id === parseInt(req.params.id));
  if (!post) return res.status(404).json({ error: 'Post not found' });
  res.json(post);
});

app.post('/api/posts', (req, res) => {
  const { title, content, userId } = req.body;
  
  if (!title || !content || !userId) {
    return res.status(400).json({ error: 'Title, content, and userId are required' });
  }
  
  const newPost = {
    id: posts.length + 1,
    title,
    content,
    userId: parseInt(userId)
  };
  
  posts.push(newPost);
  res.status(201).json(newPost);
});

// Error handling middleware
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ error: 'Something went wrong!' });
});

// 404 handler
app.use('*', (req, res) => {
  res.status(404).json({ error: 'Route not found' });
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

---

## 🔍 Advanced Routing Techniques

### Route Modules

```javascript
// routes/users.js
const express = require('express');
const router = express.Router();

// GET /api/users
router.get('/', (req, res) => {
  res.json({ message: 'Get all users' });
});

// GET /api/users/:id
router.get('/:id', (req, res) => {
  res.json({ message: `Get user ${req.params.id}` });
});

// POST /api/users
router.post('/', (req, res) => {
  res.json({ message: 'Create user' });
});

module.exports = router;
```

```javascript
// server.js
const userRoutes = require('./routes/users');

// Use route module
app.use('/api/users', userRoutes);
```

### Route Chaining

```javascript
app.route('/api/users')
  .get((req, res) => {
    res.json({ message: 'Get all users' });
  })
  .post((req, res) => {
    res.json({ message: 'Create user' });
  });

app.route('/api/users/:id')
  .get((req, res) => {
    res.json({ message: `Get user ${req.params.id}` });
  })
  .put((req, res) => {
    res.json({ message: `Update user ${req.params.id}` });
  })
  .delete((req, res) => {
    res.json({ message: `Delete user ${req.params.id}` });
  });
```

---

## 🧪 Testing Your API

### Using curl

```bash
# Test GET requests
curl http://localhost:3000/api/users
curl http://localhost:3000/api/users/1

# Test POST request
curl -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","email":"alice@example.com"}'

# Test PUT request
curl -X PUT http://localhost:3000/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice Updated"}'

# Test DELETE request
curl -X DELETE http://localhost:3000/api/users/1
```

### Using Postman/Thunder Client

1. **GET Request**: 
   - URL: `http://localhost:3000/api/users`
   - Method: GET

2. **POST Request**:
   - URL: `http://localhost:3000/api/users`
   - Method: POST
   - Body → Raw → JSON: `{"name":"Alice","email":"alice@example.com"}`

3. **PUT Request**:
   - URL: `http://localhost:3000/api/users/1`
   - Method: PUT
   - Body → Raw → JSON: `{"name":"Alice Updated"}`

4. **DELETE Request**:
   - URL: `http://localhost:3000/api/users/1`
   - Method: DELETE

---

## 🛡️ Best Practices

### Project Structure

```
my-express-app/
├── controllers/     # Request handlers
├── models/         # Database models
├── routes/         # Route definitions
├── middleware/     # Custom middleware
├── config/         # Configuration files
├── utils/          # Utility functions
├── public/         # Static files
├── package.json
└── server.js       # Main server file
```

### Response Formatting

```javascript
// Success response
const successResponse = (res, data, message = 'Success') => {
  res.status(200).json({
    success: true,
    message,
    data
  });
};

// Error response
const errorResponse = (res, error, statusCode = 500) => {
  res.status(statusCode).json({
    success: false,
    message: error.message || 'Internal Server Error'
  });
};

// Usage
app.get('/api/users', (req, res) => {
  try {
    const users = []; // Fetch from database
    successResponse(res, users, 'Users retrieved successfully');
  } catch (error) {
    errorResponse(res, error);
  }
});
```

### Environment Variables

```javascript
// Install dotenv
npm install dotenv

// .env file
PORT=3000
NODE_ENV=development
DB_URI=mongodb://localhost:27017/myapp

// server.js
require('dotenv').config();

const PORT = process.env.PORT || 3000;
const NODE_ENV = process.env.NODE_ENV || 'development';

app.listen(PORT, () => {
  console.log(`Server running in ${NODE_ENV} mode on port ${PORT}`);
});
```

---

## 🎯 Key Takeaways

1. **Express.js simplifies web server creation** with Node.js
2. **Routing maps URLs to handler functions** for different HTTP methods
3. **Middleware functions process requests** before reaching route handlers
4. **RESTful APIs use standard HTTP methods** for CRUD operations
5. **Request and response objects** provide access to HTTP data
6. **Route parameters and query strings** allow dynamic URL handling
7. **Error handling middleware** should be placed at the end

---

## ✅ Checklists

- [ ] **Install Express.js** and set up a new project
- [ ] **Create a basic Express server** that listens on a port
- [ ] **Implement routing** for different HTTP methods (GET, POST, PUT, DELETE)
- [ ] **Use route parameters** to handle dynamic URLs
- [ ] **Work with query parameters** for filtering and pagination
- [ ] **Implement middleware functions** for logging, authentication, etc.
- [ ] **Build a complete RESTful API** with CRUD operations
- [ ] **Use built-in middleware** like `express.json()` and `express.static()`
- [ ] **Install and use third-party middleware** like cors and morgan
- [ ] **Test your API endpoints** using curl or Postman
- [ ] **Implement error handling** middleware
- [ ] **Organize routes into separate modules**
- [ ] **Use environment variables** for configuration
- [ ] **Follow RESTful API conventions** and best practices

---

## 🚀 Next Steps

Tomorrow we'll learn how to **Connect Backend to Database**, where we'll combine everything we've learned - MongoDB, Mongoose, Node.js, and Express.js - to build a complete backend API that can interact with a real database!

---

## 💡 Additional Resources

- [Express.js Official Documentation](https://expressjs.com/)
- [Express.js Guide](https://expressjs.com/en/guide/)
- [REST API Design Best Practices](https://restfulapi.net/)
- [Postman API Testing](https://www.postman.com/)
- [Express Middleware List](https://expressjs.com/en/resources/middleware.html)
