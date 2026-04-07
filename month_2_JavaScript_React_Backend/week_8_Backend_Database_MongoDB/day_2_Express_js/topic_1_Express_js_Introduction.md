# Express.js Introduction

## What is Express.js?

Express.js is a minimal and flexible Node.js web application framework that provides a robust set of features for web and mobile applications. It simplifies the process of building server-side applications and APIs.

### Why Use Express.js?

- **Simplified routing**: Easy-to-use routing system
- **Middleware support**: Plug-and-play middleware
- **Template engines**: Support for various template engines
- **Error handling**: Built-in error handling
- **REST API friendly**: Perfect for building RESTful APIs

## Setting Up Express

### Installation

```bash
# Initialize a new Node.js project
npm init -y

# Install Express
npm install express

# Install nodemon for development (auto-restart)
npm install --save-dev nodemon
```

### Basic Server

```javascript
// server.js
const express = require('express');

// Create Express app
const app = express();
const PORT = 3000;

// Basic route
app.get('/', (req, res) => {
    res.send('Hello, World!');
});

// Start server
app.listen(PORT, () => {
    console.log(`Server running on http://localhost:${PORT}`);
});
```

### package.json Scripts

```json
{
    "scripts": {
        "start": "node server.js",
        "dev": "nodemon server.js"
    }
}
```

## Routing

Routes define how an application responds to client requests to a particular endpoint (URI/path) with a specific HTTP method (GET, POST, etc.).

### Basic Routes

```javascript
const express = require('express');
const app = express();

// GET request
app.get('/', (req, res) => {
    res.send('Home page');
});

// GET with parameter
app.get('/users/:id', (req, res) => {
    const userId = req.params.id;
    res.send(`User ID: ${userId}`);
});

// POST request
app.post('/users', (req, res) => {
    res.send('User created');
});

// PUT request
app.put('/users/:id', (req, res) => {
    res.send(`User ${req.params.id} updated`);
});

// DELETE request
app.delete('/users/:id', (req, res) => {
    res.send(`User ${req.params.id} deleted`);
});
```

### Route Parameters

```javascript
// Single parameter
app.get('/users/:userId', (req, res) => {
    res.send(`User ID: ${req.params.userId}`);
});

// Multiple parameters
app.get('/users/:userId/posts/:postId', (req, res) => {
    const { userId, postId } = req.params;
    res.send(`Post ${postId} by User ${userId}`);
});

// Optional parameters
app.get('/files/:path(*)', (req, res) => {
    const filePath = req.params.path;
    res.send(`File path: ${filePath}`);
});
```

### Query Strings

```javascript
app.get('/search', (req, res) => {
    const { q, page, limit } = req.query;
    res.send(`Search: ${q}, Page: ${page}, Limit: ${limit}`);
});

// URL: /search?q=hello&page=1&limit=10
// Output: Search: hello, Page: 1, Limit: 10
```

## Request and Response

### Request Object (req)

```javascript
app.get('/api/data', (req, res) => {
    // Request parameters
    console.log(req.params);      // Route parameters
    console.log(req.query);       // Query string parameters
    console.log(req.body);        // Request body (needs middleware)
    console.log(req.headers);     // Request headers
    console.log(req.method);      // HTTP method
    console.log(req.url);         // Request URL
    console.log(req.ip);          // Client IP address
});
```

### Response Object (res)

```javascript
app.get('/api/response', (req, res) => {
    // Send text
    res.send('Hello World');
    
    // Send JSON
    res.json({ message: 'Hello World' });
    
    // Send file
    res.sendFile('/path/to/file.html');
    
    // Set status and send
    res.status(201).json({ message: 'Created' });
    
    // Set headers
    res.set('X-Custom-Header', 'value');
    
    // Redirect
    res.redirect('/new-path');
});
```

## Middleware

Middleware functions have access to the request and response objects and can:
- Execute any code
- Modify request and response objects
- End the request-response cycle
- Call the next middleware

### Basic Middleware

```javascript
// Custom middleware
const logger = (req, res, next) => {
    console.log(`${req.method} ${req.url}`);
    next(); // Call next middleware
};

app.use(logger); // Apply to all routes

// Route-specific middleware
const authenticate = (req, res, next) => {
    const isAuthenticated = req.headers.authorization === 'secret';
    
    if (isAuthenticated) {
        next();
    } else {
        res.status(401).json({ error: 'Unauthorized' });
    }
};

app.get('/protected', authenticate, (req, res) => {
    res.json({ message: 'Protected data' });
});
```

### Built-in Middleware

```javascript
// Parse JSON bodies
app.use(express.json());

// Parse URL-encoded bodies
app.use(express.urlencoded({ extended: true }));

// Serve static files
app.use(express.static('public'));
```

### Third-party Middleware

```bash
npm install cors morgan helmet
```

```javascript
const cors = require('cors');
const morgan = require('morgan');
const helmet = require('helmet');

app.use(cors());        // Enable CORS
app.use(morgan('dev')); // HTTP request logging
app.use(helmet());      // Security headers
```

## Complete Example: User API

```javascript
const express = require('express');
const app = express();
const PORT = 3000;

// Middleware
app.use(express.json());

// In-memory data store
let users = [
    { id: 1, name: 'Alice', email: 'alice@example.com' },
    { id: 2, name: 'Bob', email: 'bob@example.com' }
];

// GET all users
app.get('/api/users', (req, res) => {
    res.json(users);
});

// GET single user
app.get('/api/users/:id', (req, res) => {
    const user = users.find(u => u.id === parseInt(req.params.id));
    
    if (!user) {
        return res.status(404).json({ error: 'User not found' });
    }
    
    res.json(user);
});

// POST create user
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

// PUT update user
app.put('/api/users/:id', (req, res) => {
    const user = users.find(u => u.id === parseInt(req.params.id));
    
    if (!user) {
        return res.status(404).json({ error: 'User not found' });
    }
    
    const { name, email } = req.body;
    user.name = name || user.name;
    user.email = email || user.email;
    
    res.json(user);
});

// DELETE user
app.delete('/api/users/:id', (req, res) => {
    const index = users.findIndex(u => u.id === parseInt(req.params.id));
    
    if (index === -1) {
        return res.status(404).json({ error: 'User not found' });
    }
    
    const deletedUser = users.splice(index, 1)[0];
    res.json(deletedUser);
});

// Error handling middleware
app.use((err, req, res, next) => {
    console.error(err.stack);
    res.status(500).json({ error: 'Something went wrong!' });
});

// 404 handler
app.use((req, res) => {
    res.status(404).json({ error: 'Route not found' });
});

app.listen(PORT, () => {
    console.log(`Server running on http://localhost:${PORT}`);
});
```

## Key Takeaways

- Express.js simplifies Node.js server development
- Routes handle different HTTP methods and URLs
- Middleware processes requests before they reach route handlers
- Use `express.json()` to parse JSON request bodies
- Always handle errors with proper middleware
- Use `res.status()` to set HTTP status codes
- Route parameters are accessed via `req.params`
- Query strings are accessed via `req.query`
- Organize routes logically for maintainability
- Use `nodemon` for development auto-reload