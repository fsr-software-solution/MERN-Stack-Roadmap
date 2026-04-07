# Authentication & Authorization Basics

## Authentication vs Authorization

### Authentication (Who are you?)
Authentication verifies the identity of a user. It answers the question: "Are you really who you say you are?"

- Username/password login
- Social login (Google, Facebook)
- Two-factor authentication (2FA)
- Biometric authentication

### Authorization (What can you do?)
Authorization determines what resources and actions a user has access to. It answers the question: "Are you allowed to do this?"

- Role-based access control (RBAC)
- Permissions
- Resource ownership

## Password Hashing

Never store passwords in plain text. Always hash them before storing.

### Using bcryptjs

```bash
npm install bcryptjs
```

```javascript
const bcrypt = require('bcryptjs');

// Hash a password
const hashPassword = async (password) => {
    const salt = await bcrypt.genSalt(10);
    const hash = await bcrypt.hash(password, salt);
    return hash;
};

// Compare password with hash
const comparePassword = async (password, hash) => {
    const isMatch = await bcrypt.compare(password, hash);
    return isMatch;
};

// Usage
const password = 'mypassword123';
const hashedPassword = await hashPassword(password);
console.log(hashedPassword); // $2a$10$...

const isMatch = await comparePassword(password, hashedPassword);
console.log(isMatch); // true
```

### Integrating with Mongoose

```javascript
// models/User.js
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const userSchema = new mongoose.Schema({
    name: {
        type: String,
        required: [true, 'Please add a name'],
        trim: true
    },
    email: {
        type: String,
        required: [true, 'Please add an email'],
        unique: true,
        lowercase: true
    },
    password: {
        type: String,
        required: [true, 'Please add a password'],
        minlength: 6,
        select: false // Don't include in queries by default
    },
    role: {
        type: String,
        enum: ['user', 'admin'],
        default: 'user'
    }
}, {
    timestamps: true
});

// Hash password before saving
userSchema.pre('save', async function(next) {
    // Only hash if password is modified
    if (!this.isModified('password')) {
        return next();
    }

    try {
        const salt = await bcrypt.genSalt(10);
        this.password = await bcrypt.hash(this.password, salt);
        next();
    } catch (error) {
        next(error);
    }
});

// Compare entered password with hashed password
userSchema.methods.matchPassword = async function(enteredPassword) {
    return await bcrypt.compare(enteredPassword, this.password);
};

module.exports = mongoose.model('User', userSchema);
```

## Role-Based Access Control (RBAC)

### Defining Roles

```javascript
// models/User.js (add to schema)
const userSchema = new mongoose.Schema({
    // ... other fields
    role: {
        type: String,
        enum: ['user', 'moderator', 'admin'],
        default: 'user'
    },
    permissions: [{
        type: String,
        enum: ['create:post', 'delete:post', 'ban:user', 'edit:settings']
    }]
});
```

### Checking Permissions

```javascript
// middleware/authorization.js
const authorize = (...roles) => {
    return (req, res, next) => {
        if (!roles.includes(req.user.role)) {
            return res.status(403).json({
                success: false,
                message: `User role '${req.user.role}' is not authorized to access this route`
            });
        }
        next();
    };
};

// Usage in routes
router.post('/products', protect, authorize('admin'), createProduct);
router.put('/products/:id', protect, authorize('admin', 'moderator'), updateProduct);
```

## Complete Authentication Flow

### 1. User Registration

```javascript
// controllers/authController.js
const User = require('../models/User');
const { sendTokenResponse } = require('../utils/tokenUtils');

// @desc    Register user
// @route   POST /api/auth/register
// @access  Public
const register = async (req, res, next) => {
    try {
        const { name, email, password, role } = req.body;

        // Create user
        const user = await User.create({
            name,
            email,
            password,
            role: role || 'user'
        });

        sendTokenResponse(user, 201, res);
    } catch (error) {
        next(error);
    }
};
```

### 2. User Login

```javascript
// @desc    Login user
// @route   POST /api/auth/login
// @access  Public
const login = async (req, res, next) => {
    try {
        const { email, password } = req.body;

        // Validate email and password
        if (!email || !password) {
            return res.status(400).json({
                success: false,
                message: 'Please provide email and password'
            });
        }

        // Check for user (include password for comparison)
        const user = await User.findOne({ email }).select('+password');

        if (!user) {
            return res.status(401).json({
                success: false,
                message: 'Invalid credentials'
            });
        }

        // Check if password matches
        const isMatch = await user.matchPassword(password);

        if (!isMatch) {
            return res.status(401).json({
                success: false,
                message: 'Invalid credentials'
            });
        }

        sendTokenResponse(user, 200, res);
    } catch (error) {
        next(error);
    }
};
```

### 3. Get Current User

```javascript
// @desc    Get current logged in user
// @route   GET /api/auth/me
// @access  Private
const getMe = async (req, res, next) => {
    try {
        const user = await User.findById(req.user.id);

        res.status(200).json({
            success: true,
            data: user
        });
    } catch (error) {
        next(error);
    }
};
```

### 4. Logout

```javascript
// @desc    Logout user / clear cookie
// @route   GET /api/auth/logout
// @access  Private
const logout = async (req, res, next) => {
    res.cookie('token', 'none', {
        expires: new Date(Date.now() + 10 * 1000),
        httpOnly: true
    });

    res.status(200).json({
        success: true,
        message: 'Logged out successfully'
    });
};
```

## Token Utility Functions

```javascript
// utils/tokenUtils.js
const jwt = require('jsonwebtoken');

// Create JWT token
const signToken = (id) => {
    return jwt.sign({ id }, process.env.JWT_SECRET, {
        expiresIn: process.env.JWT_EXPIRES_IN || '30d'
    });
};

// Send token response
const sendTokenResponse = (user, statusCode, res) => {
    const token = signToken(user._id);

    const cookieOptions = {
        expires: new Date(
            Date.now() + process.env.JWT_COOKIE_EXPIRE * 24 * 60 * 60 * 1000
        ),
        httpOnly: true,
        secure: process.env.NODE_ENV === 'production', // Use secure cookies in production
        sameSite: 'strict'
    };

    // Remove password from output
    user.password = undefined;

    res
        .status(statusCode)
        .cookie('token', token, cookieOptions)
        .json({
            success: true,
            token,
            user
        });
};

module.exports = { signToken, sendTokenResponse };
```

## Protecting Routes

```javascript
// middleware/auth.js
const jwt = require('jsonwebtoken');
const User = require('../models/User');
const { ErrorResponse } = require('./error');

// Protect routes
const protect = async (req, res, next) => {
    let token;

    // Check for token in Authorization header
    if (
        req.headers.authorization &&
        req.headers.authorization.startsWith('Bearer')
    ) {
        token = req.headers.authorization.split(' ')[1];
    }
    // Check for token in cookie
    else if (req.cookies && req.cookies.token) {
        token = req.cookies.token;
    }

    // Make sure token exists
    if (!token) {
        return next(new ErrorResponse('Not authorized to access this route', 401));
    }

    try {
        // Verify token
        const decoded = jwt.verify(token, process.env.JWT_SECRET);

        // Get user from token
        req.user = await User.findById(decoded.id);

        if (!req.user) {
            return next(new ErrorResponse('User no longer exists', 401));
        }

        next();
    } catch (error) {
        return next(new ErrorResponse('Not authorized to access this route', 401));
    }
};

module.exports = protect;
```

## Key Takeaways

- Authentication verifies identity; authorization determines permissions
- Always hash passwords using bcrypt before storing
- Use `select: false` in Mongoose schemas to exclude sensitive fields
- Implement role-based access control for authorization
- Use JWT tokens for stateless authentication
- Store tokens in httpOnly cookies for security
- Always validate credentials before logging in
- Protect routes with authentication middleware
- Use strong, unique JWT secrets
- Set appropriate token expiration times