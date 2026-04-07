# Security Middleware: Helmet & CORS

## Overview

Security middleware is essential for protecting your Express.js applications from common web vulnerabilities. This guide covers the most important security middleware: Helmet for security headers and CORS for cross-origin resource sharing.

## Helmet.js - Security Headers

Helmet helps secure Express apps by setting various HTTP headers.

### Installation

```bash
npm install helmet
```

### Basic Usage

```javascript
const express = require('express');
const helmet = require('helmet');

const app = express();

// Enable all Helmet security headers
app.use(helmet());
```

### What Helmet Does

Helmet sets the following headers by default:

```javascript
// Content Security Policy
Content-Security-Policy: default-src 'self'

// Prevents clickjacking
X-Frame-Options: DENY

// Prevents MIME sniffing
X-Content-Type-Options: nosniff

// Enables XSS filter in browsers
X-XSS-Protection: 1; mode=block

// Strict Transport Security (HTTPS)
Strict-Transport-Security: max-age=31536000; includeSubDomains

// HSTS preload
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload

// Referrer Policy
Referrer-Policy: no-referrer

// Permissions Policy
Permissions-Policy: camera=(), microphone=(), geolocation=()

// Remove X-Powered-By header
X-Powered-By: (removed)
```

### Configuring Helmet

```javascript
app.use(helmet({
    // Content Security Policy
    contentSecurityPolicy: {
        directives: {
            defaultSrc: ["'self'"],
            scriptSrc: ["'self'", "'unsafe-inline'", "https://cdn.example.com"],
            styleSrc: ["'self'", "'unsafe-inline'"],
            imgSrc: ["'self'", "data:", "https:"],
            connectSrc: ["'self'", "https://api.example.com"],
            fontSrc: ["'self'", "https://fonts.gstatic.com"],
            objectSrc: ["'none'"],
            mediaSrc: ["'self'"],
            frameSrc: ["'none'"]
        }
    },

    // Cross-Origin Embedder Policy
    crossOriginEmbedderPolicy: false,

    // Cross-Origin Opener Policy
    crossOriginOpenerPolicy: { policy: "same-origin" },

    // Cross-Origin Resource Policy
    crossOriginResourcePolicy: { policy: "same-site" },

    // Disable specific middleware
    dnsPrefetchControl: false,
    ieNoOpen: false,
    referrerPolicy: false,
    xssFilter: false
}));
```

### Custom Security Headers

```javascript
// Add custom headers
app.use((req, res, next) => {
    res.setHeader('X-Request-Id', require('uuid').v4());
    res.setHeader('Cache-Control', 'no-store');
    next();
});
```

## CORS - Cross-Origin Resource Sharing

CORS middleware allows you to control which domains can access your API.

### Installation

```bash
npm install cors
```

### Basic Usage

```javascript
const express = require('express');
const cors = require('cors');

const app = express();

// Enable CORS for all routes (development only)
app.use(cors());
```

### Configuring CORS

```javascript
// Enable CORS for specific origin
app.use(cors({
    origin: 'https://yourfrontend.com'
}));

// Enable CORS for multiple origins
app.use(cors({
    origin: ['https://yourfrontend.com', 'https://admin.yourfrontend.com']
}));

// Dynamic CORS configuration
app.use(cors({
    origin: (origin, callback) => {
        const allowedOrigins = [
            'http://localhost:3000',
            'https://yourfrontend.com',
            'https://admin.yourfrontend.com'
        ];
        
        // Allow requests with no origin (mobile apps, curl, etc.)
        if (!origin || allowedOrigins.includes(origin)) {
            callback(null, true);
        } else {
            callback(new Error('Not allowed by CORS'));
        }
    },
    credentials: true,
    optionsSuccessStatus: 200
}));

// CORS options
const corsOptions = {
    origin: process.env.ALLOWED_ORIGINS?.split(',') || '*',
    methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
    allowedHeaders: ['Content-Type', 'Authorization'],
    credentials: true,
    maxAge: 86400 // 24 hours
};

app.use(cors(corsOptions));
```

### CORS for Specific Routes

```javascript
const cors = require('cors');

// Only allow CORS for specific routes
app.get('/api/public-data', cors(), (req, res) => {
    res.json({ data: 'public data' });
});

// Restrict CORS for sensitive routes
app.post('/api/sensitive-data', cors({
    origin: 'https://admin.yourfrontend.com',
    credentials: true
}), (req, res) => {
    res.json({ data: 'sensitive data' });
});
```

## Complete Security Setup

```javascript
// app.js
const express = require('express');
const helmet = require('helmet');
const cors = require('cors');
const rateLimit = require('express-rate-limit');

const app = express();

// Security headers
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

// CORS configuration
const corsOptions = {
    origin: process.env.ALLOWED_ORIGINS?.split(',') || 'http://localhost:3000',
    credentials: true,
    methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH', 'OPTIONS'],
    allowedHeaders: ['Content-Type', 'Authorization', 'X-Requested-With'],
    maxAge: 86400
};

app.use(cors(corsOptions));

// Rate limiting
const limiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: 100, // limit each IP to 100 requests per windowMs
    message: {
        success: false,
        message: 'Too many requests, please try again later.'
    },
    standardHeaders: true,
    legacyHeaders: false
});

app.use('/api/', limiter);

// Stricter rate limit for auth routes
const authLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    max: 5,
    message: {
        success: false,
        message: 'Too many authentication attempts, please try again later.'
    }
});

app.use('/api/auth/', authLimiter);

// Body parsing
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true, limit: '10mb' }));

// Routes
app.use('/api/auth', require('./routes/authRoutes'));
app.use('/api/users', require('./routes/userRoutes'));

// Error handling
app.use((err, req, res, next) => {
    console.error(err.stack);
    res.status(500).json({
        success: false,
        message: 'Something went wrong!'
    });
});

module.exports = app;
```

## Environment Variables for Security

```env
# .env
NODE_ENV=production

# CORS
ALLOWED_ORIGINS=http://localhost:3000,https://yourfrontend.com

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Security
JWT_SECRET=your_super_secret_jwt_key
BCRYPT_ROUNDS=12
```

## Key Takeaways

- Always use Helmet for security headers
- Configure CORS properly for your specific needs
- Never use `cors()` with default settings in production
- Use rate limiting to prevent abuse
- Set appropriate CSP directives for your application
- Enable HSTS for HTTPS enforcement
- Remove X-Powered-By header to hide server info
- Use credentials: true only when necessary
- Validate origin in CORS configuration
- Test security headers using browser dev tools