# Rate Limiting & Best Practices

## Overview

Rate limiting is a crucial security measure that prevents abuse of your API by limiting the number of requests a user can make within a specified time period. This guide covers implementing rate limiting and other security best practices for your MERN application.

## Why Rate Limiting?

- **Prevent brute force attacks**: Limit login attempts
- **Protect against DDoS**: Prevent server overload
- **API abuse prevention**: Stop scraping and spam
- **Resource protection**: Ensure fair usage
- **Security**: Slow down automated attacks

## Express Rate Limit

### Installation

```bash
npm install express-rate-limit
```

### Basic Usage

```javascript
const rateLimit = require('express-rate-limit');

// Basic rate limiter
const limiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: 100, // Limit each IP to 100 requests per windowMs
    message: {
        success: false,
        message: 'Too many requests, please try again later.'
    },
    standardHeaders: true, // Return rate limit info in the `RateLimit-*` headers
    legacyHeaders: false, // Disable the `X-RateLimit-*` headers
});

// Apply to all requests
app.use(limiter);
```

### Authentication Rate Limiter

```javascript
// Stricter limits for auth routes
const authLimiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: 5, // 5 attempts per windowMs
    message: {
        success: false,
        message: 'Too many login attempts, please try again after 15 minutes.'
    },
    skipSuccessfulRequests: true, // Don't count successful requests
    skip: (req) => req.path === '/register', // Don't limit registration
});

// Apply to login route only
app.use('/api/auth/login', authLimiter);
```

### Advanced Configuration

```javascript
const rateLimit = require('express-rate-limit');

// Custom key generator
const apiLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    max: (req, res) => {
        // Set max based on user role
        if (req.user?.role === 'admin') {
            return 1000;
        }
        return 100;
    },
    keyGenerator: (req) => {
        // Use user ID if authenticated, otherwise IP
        return req.user?.id || req.ip;
    },
    handler: (req, res) => {
        res.status(429).json({
            success: false,
            message: 'Too many requests',
            retryAfter: Math.ceil(req.retryAfter / 1000) + ' seconds'
        });
    },
    requestWasSuccessful: (req, res) => {
        // Consider 2xx and 3xx as successful
        return res.statusCode < 400;
    }
});

app.use('/api/', apiLimiter);
```

### Route-Specific Limits

```javascript
const rateLimit = require('express-rate-limit');

// General API limiter
const generalLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    max: 100,
    message: { success: false, message: 'Too many API requests' }
});

// Search limiter (expensive operation)
const searchLimiter = rateLimit({
    windowMs: 60 * 1000, // 1 minute
    max: 10,
    message: { success: false, message: 'Too many search requests' }
});

// Upload limiter
const uploadLimiter = rateLimit({
    windowMs: 60 * 60 * 1000, // 1 hour
    max: 10,
    message: { success: false, message: 'Too many upload requests' }
});

// Apply limiters
app.use('/api/', generalLimiter);
app.use('/api/search', searchLimiter);
app.use('/api/upload', uploadLimiter);
```

## Redis-based Rate Limiting (for production)

For distributed systems, use Redis to share rate limit data across multiple servers.

### Installation

```bash
npm install express-rate-limit redis rate-limit-redis
```

### Redis Store Configuration

```javascript
const rateLimit = require('express-rate-limit');
const RedisStore = require('rate-limit-redis');
const Redis = require('ioredis');

// Create Redis client
const client = new Redis({
    host: process.env.REDIS_HOST || 'localhost',
    port: process.env.REDIS_PORT || 6379,
    password: process.env.REDIS_PASSWORD
});

// Create rate limiter with Redis store
const limiter = rateLimit({
    store: new RedisStore({
        sendCommand: (...args) => client.call(...args),
    }),
    windowMs: 15 * 60 * 1000,
    max: 100,
    message: { success: false, message: 'Too many requests' }
});

app.use(limiter);
```

## Additional Security Best Practices

### 1. Helmet.js for Security Headers

```javascript
const helmet = require('helmet');

app.use(helmet({
    contentSecurityPolicy: {
        directives: {
            defaultSrc: ["'self'"],
            scriptSrc: ["'self'", "'unsafe-inline'"],
            styleSrc: ["'self'", "'unsafe-inline'"],
            imgSrc: ["'self'", "data:", "https:"],
            connectSrc: ["'self'", process.env.API_URL],
            fontSrc: ["'self'"],
            objectSrc: ["'none'"],
            frameSrc: ["'none'"]
        }
    },
    hsts: {
        maxAge: 31536000,
        includeSubDomains: true,
        preload: true
    }
}));
```

### 2. CORS Configuration

```javascript
const cors = require('cors');

const corsOptions = {
    origin: process.env.ALLOWED_ORIGINS?.split(',') || 'http://localhost:3000',
    credentials: true,
    methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
    allowedHeaders: ['Content-Type', 'Authorization'],
    maxAge: 86400 // 24 hours
};

app.use(cors(corsOptions));
```

### 3. Input Validation

```javascript
const { body, validationResult } = require('express-validator');

const validateInput = [
    body('email').isEmail().normalizeEmail(),
    body('password').isLength({ min: 8 }),
    body('name').trim().escape(),
    (req, res, next) => {
        const errors = validationResult(req);
        if (!errors.isEmpty()) {
            return res.status(400).json({
                success: false,
                errors: errors.array()
            });
        }
        next();
    }
];
```

### 4. Secure Environment Variables

```javascript
// .env
NODE_ENV=production
PORT=5000

# Database
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/db

# JWT
JWT_SECRET=your_super_secret_key_change_this_in_production
JWT_EXPIRES_IN=30d

# CORS
ALLOWED_ORIGINS=https://yourdomain.com

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Redis (for production)
REDIS_HOST=redis.example.com
REDIS_PORT=6379
REDIS_PASSWORD=your_redis_password
```

### 5. Error Handling

```javascript
// middleware/error.js
const errorHandler = (err, req, res, next) => {
    let error = { ...err };
    error.message = err.message;

    // Log error for debugging
    console.error(err);

    // Mongoose bad ObjectId
    if (err.name === 'CastError') {
        error = new Error('Resource not found');
        error.statusCode = 404;
    }

    // Mongoose duplicate key
    if (err.code === 11000) {
        error = new Error('Duplicate field value entered');
        error.statusCode = 400;
    }

    // Mongoose validation error
    if (err.name === 'ValidationError') {
        const message = Object.values(err.errors).map(val => val.message);
        error = new Error(message.join(', '));
        error.statusCode = 400;
    }

    // JWT errors
    if (err.name === 'JsonWebTokenError') {
        error = new Error('Invalid token');
        error.statusCode = 401;
    }

    if (err.name === 'TokenExpiredError') {
        error = new Error('Token expired');
        error.statusCode = 401;
    }

    res.status(error.statusCode || 500).json({
        success: false,
        error: error.message || 'Server Error'
    });
};

app.use(errorHandler);
```

### 6. Logging and Monitoring

```javascript
const morgan = require('morgan');
const winston = require('winston');

// HTTP request logging
if (process.env.NODE_ENV === 'development') {
    app.use(morgan('dev'));
} else {
    app.use(morgan('combined'));
}

// Application logging
const logger = winston.createLogger({
    level: 'info',
    format: winston.format.combine(
        winston.format.timestamp(),
        winston.format.json()
    ),
    transports: [
        new winston.transports.File({ filename: 'error.log', level: 'error' }),
        new winston.transports.File({ filename: 'combined.log' })
    ]
});

// Log important events
logger.info('Server started');
logger.error('Database connection failed', { error: err });
logger.warn('Rate limit exceeded', { ip: req.ip });
```

## Security Checklist

### Before Deployment

- [ ] Use HTTPS in production
- [ ] Set secure cookie options (httpOnly, secure, sameSite)
- [ ] Enable helmet.js security headers
- [ ] Configure CORS properly
- [ ] Implement rate limiting
- [ ] Use environment variables for secrets
- [ ] Enable input validation
- [ ] Set up error handling
- [ ] Remove sensitive data from responses
- [ ] Use strong password hashing (bcrypt with salt rounds >= 10)
- [ ] Implement JWT token expiration
- [ ] Add logging and monitoring
- [ ] Use a Web Application Firewall (WAF)
- [ ] Regularly update dependencies
- [ ] Scan for vulnerabilities (npm audit)

## Key Takeaways

- Always implement rate limiting to prevent abuse
- Use different rate limits for different routes
- Consider Redis for distributed rate limiting
- Enable security headers with helmet.js
- Configure CORS properly for your domain
- Validate and sanitize all user input
- Use environment variables for sensitive data
- Implement proper error handling
- Log important events for monitoring
- Regularly audit and update dependencies
- Use HTTPS in production
- Set secure cookie options
- Monitor and respond to security incidents