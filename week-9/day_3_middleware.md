# Day 3: Middleware

## Learning Objectives

By the end of this lesson, you will be able to:
- Understand what middleware is and how it works in Express.js
- Create custom middleware functions
- Use essential middleware like helmet and cors
- Implement logging and error handling middleware
- Apply middleware for security and performance

---

## Introduction

Middleware functions are the backbone of Express.js applications. They sit between the incoming request and the final response, allowing you to execute code, make changes to the request and response objects, and control the flow of your application.

---

## 1. What is Middleware?

### Definition

Middleware functions are functions that have access to the request object (`req`), the response object (`res`), and the `next` function in the application's request-response cycle.

### The Middleware Flow

```
Request → Middleware 1 → Middleware 2 → ... → Route Handler → Response
```

### Basic Middleware Structure

```javascript
function middlewareFunction(req, res, next) {
  // 1. Do something with the request
  console.log('Middleware executed');
  
  // 2. Either call next() to continue to the next middleware
  next();
  
  // OR send a response to end the cycle
  // res.send('Response from middleware');
}
```

### Key Points

- **req**: Request object with information about the HTTP request
- **res**: Response object used to send a response to the client
- **next**: Function to pass control to the next middleware function
- **Order matters**: Middleware executes in the order it's defined

---

## 2. Types of Middleware

### Built-in Middleware

Express comes with several built-in middleware functions:

```javascript
// Parse JSON bodies
app.use(express.json());

// Parse URL-encoded bodies
app.use(express.urlencoded({ extended: true }));

// Serve static files
app.use(express.static('public'));
```

### Third-party Middleware

Popular middleware packages you can install:

- **helmet**: Security headers
- **cors**: Cross-Origin Resource Sharing
- **morgan**: HTTP request logger
- **compression**: Response compression
- **rate-limiter**: Rate limiting

### Application-level Middleware

Middleware that you apply to your entire application:

```javascript
app.use((req, res, next) => {
  console.log(`${req.method} ${req.path}`);
  next();
});
```

### Router-level Middleware

Middleware applied to specific routes:

```javascript
router.use(authMiddleware);
router.get('/protected', protectedRouteHandler);
```

### Error-handling Middleware

Special middleware with 4 parameters for handling errors:

```javascript
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).send('Something broke!');
});
```

---

## 3. Creating Custom Middleware

### Basic Logging Middleware

```javascript
// src/middleware/logger.js
const logger = (req, res, next) => {
  const timestamp = new Date().toISOString();
  const method = req.method;
  const url = req.url;
  const ip = req.ip || req.connection.remoteAddress;
  
  console.log(`[${timestamp}] ${method} ${url} - IP: ${ip}`);
  
  // Add request time to request object
  req.requestTime = timestamp;
  
  next();
};

module.exports = logger;
```

### Authentication Middleware

```javascript
// src/middleware/auth.js
const auth = (req, res, next) => {
  // Check for API key in headers
  const apiKey = req.header('x-api-key');
  
  if (!apiKey) {
    return res.status(401).json({
      success: false,
      message: 'Access denied. No API key provided.'
    });
  }
  
  // Validate API key (in real app, check against database)
  if (apiKey !== process.env.API_KEY) {
    return res.status(401).json({
      success: false,
      message: 'Access denied. Invalid API key.'
    });
  }
  
  // Add user info to request
  req.user = { id: 1, name: 'API User' };
  
  next();
};

module.exports = auth;
```

### Request Validation Middleware

```javascript
// src/middleware/validation.js
const validateUser = (req, res, next) => {
  const { name, email, age } = req.body;
  
  const errors = [];
  
  if (!name || name.trim().length < 2) {
    errors.push('Name must be at least 2 characters long');
  }
  
  if (!email || !email.includes('@')) {
    errors.push('Valid email is required');
  }
  
  if (age !== undefined && (isNaN(age) || age < 0 || age > 120)) {
    errors.push('Age must be a number between 0 and 120');
  }
  
  if (errors.length > 0) {
    return res.status(400).json({
      success: false,
      message: 'Validation failed',
      errors
    });
  }
  
  next();
};

module.exports = { validateUser };
```

### Rate Limiting Middleware

```javascript
// src/middleware/rateLimiter.js
const rateLimitStore = new Map();

const rateLimiter = (maxRequests = 100, windowMs = 15 * 60 * 1000) => {
  return (req, res, next) => {
    const ip = req.ip || req.connection.remoteAddress;
    const now = Date.now();
    const windowStart = now - windowMs;
    
    // Clean old entries
    for (const [key, requests] of rateLimitStore.entries()) {
      const validRequests = requests.filter(time => time > windowStart);
      if (validRequests.length === 0) {
        rateLimitStore.delete(key);
      } else {
        rateLimitStore.set(key, validRequests);
      }
    }
    
    // Get or create IP entry
    if (!rateLimitStore.has(ip)) {
      rateLimitStore.set(ip, []);
    }
    
    const requests = rateLimitStore.get(ip);
    
    // Check rate limit
    if (requests.length >= maxRequests) {
      return res.status(429).json({
        success: false,
        message: 'Too many requests. Please try again later.',
        retryAfter: Math.ceil(windowMs / 1000)
      });
    }
    
    // Add current request
    requests.push(now);
    rateLimitStore.set(ip, requests);
    
    next();
  };
};

module.exports = rateLimiter;
```

---

## 4. Essential Security Middleware

### Helmet

Helmet helps secure your app by setting various HTTP headers:

```javascript
// Install helmet
npm install helmet

// Use in app.js
const helmet = require('helmet');

app.use(helmet());

// Or configure specific options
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
```

### What Helmet Does

- **X-Frame-Options**: Protects against clickjacking
- **X-XSS-Protection**: Enables XSS filtering
- **X-Content-Type-Options**: Prevents MIME-type sniffing
- **Strict-Transport-Security**: Enforces HTTPS
- **Content Security Policy**: Prevents various injection attacks

### CORS (Cross-Origin Resource Sharing)

CORS allows or restricts cross-origin requests:

```javascript
// Install cors
npm install cors

// Basic usage
const cors = require('cors');
app.use(cors());

// Configure specific origins
app.use(cors({
  origin: ['http://localhost:3000', 'https://yourdomain.com'],
  credentials: true,
  optionsSuccessStatus: 200
}));

// CORS for specific routes
app.get('/public-data', cors(), (req, res) => {
  res.json({ message: 'This is public data' });
});
```

### CORS Configuration Options

```javascript
const corsOptions = {
  origin: function (origin, callback) {
    // Allow requests with no origin (like mobile apps or curl)
    if (!origin) return callback(null, true);
    
    if (allowedOrigins.indexOf(origin) !== -1) {
      callback(null, true);
    } else {
      callback(new Error('Not allowed by CORS'));
    }
  },
  credentials: true,          // Allow cookies
  methods: ['GET', 'POST', 'PUT', 'DELETE'],  // Allowed methods
  allowedHeaders: ['Content-Type', 'Authorization'],  // Allowed headers
  maxAge: 86400  // Pre-flight cache duration
};
```

---

## 5. Error Handling Middleware

### Global Error Handler

```javascript
// src/middleware/errorHandler.js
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
    const message = Object.values(err.errors).map(val => val.message);
    error = { message, statusCode: 400 };
  }

  res.status(error.statusCode || 500).json({
    success: false,
    message: error.message || 'Server Error'
  });
};

module.exports = errorHandler;
```

### Async Error Wrapper

```javascript
// src/middleware/async.js
const asyncHandler = (fn) => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next);
};

module.exports = asyncHandler;

// Usage in controllers
const asyncHandler = require('../middleware/async');

exports.createUser = asyncHandler(async (req, res, next) => {
  const user = await User.create(req.body);
  res.status(201).json({
    success: true,
    data: user
  });
});
```

### 404 Handler

```javascript
// src/middleware/notFound.js
const notFound = (req, res, next) => {
  const error = new Error(`Not Found - ${req.originalUrl}`);
  res.status(404);
  next(error);
};

module.exports = notFound;
```

---

## 6. Putting It All Together

### Updated App.js with Middleware

```javascript
// src/app.js
require('dotenv').config();
const express = require('express');
const mongoose = require('mongoose');
const path = require('path');

// Import middleware
const helmet = require('helmet');
const cors = require('cors');
const morgan = require('morgan');
const compression = require('compression');

// Import custom middleware
const logger = require('./middleware/logger');
const errorHandler = require('./middleware/errorHandler');
const notFound = require('./middleware/notFound');
const rateLimiter = require('./middleware/rateLimiter');

// Import routes
const userRoutes = require('./routes/userRoutes');

const app = express();

// Trust proxy for rate limiting
app.set('trust proxy', 1);

// Security middleware
app.use(helmet());
app.use(cors({
  origin: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000'],
  credentials: true
}));

// Rate limiting
app.use(rateLimiter(100, 15 * 60 * 1000)); // 100 requests per 15 minutes

// Body parsing middleware
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true }));

// Compression middleware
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

// Health check
app.get('/api/health', (req, res) => {
  res.status(200).json({
    success: true,
    message: 'API is running',
    timestamp: new Date().toISOString()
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

### Middleware Order Matters

The order of middleware is crucial:

```javascript
// 1. Security middleware (first)
app.use(helmet());
app.use(cors());

// 2. Rate limiting
app.use(rateLimiter());

// 3. Body parsing
app.use(express.json());

// 4. Custom middleware
app.use(logger);

// 5. Routes
app.use('/api/users', userRoutes);

// 6. 404 handler (must be after routes)
app.use(notFound);

// 7. Error handler (must be last)
app.use(errorHandler);
```

---

## 7. Advanced Middleware Patterns

### Conditional Middleware

```javascript
// Apply middleware only in production
if (process.env.NODE_ENV === 'production') {
  app.use(compression());
  app.use(rateLimiter(50, 15 * 60 * 1000));
}

// Apply middleware to specific routes
app.use('/api/admin', adminAuth, adminLogger);
```

### Middleware Chaining

```javascript
// Multiple middleware for a route
app.post('/api/users', 
  validateUser,
  sanitizeInput,
  rateLimiter(10, 60000),  // 10 requests per minute
  createUser
);
```

### Dynamic Middleware

```javascript
// Middleware that changes behavior based on conditions
const dynamicAuth = (req, res, next) => {
  if (req.path.startsWith('/public')) {
    return next();  // Skip auth for public routes
  }
  
  // Apply auth for other routes
  return auth(req, res, next);
};
```

---

## 8. Testing Middleware

### Unit Testing Middleware

```javascript
// tests/middleware/logger.test.js
const request = require('supertest');
const app = require('../../src/app');

describe('Logger Middleware', () => {
  it('should log requests', async () => {
    const consoleSpy = jest.spyOn(console, 'log');
    
    await request(app)
      .get('/api/health')
      .expect(200);
    
    expect(consoleSpy).toHaveBeenCalledWith(
      expect.stringContaining('GET /api/health')
    );
    
    consoleSpy.mockRestore();
  });
});
```

### Integration Testing

```javascript
// tests/middleware/auth.test.js
describe('Auth Middleware', () => {
  it('should block requests without API key', async () => {
    await request(app)
      .get('/api/protected')
      .expect(401);
  });
  
  it('should allow requests with valid API key', async () => {
    await request(app)
      .get('/api/protected')
      .set('x-api-key', process.env.API_KEY)
      .expect(200);
  });
});
```

---

## 9. Common Middleware Mistakes

### ❌ Don't Do These

1. **Forgetting to call next()**: Request will hang
2. **Calling next() after sending response**: "Cannot set headers after they are sent"
3. **Wrong middleware order**: Security middleware should come first
4. **Blocking all CORS**: Too restrictive in development
5. **No error handling**: Errors crash the server

### ✅ Do These Instead

1. **Always call next()** or send a response
2. **Handle errors properly** with try-catch or error middleware
3. **Order middleware correctly**: security → parsing → custom → routes → error
4. **Configure CORS appropriately** for your environment
5. **Implement global error handling** for uncaught errors

---

## 📝 Checklists

- [ ] **Middleware Concept Understood**: Can explain request-response cycle and next() function
- [ ] **Custom Middleware Created**: Built at least one custom middleware function
- [ ] **Security Middleware Implemented**: Helmet and CORS properly configured
- [ ] **Logging Middleware**: Request logging implemented with relevant information
- [ ] **Error Handling**: Global error handler and async error wrapper implemented
- [ ] **Rate Limiting**: Basic rate limiting to prevent abuse
- [ ] **Validation Middleware**: Input validation for API endpoints
- [ ] **Middleware Order**: Correct order of middleware in application
- [ ] **Testing**: Middleware functions tested and working correctly
- [ ] **Performance**: Compression and other performance middleware added

---

## 🎯 Summary

Today you learned how to implement and use middleware in Express.js applications. You can now add security, logging, validation, error handling, and other cross-cutting concerns to your APIs in a clean, reusable way.

**Next Up**: Tomorrow we'll put everything together by building a complete Blog CRUD API with all the concepts we've learned this week!
