# Web Security: Common Attacks

## Overview

Web applications face numerous security threats. Understanding these attacks is crucial for building secure applications.

## 1. Cross-Site Scripting (XSS)

XSS attacks occur when attackers inject malicious scripts into web pages viewed by other users.

### Types of XSS

**Stored XSS**: Malicious script is permanently stored on the target server
```javascript
// Attacker submits comment with script
const maliciousComment = '<script>stealCookies()</script>';

// When displayed, the script executes
```

**Reflected XSS**: Malicious script is reflected off the web server
```javascript
// Attacker crafts URL with malicious script
// https://example.com/search?q=<script>stealCookies()</script>

// If not sanitized, the script executes when user visits the URL
```

**DOM-based XSS**: Vulnerability exists in client-side code
```javascript
// Dangerous: Using innerHTML with user input
element.innerHTML = userInput; // XSS vulnerability

// Safe: Using textContent
element.textContent = userInput;
```

### Preventing XSS

```javascript
// Use textContent instead of innerHTML
element.textContent = userInput;

// Use DOMPurify to sanitize HTML
import DOMPurify from 'dompurify';
element.innerHTML = DOMPurify.sanitize(userInput);

// In React, content is escaped by default
// But be careful with dangerouslySetInnerHTML
<div dangerouslySetInnerHTML={{ __html: sanitizedHTML }} />
```

## 2. SQL/NoSQL Injection

Injection attacks occur when untrusted data is sent to an interpreter as part of a command.

### MongoDB Injection

```javascript
// Vulnerable code
const user = await User.findOne({ 
    username: req.body.username 
});

// Attacker sends: { "username": { "$ne": "" } }
// This returns the first user in the database

// Safe code - use Mongoose which handles sanitization
const user = await User.findOne({ username: req.body.username });

// Or explicitly use operators
const user = await User.findOne({ $eq: { username: req.body.username } });
```

### Preventing Injection

```javascript
// Always validate and sanitize input
const { body } = require('express-validator');

router.post('/search', [
    body('query').escape(),
    body('filter').isObject().optional()
], searchController);

// Use parameterized queries (Mongoose handles this)
// Never build queries with string concatenation
const users = await User.find({ name: userInput }); // Safe
// NOT: db.collection.find(`{ name: "${userInput}" }`) // Dangerous
```

## 3. Cross-Site Request Forgery (CSRF)

CSRF attacks force an authenticated user to execute unwanted actions on a web application.

### Example Attack

```html
<!-- Attacker's website -->
<img src="https://yourbank.com/transfer?amount=1000&to=attacker" />
```

### Preventing CSRF

```javascript
// Use CSRF tokens
const csrf = require('csurf');
const csrfProtection = csrf({ cookie: true });

app.use(csrfProtection);

// In routes
router.post('/transfer', csrfProtection, transferController);

// In React, include token in requests
const token = document.querySelector('meta[name="csrf-token"]').content;
fetch('/api/transfer', {
    method: 'POST',
    headers: {
        'CSRF-Token': token
    }
});
```

## 4. Security Headers

### Using Helmet.js

```bash
npm install helmet
```

```javascript
const helmet = require('helmet');
app.use(helmet());

// Or configure specific headers
app.use(helmet({
    contentSecurityPolicy: {
        directives: {
            defaultSrc: ["'self'"],
            scriptSrc: ["'self'", "'unsafe-inline'"]
        }
    },
    hsts: {
        maxAge: 31536000,
        includeSubDomains: true,
        preload: true
    }
}));
```

### Important Security Headers

```javascript
// Content Security Policy
Content-Security-Policy: default-src 'self'

// Prevent clickjacking
X-Frame-Options: DENY

// Prevent MIME sniffing
X-Content-Type-Options: nosniff

// Enable XSS filter
X-XSS-Protection: 1; mode=block

// Strict Transport Security
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

## 5. Input Validation

```javascript
const { body, validationResult } = require('express-validator');

// Validation middleware
const validateUser = [
    body('email').isEmail().normalizeEmail(),
    body('password').isLength({ min: 8 }),
    body('name').trim().escape(),
    
    (req, res, next) => {
        const errors = validationResult(req);
        if (!errors.isEmpty()) {
            return res.status(400).json({ errors: errors.array() });
        }
        next();
    }
];

router.post('/register', validateUser, registerController);
```

## 6. Rate Limiting

```javascript
const rateLimit = require('express-rate-limit');

// General rate limiter
const limiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: 100, // limit each IP to 100 requests per windowMs
    message: 'Too many requests, please try again later.'
});

app.use(limiter);

// Stricter limit for auth routes
const authLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    max: 5, // 5 attempts per 15 minutes
    message: 'Too many login attempts, please try again later.'
});

app.use('/api/auth/login', authLimiter);
```

## Key Takeaways

- Always validate and sanitize user input
- Use parameterized queries to prevent injection
- Implement CSP headers to prevent XSS
- Use CSRF tokens for state-changing operations
- Implement rate limiting to prevent abuse
- Use helmet.js for security headers
- Never trust user input
- Keep dependencies updated
- Use HTTPS in production
- Implement proper error handling (don't leak sensitive info)