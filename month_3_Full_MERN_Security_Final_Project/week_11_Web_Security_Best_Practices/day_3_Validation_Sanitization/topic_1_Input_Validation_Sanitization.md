# Input Validation & Sanitization

## Overview

Input validation and sanitization are critical security measures that protect your application from malicious data, injection attacks, and invalid data entry. This guide covers best practices for validating and sanitizing user input in both Express.js backend and React frontend.

## Why Validate and Sanitize?

- **Security**: Prevent injection attacks (SQL injection, XSS, etc.)
- **Data Integrity**: Ensure data is in the expected format
- **User Experience**: Provide immediate feedback on invalid input
- **Business Logic**: Enforce application rules

## Backend Validation with express-validator

### Installation

```bash
npm install express-validator
```

### Basic Validation

```javascript
const { body, validationResult } = require('express-validator');

// Validation middleware
const validateUser = [
    body('name')
        .trim()
        .notEmpty().withMessage('Name is required')
        .isLength({ min: 2, max: 50 }).withMessage('Name must be between 2 and 50 characters')
        .matches(/^[a-zA-Z\s]+$/).withMessage('Name can only contain letters and spaces'),
    
    body('email')
        .trim()
        .notEmpty().withMessage('Email is required')
        .isEmail().withMessage('Please provide a valid email')
        .normalizeEmail(),
    
    body('password')
        .notEmpty().withMessage('Password is required')
        .isLength({ min: 8 }).withMessage('Password must be at least 8 characters')
        .matches(/\d/).withMessage('Password must contain a number')
        .matches(/[a-zA-Z]/).withMessage('Password must contain a letter'),
    
    body('confirmPassword')
        .custom((value, { req }) => {
            if (value !== req.body.password) {
                throw new Error('Passwords do not match');
            }
            return true;
        }),
    
    (req, res, next) => {
        const errors = validationResult(req);
        if (!errors.isEmpty()) {
            return res.status(400).json({
                success: false,
                errors: errors.array().map(err => ({
                    field: err.param,
                    message: err.msg
                }))
            });
        }
        next();
    }
];

// Use in route
router.post('/register', validateUser, registerController);
```

### Common Validators

```javascript
const { body, check, param, query } = require('express-validator');

// String validators
body('username').isAlphanumeric();           // Only letters and numbers
body('website').isURL();                     // Valid URL
body('color').isHexColor();                  // Hex color code
body('text').isLength({ max: 500 });         // Max length

// Number validators
body('age').isInt({ min: 18, max: 120 });   // Integer between 18-120
body('price').isFloat({ min: 0 });           // Positive float

// Array validators
body('tags').isArray({ min: 1, max: 10 });   // Array with 1-10 items

// Date validators
body('birthdate').isDate();                  // Valid date

// Boolean validators
body('active').isBoolean();                  // Boolean value
```

### Sanitizers

```javascript
const { body, sanitizeBody } = require('express-validator');

// String sanitization
body('name').trim().escape(),                // Trim whitespace, escape HTML
body('description').stripLow(),              // Remove ASCII control characters
body('content').normalizeEmail(),            // Normalize email

// Number sanitization
body('age').toInt(),                         // Convert to integer
body('price').toFloat(),                     // Convert to float

// Boolean sanitization
body('active').toBoolean(),                  // Convert to boolean

// Array sanitization
body('tags').toArray(),                      // Convert to array
```

### Custom Validators

```javascript
const { body } = require('express-validator');

// Custom validator
body('username').custom((value) => {
    // Check if username contains only allowed characters
    const allowedChars = /^[a-zA-Z0-9_]+$/;
    if (!allowedChars.test(value)) {
        throw new Error('Username can only contain letters, numbers, and underscores');
    }
    
    // Check if username is reserved
    const reservedUsernames = ['admin', 'moderator', 'system'];
    if (reservedUsernames.includes(value.toLowerCase())) {
        throw new Error('This username is reserved');
    }
    
    return true;
});

// Async custom validator (for database checks)
body('email').custom(async (value) => {
    const user = await User.findOne({ email: value });
    if (user) {
        throw new Error('Email already in use');
    }
    return true;
});
```

## MongoDB/Mongoose Validation

### Schema Validation

```javascript
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
    name: {
        type: String,
        required: [true, 'Name is required'],
        minlength: [2, 'Name must be at least 2 characters'],
        maxlength: [50, 'Name cannot exceed 50 characters'],
        trim: true,
        match: [/^[a-zA-Z\s]+$/, 'Name can only contain letters and spaces']
    },
    email: {
        type: String,
        required: [true, 'Email is required'],
        unique: true,
        lowercase: true,
        trim: true,
        match: [/^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,3})+$/, 'Please provide a valid email']
    },
    password: {
        type: String,
        required: [true, 'Password is required'],
        minlength: [8, 'Password must be at least 8 characters'],
        select: false
    },
    age: {
        type: Number,
        min: [0, 'Age cannot be negative'],
        max: [120, 'Age cannot exceed 120']
    },
    phone: {
        type: String,
        validate: {
            validator: function(v) {
                return /^\+?[\d\s-]{10,}$/.test(v);
            },
            message: props => `${props.value} is not a valid phone number!`
        }
    },
    website: {
        type: String,
        validate: {
            validator: function(v) {
                return !v || /^(https?:\/\/)?([\da-z\.-]+)\.([a-z\.]{2,6})([\/\w \.-]*)*\/?$/.test(v);
            },
            message: 'Please provide a valid URL'
        }
    },
    role: {
        type: String,
        enum: {
            values: ['user', 'admin', 'moderator'],
            message: 'Role must be either user, admin, or moderator'
        },
        default: 'user'
    }
}, {
    timestamps: true
});

module.exports = mongoose.model('User', userSchema);
```

### Custom Validation Middleware

```javascript
userSchema.pre('save', function(next) {
    // Validate that admin users have company email
    if (this.role === 'admin' && !this.email.endsWith('@company.com')) {
        const error = new Error('Admin users must have a company email');
        error.statusCode = 400;
        return next(error);
    }
    next();
});
```

## Frontend Validation with React

### Form Validation Hook

```javascript
// hooks/useFormValidation.js
import { useState } from 'react';

const useFormValidation = (initialValues, validate) => {
    const [values, setValues] = useState(initialValues);
    const [errors, setErrors] = useState({});
    const [touched, setTouched] = useState({});

    const handleChange = (e) => {
        const { name, value } = e.target;
        setValues(prev => ({ ...prev, [name]: value }));
        
        // Validate on change if field was touched
        if (touched[name]) {
            const validationErrors = validate({ ...values, [name]: value });
            setErrors(prev => ({ ...prev, [name]: validationErrors[name] || '' }));
        }
    };

    const handleBlur = (e) => {
        const { name } = e.target;
        setTouched(prev => ({ ...prev, [name]: true }));
        const validationErrors = validate(values);
        setErrors(prev => ({ ...prev, [name]: validationErrors[name] || '' }));
    };

    const handleSubmit = (onSubmit) => (e) => {
        e.preventDefault();
        const validationErrors = validate(values);
        setErrors(validationErrors);
        setTouched(Object.keys(values).reduce((acc, key) => ({ ...acc, [key]: true }), {}));
        
        if (Object.keys(validationErrors).length === 0) {
            onSubmit(values);
        }
    };

    const reset = () => {
        setValues(initialValues);
        setErrors({});
        setTouched({});
    };

    return {
        values,
        errors,
        touched,
        handleChange,
        handleBlur,
        handleSubmit,
        reset,
        setValues
    };
};

export default useFormValidation;
```

### Validation Functions

```javascript
// utils/validators.js
export const validateEmail = (email) => {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!email) return 'Email is required';
    if (!emailRegex.test(email)) return 'Please provide a valid email';
    return '';
};

export const validatePassword = (password) => {
    if (!password) return 'Password is required';
    if (password.length < 8) return 'Password must be at least 8 characters';
    if (!/\d/.test(password)) return 'Password must contain a number';
    if (!/[a-zA-Z]/.test(password)) return 'Password must contain a letter';
    return '';
};

export const validateName = (name) => {
    if (!name || !name.trim()) return 'Name is required';
    if (name.length < 2) return 'Name must be at least 2 characters';
    if (name.length > 50) return 'Name cannot exceed 50 characters';
    if (!/^[a-zA-Z\s]+$/.test(name)) return 'Name can only contain letters and spaces';
    return '';
};

export const validateUsername = (username) => {
    if (!username) return 'Username is required';
    if (username.length < 3) return 'Username must be at least 3 characters';
    if (username.length > 20) return 'Username cannot exceed 20 characters';
    if (!/^[a-zA-Z0-9_]+$/.test(username)) return 'Username can only contain letters, numbers, and underscores';
    return '';
};

// Combined validation function
export const validateRegisterForm = (values) => {
    const errors = {};
    
    const nameError = validateName(values.name);
    if (nameError) errors.name = nameError;
    
    const emailError = validateEmail(values.email);
    if (emailError) errors.email = emailError;
    
    const passwordError = validatePassword(values.password);
    if (passwordError) errors.password = passwordError;
    
    if (values.password !== values.confirmPassword) {
        errors.confirmPassword = 'Passwords do not match';
    }
    
    return errors;
};
```

### Register Form Component

```javascript
// components/RegisterForm.jsx
import React from 'react';
import useFormValidation from '../hooks/useFormValidation';
import { validateRegisterForm } from '../utils/validators';
import './RegisterForm.css';

const RegisterForm = ({ onSubmit, loading }) => {
    const {
        values,
        errors,
        touched,
        handleChange,
        handleBlur,
        handleSubmit
    } = useFormValidation(
        {
            name: '',
            email: '',
            password: '',
            confirmPassword: ''
        },
        validateRegisterForm
    );

    return (
        <form onSubmit={handleSubmit(onSubmit)} className="register-form">
            <div className="form-group">
                <label htmlFor="name">Name</label>
                <input
                    type="text"
                    id="name"
                    name="name"
                    value={values.name}
                    onChange={handleChange}
                    onBlur={handleBlur}
                    className={touched.name && errors.name ? 'error' : ''}
                />
                {touched.name && errors.name && (
                    <span className="error-message">{errors.name}</span>
                )}
            </div>

            <div className="form-group">
                <label htmlFor="email">Email</label>
                <input
                    type="email"
                    id="email"
                    name="email"
                    value={values.email}
                    onChange={handleChange}
                    onBlur={handleBlur}
                    className={touched.email && errors.email ? 'error' : ''}
                />
                {touched.email && errors.email && (
                    <span className="error-message">{errors.email}</span>
                )}
            </div>

            <div className="form-group">
                <label htmlFor="password">Password</label>
                <input
                    type="password"
                    id="password"
                    name="password"
                    value={values.password}
                    onChange={handleChange}
                    onBlur={handleBlur}
                    className={touched.password && errors.password ? 'error' : ''}
                />
                {touched.password && errors.password && (
                    <span className="error-message">{errors.password}</span>
                )}
            </div>

            <div className="form-group">
                <label htmlFor="confirmPassword">Confirm Password</label>
                <input
                    type="password"
                    id="confirmPassword"
                    name="confirmPassword"
                    value={values.confirmPassword}
                    onChange={handleChange}
                    onBlur={handleBlur}
                    className={touched.confirmPassword && errors.confirmPassword ? 'error' : ''}
                />
                {touched.confirmPassword && errors.confirmPassword && (
                    <span className="error-message">{errors.confirmPassword}</span>
                )}
            </div>

            <button type="submit" disabled={loading}>
                {loading ? 'Creating Account...' : 'Register'}
            </button>
        </form>
    );
};

export default RegisterForm;
```

## Input Sanitization

### Sanitizing User Input

```javascript
const sanitize = require('sanitize-html');

// Sanitize HTML content
const sanitizeHTML = (html) => {
    return sanitize(html, {
        allowedTags: ['b', 'i', 'em', 'strong', 'a', 'p', 'br', 'ul', 'ol', 'li'],
        allowedAttributes: {
            'a': ['href']
        },
        allowedSchemes: ['http', 'https']
    });
};

// Usage in Express
router.post('/comment', (req, res) => {
    const { content } = req.body;
    
    // Sanitize before saving
    const sanitizedContent = sanitizeHTML(content);
    
    // Save to database
    Comment.create({ content: sanitizedContent });
});
```

### XSS Prevention

```javascript
const DOMPurify = require('dompurify');

// In React, content is escaped by default
// But when using dangerouslySetInnerHTML, use DOMPurify
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(userContent) }} />

// In Express, use xss-clean middleware
const xss = require('xss-clean');
app.use(xss());
```

## Key Takeaways

- Always validate input on both frontend and backend
- Use express-validator for Express.js validation
- Leverage Mongoose schema validation
- Sanitize HTML content to prevent XSS
- Never trust user input
- Provide clear error messages
- Validate data types, lengths, and formats
- Use custom validators for complex rules
- Escape output when displaying user content
- Implement rate limiting on validation-heavy endpoints