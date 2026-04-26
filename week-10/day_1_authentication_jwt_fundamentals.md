# Day 1: Authentication & JWT Fundamentals

## Overview

Today we'll dive into one of the most critical aspects of web development - authentication. We'll learn how to secure our applications by implementing user authentication using JSON Web Tokens (JWT), which is the industry standard for modern web applications.

## Learning Objectives

By the end of this lesson, you will be able to:
- Understand the difference between authentication and authorization
- Implement secure password hashing using bcryptjs
- Create and verify JSON Web Tokens (JWT)
- Build protected routes that require authentication
- Implement token-based authentication flow

---

## 1. Authentication vs Authorization

### What is Authentication?
Authentication is the process of verifying who a user is. It's the "Are you really who you say you are?" question.

**Examples:**
- Login with username and password
- Login with Google/Facebook
- Biometric authentication (fingerprint, face ID)

### What is Authorization?
Authorization is the process of determining what an authenticated user is allowed to do. It's the "Do you have permission to do this?" question.

**Examples:**
- Admin can delete posts, regular users cannot
- Premium users can access exclusive content
- Users can only edit their own posts

### Key Differences
| Authentication | Authorization |
|----------------|---------------|
| Verifies identity | Verifies permissions |
| Happens first | Happens after authentication |
| Answers "Who are you?" | Answers "What can you do?" |

---

## 2. Password Security with bcryptjs

### Why Hash Passwords?
**Never store plain text passwords!** If your database is compromised, attackers will have access to all user passwords.

### What is bcryptjs?
bcryptjs is a popular JavaScript library for hashing passwords. It's designed to be slow and computationally expensive, making it resistant to brute-force attacks.

### Installation
```bash
npm install bcryptjs
```

### Basic Usage

#### Hashing a Password
```javascript
const bcrypt = require('bcryptjs');

// Hash password with salt rounds (10-12 is recommended)
const hashPassword = async (password) => {
  const saltRounds = 10;
  const hashedPassword = await bcrypt.hash(password, saltRounds);
  return hashedPassword;
};

// Example
const plainPassword = 'user123456';
const hashedPassword = await hashPassword(plainPassword);
console.log(hashedPassword);
// Output: $2a$10$N9qo8uLOickgx2ZMRZoMy.MrqJ3...
```

#### Comparing Passwords
```javascript
const comparePassword = async (plainPassword, hashedPassword) => {
  const isMatch = await bcrypt.compare(plainPassword, hashedPassword);
  return isMatch;
};

// Example
const isCorrect = await comparePassword('user123456', hashedPassword);
console.log(isCorrect); // true or false
```

### Salt Rounds Explained
Salt rounds determine how many times the password is hashed:
- **Higher rounds** = More secure but slower
- **Lower rounds** = Faster but less secure
- **Recommended**: 10-12 rounds for most applications

---

## 3. JSON Web Tokens (JWT)

### What is JWT?
JWT (pronounced "jot") is a compact, URL-safe means of representing claims to be transferred between two parties. It's a standard way to securely transmit information between parties as a JSON object.

### JWT Structure
A JWT consists of three parts separated by dots (`.`):

```
header.payload.signature
```

#### 1. Header
Contains metadata about the token:
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

#### 2. Payload
Contains the claims (user data):
```json
{
  "userId": "12345",
  "username": "john_doe",
  "email": "john@example.com",
  "iat": 1516239022,
  "exp": 1516242622
}
```

#### 3. Signature
Verifies the token wasn't tampered with:
```
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret
)
```

### Installation
```bash
npm install jsonwebtoken
```

### Creating a JWT
```javascript
const jwt = require('jsonwebtoken');

const generateToken = (payload) => {
  const secret = process.env.JWT_SECRET; // Never hardcode secrets!
  const options = {
    expiresIn: '24h', // Token expires in 24 hours
  };
  
  return jwt.sign(payload, secret, options);
};

// Example
const userPayload = {
  userId: user._id,
  username: user.username,
  email: user.email
};

const token = generateToken(userPayload);
console.log(token);
// Output: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### Verifying a JWT
```javascript
const verifyToken = (token) => {
  try {
    const secret = process.env.JWT_SECRET;
    const decoded = jwt.verify(token, secret);
    return decoded;
  } catch (error) {
    return null; // Token is invalid or expired
  }
};

// Example
const decoded = verifyToken(token);
if (decoded) {
  console.log('User ID:', decoded.userId);
  console.log('Username:', decoded.username);
} else {
  console.log('Invalid token');
}
```

---

## 4. Token-Based Authentication Flow

### The Complete Flow
1. **User Registration**: User creates account with password
2. **Password Hashing**: Password is hashed and stored in database
3. **User Login**: User provides credentials
4. **Token Generation**: Server generates JWT and sends to client
5. **Token Storage**: Client stores token (localStorage/cookies)
6. **Authenticated Requests**: Client includes token in API calls
7. **Token Verification**: Server verifies token before processing requests

### Flow Diagram
```
Client                    Server                    Database
  |                         |                         |
  |-- POST /register ------>|                         |
  |                         |-- Hash password ------->|
  |                         |<-- Store user ----------|
  |<-- User created --------|                         |
  |                         |                         |
  |-- POST /login --------->|                         |
  |                         |-- Verify credentials --->|
  |                         |<-- User data -----------|
  |                         |-- Generate JWT ---------|
  |<-- JWT token -----------|                         |
  |                         |                         |
  |-- GET /profile + JWT -->|                         |
  |                         |-- Verify JWT ----------->|
  |                         |<-- Valid token ---------|
  |                         |-- Get user data -------->|
  |                         |<-- User profile --------|
  |<-- Profile data --------|                         |
```

---

## 5. Implementing Protected Routes

### Creating Authentication Middleware
```javascript
// middleware/auth.js
const jwt = require('jsonwebtoken');

const authenticateToken = (req, res, next) => {
  const authHeader = req.headers['authorization'];
  const token = authHeader && authHeader.split(' ')[1]; // Bearer TOKEN

  if (!token) {
    return res.status(401).json({ error: 'Access token required' });
  }

  jwt.verify(token, process.env.JWT_SECRET, (err, user) => {
    if (err) {
      return res.status(403).json({ error: 'Invalid or expired token' });
    }
    req.user = user; // Add user data to request
    next();
  });
};

module.exports = authenticateToken;
```

### Using the Middleware
```javascript
// routes/protected.js
const express = require('express');
const router = express.Router();
const authenticateToken = require('../middleware/auth');

// Protected route - requires authentication
router.get('/profile', authenticateToken, (req, res) => {
  res.json({
    message: 'Welcome to your profile!',
    user: req.user
  });
});

// Another protected route
router.get('/dashboard', authenticateToken, (req, res) => {
  res.json({
    message: 'Dashboard data',
    userId: req.user.userId
  });
});

module.exports = router;
```

### Complete Authentication Routes
```javascript
// routes/auth.js
const express = require('express');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const User = require('../models/User');

const router = express.Router();

// Register
router.post('/register', async (req, res) => {
  try {
    const { username, email, password } = req.body;

    // Check if user exists
    const existingUser = await User.findOne({ email });
    if (existingUser) {
      return res.status(400).json({ error: 'User already exists' });
    }

    // Hash password
    const hashedPassword = await bcrypt.hash(password, 10);

    // Create user
    const user = new User({
      username,
      email,
      password: hashedPassword
    });

    await user.save();

    // Generate token
    const token = jwt.sign(
      { userId: user._id, username: user.username },
      process.env.JWT_SECRET,
      { expiresIn: '24h' }
    );

    res.status(201).json({
      message: 'User created successfully',
      token,
      user: { id: user._id, username: user.username, email: user.email }
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Login
router.post('/login', async (req, res) => {
  try {
    const { email, password } = req.body;

    // Find user
    const user = await User.findOne({ email });
    if (!user) {
      return res.status(401).json({ error: 'Invalid credentials' });
    }

    // Check password
    const isMatch = await bcrypt.compare(password, user.password);
    if (!isMatch) {
      return res.status(401).json({ error: 'Invalid credentials' });
    }

    // Generate token
    const token = jwt.sign(
      { userId: user._id, username: user.username },
      process.env.JWT_SECRET,
      { expiresIn: '24h' }
    );

    res.json({
      message: 'Login successful',
      token,
      user: { id: user._id, username: user.username, email: user.email }
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

module.exports = router;
```

---

## 6. Best Practices

### Security Best Practices
1. **Never hardcode secrets** - Use environment variables
2. **Use HTTPS** - Always use HTTPS in production
3. **Set token expiration** - Don't let tokens live forever
4. **Use strong passwords** - Implement password validation
5. **Hash passwords** - Always hash passwords before storing
6. **Validate inputs** - Sanitize and validate all user inputs

### JWT Best Practices
1. **Keep payload small** - Don't store sensitive data in JWT
2. **Use short expiration** - 15-30 minutes for sensitive operations
3. **Implement refresh tokens** - For better user experience
4. **Use strong secrets** - At least 32 characters long
5. **Rotate secrets** - Change JWT secrets periodically

### Environment Variables Setup
```bash
# .env file
JWT_SECRET=your_super_secret_key_at_least_32_characters_long
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/your_database
```

---

## 7. Common Pitfalls & Solutions

### Pitfall 1: Storing Sensitive Data in JWT
❌ **Wrong:**
```javascript
const token = jwt.sign({
  userId: user._id,
  email: user.email,
  password: user.password // NEVER do this!
}, secret);
```

✅ **Correct:**
```javascript
const token = jwt.sign({
  userId: user._id,
  username: user.username
}, secret);
```

### Pitfall 2: Not Handling Token Expiration
❌ **Wrong:**
```javascript
// No expiration check
jwt.verify(token, secret);
```

✅ **Correct:**
```javascript
try {
  const decoded = jwt.verify(token, secret);
  // Token is valid
} catch (error) {
  if (error.name === 'TokenExpiredError') {
    // Handle expired token
    return res.status(401).json({ error: 'Token expired' });
  }
  // Handle other errors
}
```

### Pitfall 3: Hardcoding Secrets
❌ **Wrong:**
```javascript
const token = jwt.sign(payload, 'my_secret_key');
```

✅ **Correct:**
```javascript
const token = jwt.sign(payload, process.env.JWT_SECRET);
```

---

## 8. Testing Your Authentication

### Testing with Postman/Thunder Client

#### Register Endpoint
```
POST http://localhost:5000/api/auth/register
Content-Type: application/json

{
  "username": "testuser",
  "email": "test@example.com",
  "password": "password123"
}
```

#### Login Endpoint
```
POST http://localhost:5000/api/auth/login
Content-Type: application/json

{
  "email": "test@example.com",
  "password": "password123"
}
```

#### Protected Endpoint
```
GET http://localhost:5000/api/protected/profile
Authorization: Bearer YOUR_JWT_TOKEN_HERE
```

---

## Summary

Today we covered the fundamentals of authentication and JWT:

✅ **Authentication vs Authorization** - Understanding the difference
✅ **Password Security** - Hashing passwords with bcryptjs
✅ **JWT Basics** - Creating and verifying JSON Web Tokens
✅ **Authentication Flow** - Complete token-based authentication
✅ **Protected Routes** - Middleware to secure endpoints
✅ **Best Practices** - Security considerations and common pitfalls

Tomorrow we'll connect our React frontend to this authentication backend and create a complete authentication experience!

---

## 📋 Checklists

- [ ] Understand the difference between authentication and authorization
- [ ] Install and configure bcryptjs for password hashing
- [ ] Install and configure jsonwebtoken for JWT handling
- [ ] Create user registration endpoint with password hashing
- [ ] Create user login endpoint with JWT generation
- [ ] Implement authentication middleware for protected routes
- [ ] Set up environment variables for JWT secrets
- [ ] Test all authentication endpoints with Postman/Thunder Client
- [ ] Implement proper error handling for authentication flows
- [ ] Follow security best practices for password and token management

---

## 🚀 Next Steps

1. **Practice**: Create a simple authentication system from scratch
2. **Review**: Go through the code examples and understand each part
3. **Prepare**: Set up your React frontend for tomorrow's integration
4. **Research**: Look into refresh tokens for better user experience

Remember: Authentication is a critical security feature. Take your time to understand each concept thoroughly before moving to the next step!
