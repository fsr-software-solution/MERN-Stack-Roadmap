# Full Auth Flow: Complete Authentication System

## Overview

This guide walks you through building a complete authentication flow from signup to protected dashboard, including all the necessary components for a production-ready auth system.

## Complete Backend Auth System

### User Model

```javascript
// models/User.js
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');

const userSchema = new mongoose.Schema({
    name: {
        type: String,
        required: [true, 'Please provide a name'],
        trim: true,
        minlength: 2,
        maxlength: 50
    },
    email: {
        type: String,
        required: [true, 'Please provide an email'],
        unique: true,
        lowercase: true,
        match: [/^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,3})+$/, 'Please provide a valid email']
    },
    password: {
        type: String,
        required: [true, 'Please provide a password'],
        minlength: 6,
        select: false
    },
    role: {
        type: String,
        enum: ['user', 'admin'],
        default: 'user'
    },
    resetPasswordToken: String,
    resetPasswordExpire: Date,
    createdAt: {
        type: Date,
        default: Date.now
    }
});

// Hash password before saving
userSchema.pre('save', async function(next) {
    if (!this.isModified('password')) {
        return next();
    }
    
    const salt = await bcrypt.genSalt(10);
    this.password = await bcrypt.hash(this.password, salt);
    next();
});

// Compare password
userSchema.methods.matchPassword = async function(enteredPassword) {
    return await bcrypt.compare(enteredPassword, this.password);
};

// Generate JWT token
userSchema.methods.getSignedJwtToken = function() {
    return jwt.sign({ id: this._id }, process.env.JWT_SECRET, {
        expiresIn: process.env.JWT_EXPIRES_IN || '30d'
    });
};

module.exports = mongoose.model('User', userSchema);
```

### Auth Controller

```javascript
// controllers/authController.js
const User = require('../models/User');
const ErrorResponse = require('../utils/errorResponse');
const asyncHandler = require('../middleware/async');

// @desc    Register user
// @route   POST /api/v1/auth/register
// @access  Public
exports.register = asyncHandler(async (req, res, next) => {
    const { name, email, password, role } = req.body;

    // Create user
    const user = await User.create({
        name,
        email,
        password,
        role
    });

    sendTokenResponse(user, 201, res);
});

// @desc    Login user
// @route   POST /api/v1/auth/login
// @access  Public
exports.login = asyncHandler(async (req, res, next) => {
    const { email, password } = req.body;

    // Validate email & password
    if (!email || !password) {
        return next(new ErrorResponse('Please provide email and password', 400));
    }

    // Check for user
    const user = await User.findOne({ email }).select('+password');

    if (!user) {
        return next(new ErrorResponse('Invalid credentials', 401));
    }

    // Check if password matches
    const isMatch = await user.matchPassword(password);

    if (!isMatch) {
        return next(new ErrorResponse('Invalid credentials', 401));
    }

    sendTokenResponse(user, 200, res);
});

// @desc    Get current logged in user
// @route   GET /api/v1/auth/me
// @access  Private
exports.getMe = asyncHandler(async (req, res, next) => {
    const user = await User.findById(req.user.id);

    res.status(200).json({
        success: true,
        data: user
    });
});

// @desc    Update user details
// @route   PUT /api/v1/auth/updatedetails
// @access  Private
exports.updateDetails = asyncHandler(async (req, res, next) => {
    const fieldsToUpdate = {
        name: req.body.name,
        email: req.body.email
    };

    const user = await User.findByIdAndUpdate(req.user.id, fieldsToUpdate, {
        new: true,
        runValidators: true
    });

    res.status(200).json({
        success: true,
        data: user
    });
});

// @desc    Update password
// @route   PUT /api/v1/auth/updatepassword
// @access  Private
exports.updatePassword = asyncHandler(async (req, res, next) => {
    const { currentPassword, newPassword } = req.body;

    if (!currentPassword || !newPassword) {
        return next(new ErrorResponse('Please provide current and new password', 400));
    }

    const user = await User.findById(req.user.id).select('+password');

    // Check current password
    const isMatch = await user.matchPassword(currentPassword);

    if (!isMatch) {
        return next(new ErrorResponse('Password is incorrect', 401));
    }

    user.password = newPassword;
    await user.save();

    sendTokenResponse(user, 200, res);
});

// @desc    Log user out / clear cookie
// @route   GET /api/v1/auth/logout
// @access  Private
exports.logout = asyncHandler(async (req, res, next) => {
    res.cookie('token', 'none', {
        expires: new Date(Date.now() + 10 * 1000),
        httpOnly: true
    });

    res.status(200).json({
        success: true,
        data: {}
    });
});

// Helper function to send token response
const sendTokenResponse = (user, statusCode, res) => {
    const token = user.getSignedJwtToken();

    const options = {
        expires: new Date(
            Date.now() + process.env.JWT_COOKIE_EXPIRE * 24 * 60 * 60 * 1000
        ),
        httpOnly: true
    };

    if (process.env.NODE_ENV === 'production') {
        options.secure = true;
    }

    res
        .status(statusCode)
        .cookie('token', token, options)
        .json({
            success: true,
            token,
            user
        });
};
```

## Complete Frontend Auth System

### Auth Context

```javascript
// context/AuthContext.jsx
import React, { createContext, useState, useContext, useEffect } from 'react';
import api from '../utils/api';

const AuthContext = createContext(null);

export const useAuth = () => {
    const context = useContext(AuthContext);
    if (!context) {
        throw new Error('useAuth must be used within AuthProvider');
    }
    return context;
};

export const AuthProvider = ({ children }) => {
    const [user, setUser] = useState(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);

    useEffect(() => {
        checkAuth();
    }, []);

    const checkAuth = async () => {
        const token = localStorage.getItem('token');
        if (token) {
            try {
                const response = await api.get('/auth/me');
                setUser(response.data.data);
            } catch (err) {
                localStorage.removeItem('token');
            }
        }
        setLoading(false);
    };

    const register = async (userData) => {
        try {
            const response = await api.post('/auth/register', userData);
            localStorage.setItem('token', response.data.token);
            setUser(response.data.user);
            return response.data;
        } catch (err) {
            throw err.response?.data || { message: 'Registration failed' };
        }
    };

    const login = async (credentials) => {
        try {
            const response = await api.post('/auth/login', credentials);
            localStorage.setItem('token', response.data.token);
            setUser(response.data.user);
            return response.data;
        } catch (err) {
            throw err.response?.data || { message: 'Login failed' };
        }
    };

    const logout = async () => {
        try {
            await api.get('/auth/logout');
        } catch (err) {
            console.error('Logout error:', err);
        }
        localStorage.removeItem('token');
        setUser(null);
    };

    const updateUser = async (userData) => {
        try {
            const response = await api.put('/auth/updatedetails', userData);
            setUser(response.data.user);
            return response.data;
        } catch (err) {
            throw err.response?.data || { message: 'Update failed' };
        }
    };

    const updatePassword = async (passwordData) => {
        try {
            const response = await api.put('/auth/updatepassword', passwordData);
            return response.data;
        } catch (err) {
            throw err.response?.data || { message: 'Password update failed' };
        }
    };

    const value = {
        user,
        loading,
        error,
        register,
        login,
        logout,
        updateUser,
        updatePassword,
        isAuthenticated: !!user,
        isAdmin: user?.role === 'admin'
    };

    return (
        <AuthContext.Provider value={value}>
            {children}
        </AuthContext.Provider>
    );
};
```

### Dashboard Component

```javascript
// pages/Dashboard.jsx
import React from 'react';
import { useAuth } from '../context/AuthContext';
import { Link } from 'react-router-dom';
import './Dashboard.css';

const Dashboard = () => {
    const { user, logout, isAdmin } = useAuth();

    return (
        <div className="dashboard">
            <header className="dashboard-header">
                <h1>Welcome, {user?.name}!</h1>
                <span className="role-badge">{isAdmin ? 'Admin' : 'User'}</span>
            </header>

            <div className="dashboard-content">
                <div className="user-info-card">
                    <h2>Profile Information</h2>
                    <div className="info-item">
                        <label>Name:</label>
                        <span>{user?.name}</span>
                    </div>
                    <div className="info-item">
                        <label>Email:</label>
                        <span>{user?.email}</span>
                    </div>
                    <div className="info-item">
                        <label>Member since:</label>
                        <span>{new Date(user?.createdAt).toLocaleDateString()}</span>
                    </div>
                </div>

                <div className="dashboard-actions">
                    <Link to="/profile" className="action-btn">
                        Edit Profile
                    </Link>
                    <Link to="/change-password" className="action-btn">
                        Change Password
                    </Link>
                    <button onClick={logout} className="action-btn logout-btn">
                        Logout
                    </button>
                </div>

                {isAdmin && (
                    <div className="admin-section">
                        <h2>Admin Panel</h2>
                        <Link to="/admin/users" className="action-btn">
                            Manage Users
                        </Link>
                    </div>
                )}
            </div>
        </div>
    );
};

export default Dashboard;
```

## Key Takeaways

- Always hash passwords before storing
- Use JWT tokens for stateless authentication
- Store tokens securely (httpOnly cookies preferred)
- Implement protected routes for authenticated pages
- Provide clear error messages to users
- Validate all input on both frontend and backend
- Use async/await for cleaner code
- Implement proper error handling
- Separate concerns (controllers, models, routes)
- Always verify user identity before sensitive operations