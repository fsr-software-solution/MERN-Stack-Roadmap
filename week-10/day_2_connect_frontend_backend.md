# Day 2: Connect Frontend + Backend

## Overview

Today we'll bridge the gap between our React frontend and Node.js backend to create a seamless authentication experience. We'll learn how to make HTTP requests, handle authentication states, and create a complete login/register flow that connects our UI to our API.

## Learning Objectives

By the end of this lesson, you will be able to:
- Set up Axios for API communication
- Create authentication services in React
- Implement login and register forms
- Manage authentication state with React Context
- Handle protected routes in React
- Store and retrieve JWT tokens securely

---

## 1. Setting Up Axios for API Communication

### What is Axios?
Axios is a popular JavaScript library for making HTTP requests. It provides a simple, promise-based API and works seamlessly with React applications.

### Installation
```bash
npm install axios
```

### Creating an API Service
Create a dedicated file for API configuration:

```javascript
// src/services/api.js
import axios from 'axios';

const API_BASE_URL = process.env.REACT_APP_API_URL || 'http://localhost:5000/api';

// Create axios instance
const api = axios.create({
  baseURL: API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request interceptor to add auth token
api.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('token');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => {
    return Promise.reject(error);
  }
);

// Response interceptor to handle errors
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Token expired or invalid
      localStorage.removeItem('token');
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default api;
```

### Environment Variables
Create a `.env` file in your React project root:

```bash
# .env
REACT_APP_API_URL=http://localhost:5000/api
```

---

## 2. Creating Authentication Services

### Auth Service
Create a service to handle all authentication-related API calls:

```javascript
// src/services/authService.js
import api from './api';

export const authService = {
  // Register new user
  register: async (userData) => {
    const response = await api.post('/auth/register', userData);
    return response.data;
  },

  // Login user
  login: async (credentials) => {
    const response = await api.post('/auth/login', credentials);
    return response.data;
  },

  // Get current user profile
  getProfile: async () => {
    const response = await api.get('/auth/profile');
    return response.data;
  },

  // Logout user
  logout: () => {
    localStorage.removeItem('token');
    localStorage.removeItem('user');
  },

  // Check if user is authenticated
  isAuthenticated: () => {
    const token = localStorage.getItem('token');
    return !!token;
  },

  // Get stored user data
  getCurrentUser: () => {
    const user = localStorage.getItem('user');
    return user ? JSON.parse(user) : null;
  },

  // Store authentication data
  setAuthData: (token, user) => {
    localStorage.setItem('token', token);
    localStorage.setItem('user', JSON.stringify(user));
  },

  // Clear authentication data
  clearAuthData: () => {
    localStorage.removeItem('token');
    localStorage.removeItem('user');
  }
};
```

---

## 3. Authentication Context Provider

### Creating Auth Context
Use React Context to manage authentication state globally:

```javascript
// src/context/AuthContext.js
import React, { createContext, useContext, useState, useEffect } from 'react';
import { authService } from '../services/authService';

const AuthContext = createContext();

export const useAuth = () => {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within an AuthProvider');
  }
  return context;
};

export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  // Check authentication status on app load
  useEffect(() => {
    const initAuth = async () => {
      try {
        if (authService.isAuthenticated()) {
          const currentUser = authService.getCurrentUser();
          setUser(currentUser);
        }
      } catch (error) {
        console.error('Auth initialization error:', error);
        authService.clearAuthData();
      } finally {
        setLoading(false);
      }
    };

    initAuth();
  }, []);

  // Register function
  const register = async (userData) => {
    try {
      setLoading(true);
      setError(null);
      const response = await authService.register(userData);
      
      // Store auth data
      authService.setAuthData(response.token, response.user);
      setUser(response.user);
      
      return response;
    } catch (error) {
      const errorMessage = error.response?.data?.error || 'Registration failed';
      setError(errorMessage);
      throw new Error(errorMessage);
    } finally {
      setLoading(false);
    }
  };

  // Login function
  const login = async (credentials) => {
    try {
      setLoading(true);
      setError(null);
      const response = await authService.login(credentials);
      
      // Store auth data
      authService.setAuthData(response.token, response.user);
      setUser(response.user);
      
      return response;
    } catch (error) {
      const errorMessage = error.response?.data?.error || 'Login failed';
      setError(errorMessage);
      throw new Error(errorMessage);
    } finally {
      setLoading(false);
    }
  };

  // Logout function
  const logout = () => {
    authService.logout();
    setUser(null);
    setError(null);
  };

  // Clear error
  const clearError = () => {
    setError(null);
  };

  const value = {
    user,
    loading,
    error,
    register,
    login,
    logout,
    clearError,
    isAuthenticated: !!user
  };

  return (
    <AuthContext.Provider value={value}>
      {children}
    </AuthContext.Provider>
  );
};
```

### Integrating Auth Provider
Wrap your app with the AuthProvider:

```javascript
// src/App.js
import React from 'react';
import { BrowserRouter as Router } from 'react-router-dom';
import { AuthProvider } from './context/AuthContext';
import AppRoutes from './routes/AppRoutes';
import './App.css';

function App() {
  return (
    <AuthProvider>
      <Router>
        <div className="App">
          <AppRoutes />
        </div>
      </Router>
    </AuthProvider>
  );
}

export default App;
```

---

## 4. Creating Authentication Forms

### Custom Hook for Form Handling
```javascript
// src/hooks/useForm.js
import { useState } from 'react';

export const useForm = (initialValues, validationSchema) => {
  const [values, setValues] = useState(initialValues);
  const [errors, setErrors] = useState({});
  const [touched, setTouched] = useState({});

  const handleChange = (e) => {
    const { name, value } = e.target;
    setValues(prev => ({ ...prev, [name]: value }));
    
    // Validate field if it has been touched
    if (touched[name] && validationSchema[name]) {
      const fieldError = validationSchema[name](value);
      setErrors(prev => ({ ...prev, [name]: fieldError }));
    }
  };

  const handleBlur = (e) => {
    const { name } = e.target;
    setTouched(prev => ({ ...prev, [name]: true }));
    
    // Validate field on blur
    if (validationSchema[name]) {
      const fieldError = validationSchema[name](values[name]);
      setErrors(prev => ({ ...prev, [name]: fieldError }));
    }
  };

  const validate = () => {
    const newErrors = {};
    Object.keys(validationSchema).forEach(field => {
      const error = validationSchema[field](values[field]);
      if (error) {
        newErrors[field] = error;
      }
    });
    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const resetForm = () => {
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
    validate,
    resetForm
  };
};
```

### Registration Form Component
```javascript
// src/components/RegisterForm.js
import React, { useState } from 'react';
import { useAuth } from '../context/AuthContext';
import { useForm } from '../hooks/useForm';
import { useNavigate, Link } from 'react-router-dom';

const RegisterForm = () => {
  const navigate = useNavigate();
  const { register, loading, error, clearError } = useAuth();
  const [isSubmitting, setIsSubmitting] = useState(false);

  // Validation schema
  const validationSchema = {
    username: (value) => {
      if (!value) return 'Username is required';
      if (value.length < 3) return 'Username must be at least 3 characters';
      if (!/^[a-zA-Z0-9_]+$/.test(value)) return 'Username can only contain letters, numbers, and underscores';
      return '';
    },
    email: (value) => {
      if (!value) return 'Email is required';
      if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value)) return 'Invalid email format';
      return '';
    },
    password: (value) => {
      if (!value) return 'Password is required';
      if (value.length < 6) return 'Password must be at least 6 characters';
      if (!/(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/.test(value)) return 'Password must contain at least one uppercase letter, one lowercase letter, and one number';
      return '';
    },
    confirmPassword: (value) => {
      if (!value) return 'Please confirm your password';
      if (value !== values.password) return 'Passwords do not match';
      return '';
    }
  };

  const initialValues = {
    username: '',
    email: '',
    password: '',
    confirmPassword: ''
  };

  const {
    values,
    errors,
    touched,
    handleChange,
    handleBlur,
    validate,
    resetForm
  } = useForm(initialValues, validationSchema);

  const handleSubmit = async (e) => {
    e.preventDefault();
    
    if (!validate()) return;
    
    setIsSubmitting(true);
    clearError();
    
    try {
      await register({
        username: values.username,
        email: values.email,
        password: values.password
      });
      
      navigate('/dashboard');
    } catch (error) {
      // Error is handled by AuthContext
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <div className="auth-form">
      <h2>Create Account</h2>
      
      {error && <div className="error-message">{error}</div>}
      
      <form onSubmit={handleSubmit}>
        <div className="form-group">
          <label htmlFor="username">Username</label>
          <input
            type="text"
            id="username"
            name="username"
            value={values.username}
            onChange={handleChange}
            onBlur={handleBlur}
            className={touched.username && errors.username ? 'error' : ''}
          />
          {touched.username && errors.username && (
            <span className="error-text">{errors.username}</span>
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
            <span className="error-text">{errors.email}</span>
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
            <span className="error-text">{errors.password}</span>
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
            <span className="error-text">{errors.confirmPassword}</span>
          )}
        </div>

        <button
          type="submit"
          disabled={isSubmitting || loading}
          className="submit-btn"
        >
          {isSubmitting || loading ? 'Creating Account...' : 'Sign Up'}
        </button>
      </form>

      <div className="auth-footer">
        Already have an account? <Link to="/login">Sign In</Link>
      </div>
    </div>
  );
};

export default RegisterForm;
```

### Login Form Component
```javascript
// src/components/LoginForm.js
import React, { useState } from 'react';
import { useAuth } from '../context/AuthContext';
import { useForm } from '../hooks/useForm';
import { useNavigate, Link } from 'react-router-dom';

const LoginForm = () => {
  const navigate = useNavigate();
  const { login, loading, error, clearError } = useAuth();
  const [isSubmitting, setIsSubmitting] = useState(false);

  // Validation schema
  const validationSchema = {
    email: (value) => {
      if (!value) return 'Email is required';
      if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value)) return 'Invalid email format';
      return '';
    },
    password: (value) => {
      if (!value) return 'Password is required';
      return '';
    }
  };

  const initialValues = {
    email: '',
    password: ''
  };

  const {
    values,
    errors,
    touched,
    handleChange,
    handleBlur,
    validate
  } = useForm(initialValues, validationSchema);

  const handleSubmit = async (e) => {
    e.preventDefault();
    
    if (!validate()) return;
    
    setIsSubmitting(true);
    clearError();
    
    try {
      await login(values);
      navigate('/dashboard');
    } catch (error) {
      // Error is handled by AuthContext
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <div className="auth-form">
      <h2>Welcome Back</h2>
      
      {error && <div className="error-message">{error}</div>}
      
      <form onSubmit={handleSubmit}>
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
            <span className="error-text">{errors.email}</span>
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
            <span className="error-text">{errors.password}</span>
          )}
        </div>

        <button
          type="submit"
          disabled={isSubmitting || loading}
          className="submit-btn"
        >
          {isSubmitting || loading ? 'Signing In...' : 'Sign In'}
        </button>
      </form>

      <div className="auth-footer">
        Don't have an account? <Link to="/register">Sign Up</Link>
      </div>
    </div>
  );
};

export default LoginForm;
```

---

## 5. Protected Routes

### Protected Route Component
```javascript
// src/components/ProtectedRoute.js
import React from 'react';
import { Navigate } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';
import LoadingSpinner from './LoadingSpinner';

const ProtectedRoute = ({ children }) => {
  const { isAuthenticated, loading } = useAuth();

  if (loading) {
    return <LoadingSpinner />;
  }

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  return children;
};

export default ProtectedRoute;
```

### Public Route Component (for authenticated users)
```javascript
// src/components/PublicRoute.js
import React from 'react';
import { Navigate } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';
import LoadingSpinner from './LoadingSpinner';

const PublicRoute = ({ children }) => {
  const { isAuthenticated, loading } = useAuth();

  if (loading) {
    return <LoadingSpinner />;
  }

  if (isAuthenticated) {
    return <Navigate to="/dashboard" replace />;
  }

  return children;
};

export default PublicRoute;
```

### Setting Up Routes
```javascript
// src/routes/AppRoutes.js
import React from 'react';
import { Routes, Route } from 'react-router-dom';
import ProtectedRoute from '../components/ProtectedRoute';
import PublicRoute from '../components/PublicRoute';

// Pages
import HomePage from '../pages/HomePage';
import LoginPage from '../pages/LoginPage';
import RegisterPage from '../pages/RegisterPage';
import DashboardPage from '../pages/DashboardPage';
import ProfilePage from '../pages/ProfilePage';
import NotFoundPage from '../pages/NotFoundPage';

const AppRoutes = () => {
  return (
    <Routes>
      {/* Public routes */}
      <Route path="/" element={<HomePage />} />
      
      {/* Public routes (redirect if authenticated) */}
      <Route
        path="/login"
        element={
          <PublicRoute>
            <LoginPage />
          </PublicRoute>
        }
      />
      <Route
        path="/register"
        element={
          <PublicRoute>
            <RegisterPage />
          </PublicRoute>
        }
      />
      
      {/* Protected routes */}
      <Route
        path="/dashboard"
        element={
          <ProtectedRoute>
            <DashboardPage />
          </ProtectedRoute>
        }
      />
      <Route
        path="/profile"
        element={
          <ProtectedRoute>
            <ProfilePage />
          </ProtectedRoute>
        }
      />
      
      {/* 404 route */}
      <Route path="*" element={<NotFoundPage />} />
    </Routes>
  );
};

export default AppRoutes;
```

---

## 6. Authentication UI Components

### Loading Spinner
```javascript
// src/components/LoadingSpinner.js
import React from 'react';

const LoadingSpinner = ({ size = 'medium' }) => {
  const sizeClasses = {
    small: 'w-4 h-4',
    medium: 'w-8 h-8',
    large: 'w-12 h-12'
  };

  return (
    <div className="flex items-center justify-center">
      <div
        className={`${sizeClasses[size]} border-4 border-gray-200 border-t-blue-600 rounded-full animate-spin`}
      ></div>
    </div>
  );
};

export default LoadingSpinner;
```

### Navigation Bar with Auth
```javascript
// src/components/Navbar.js
import React from 'react';
import { Link, useNavigate } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';

const Navbar = () => {
  const { user, isAuthenticated, logout } = useAuth();
  const navigate = useNavigate();

  const handleLogout = () => {
    logout();
    navigate('/');
  };

  return (
    <nav className="navbar">
      <div className="nav-brand">
        <Link to="/">MyApp</Link>
      </div>
      
      <div className="nav-links">
        <Link to="/">Home</Link>
        
        {isAuthenticated ? (
          <>
            <Link to="/dashboard">Dashboard</Link>
            <Link to="/profile">Profile</Link>
            <div className="nav-user">
              <span>Welcome, {user?.username}</span>
              <button onClick={handleLogout} className="logout-btn">
                Logout
              </button>
            </div>
          </>
        ) : (
          <>
            <Link to="/login">Login</Link>
            <Link to="/register">Sign Up</Link>
          </>
        )}
      </div>
    </nav>
  );
};

export default Navbar;
```

---

## 7. Styling the Authentication Forms

### CSS for Auth Forms
```css
/* src/components/AuthForm.css */
.auth-form {
  max-width: 400px;
  margin: 2rem auto;
  padding: 2rem;
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.auth-form h2 {
  text-align: center;
  margin-bottom: 1.5rem;
  color: #333;
}

.form-group {
  margin-bottom: 1rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #555;
}

.form-group input {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
  transition: border-color 0.3s;
}

.form-group input:focus {
  outline: none;
  border-color: #007bff;
  box-shadow: 0 0 0 2px rgba(0, 123, 255, 0.25);
}

.form-group input.error {
  border-color: #dc3545;
}

.error-text {
  display: block;
  color: #dc3545;
  font-size: 0.875rem;
  margin-top: 0.25rem;
}

.error-message {
  background-color: #f8d7da;
  color: #721c24;
  padding: 0.75rem;
  border-radius: 4px;
  margin-bottom: 1rem;
  border: 1px solid #f5c6cb;
}

.submit-btn {
  width: 100%;
  padding: 0.75rem;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.3s;
}

.submit-btn:hover:not(:disabled) {
  background-color: #0056b3;
}

.submit-btn:disabled {
  background-color: #6c757d;
  cursor: not-allowed;
}

.auth-footer {
  text-align: center;
  margin-top: 1.5rem;
  padding-top: 1rem;
  border-top: 1px solid #eee;
}

.auth-footer a {
  color: #007bff;
  text-decoration: none;
}

.auth-footer a:hover {
  text-decoration: underline;
}
```

---

## 8. Error Handling & User Feedback

### Toast Notification Component
```javascript
// src/components/Toast.js
import React, { useEffect } from 'react';

const Toast = ({ message, type, onClose }) => {
  useEffect(() => {
    const timer = setTimeout(() => {
      onClose();
    }, 5000);

    return () => clearTimeout(timer);
  }, [onClose]);

  const typeClasses = {
    success: 'bg-green-500',
    error: 'bg-red-500',
    warning: 'bg-yellow-500',
    info: 'bg-blue-500'
  };

  return (
    <div className={`fixed top-4 right-4 p-4 rounded-lg text-white ${typeClasses[type]} z-50`}>
      <div className="flex items-center justify-between">
        <span>{message}</span>
        <button onClick={onClose} className="ml-4 text-white hover:text-gray-200">
          ×
        </button>
      </div>
    </div>
  );
};

export default Toast;
```

### Enhanced Error Handling in Auth Context
```javascript
// src/context/AuthContext.js (enhanced version)
import React, { createContext, useContext, useState, useEffect } from 'react';
import { authService } from '../services/authService';

const AuthContext = createContext();

export const useAuth = () => {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within an AuthProvider');
  }
  return context;
};

export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  // Show toast notification
  const showToast = (message, type = 'info') => {
    // This would integrate with your toast system
    console.log(`[${type.toUpperCase()}] ${message}`);
  };

  // Register function with enhanced error handling
  const register = async (userData) => {
    try {
      setLoading(true);
      setError(null);
      
      const response = await authService.register(userData);
      authService.setAuthData(response.token, response.user);
      setUser(response.user);
      
      showToast('Registration successful!', 'success');
      return response;
    } catch (error) {
      const errorMessage = error.response?.data?.error || 'Registration failed';
      setError(errorMessage);
      showToast(errorMessage, 'error');
      throw new Error(errorMessage);
    } finally {
      setLoading(false);
    }
  };

  // Login function with enhanced error handling
  const login = async (credentials) => {
    try {
      setLoading(true);
      setError(null);
      
      const response = await authService.login(credentials);
      authService.setAuthData(response.token, response.user);
      setUser(response.user);
      
      showToast('Login successful!', 'success');
      return response;
    } catch (error) {
      const errorMessage = error.response?.data?.error || 'Login failed';
      setError(errorMessage);
      showToast(errorMessage, 'error');
      throw new Error(errorMessage);
    } finally {
      setLoading(false);
    }
  };

  // ... rest of the context code
};
```

---

## 9. Testing the Integration

### Testing Checklist
1. **Registration Flow**
   - [ ] Fill out registration form with valid data
   - [ ] Submit form and check for successful registration
   - [ ] Verify redirect to dashboard
   - [ ] Check localStorage for token and user data

2. **Login Flow**
   - [ ] Fill out login form with registered credentials
   - [ ] Submit form and check for successful login
   - [ ] Verify redirect to dashboard
   - [ ] Check navbar shows logged-in state

3. **Protected Routes**
   - [ ] Try accessing dashboard without authentication (should redirect to login)
   - [ ] Access dashboard after authentication (should work)
   - [ ] Try accessing profile without authentication (should redirect)

4. **Logout Flow**
   - [ ] Click logout button
   - [ ] Verify redirect to home page
   - [ ] Check localStorage is cleared
   - [ ] Try accessing protected routes (should redirect)

5. **Error Handling**
   - [ ] Try registering with existing email
   - [ ] Try login with wrong password
   - [ ] Try submitting empty forms
   - [ ] Check error messages display correctly

### Debugging Tips
- **Check Network Tab**: Verify API requests are being made correctly
- **Console Logs**: Add console.log statements to track data flow
- **LocalStorage**: Check browser's localStorage for token and user data
- **Network Errors**: Use browser dev tools to inspect failed requests
- **CORS Issues**: Ensure backend allows requests from your frontend URL

---

## 10. Common Issues & Solutions

### Issue 1: CORS Errors
**Problem**: Browser blocks requests to backend
**Solution**: Configure CORS in backend
```javascript
// backend/server.js
const cors = require('cors');
app.use(cors({
  origin: 'http://localhost:3000', // Your frontend URL
  credentials: true
}));
```

### Issue 2: Token Not Being Sent
**Problem**: Protected routes return 401 errors
**Solution**: Check axios interceptor setup
```javascript
// Verify token is being added to headers
api.interceptors.request.use((config) => {
  console.log('Request headers:', config.headers);
  return config;
});
```

### Issue 3: State Not Updating
**Problem**: UI doesn't reflect authentication state
**Solution**: Ensure AuthProvider wraps the entire app
```javascript
// Check App.js structure
<AuthProvider>
  <Router>
    <AppRoutes />
  </Router>
</AuthProvider>
```

### Issue 4: Form Validation Not Working
**Problem**: Validation errors don't show
**Solution**: Check form validation logic
```javascript
// Ensure validation schema is properly defined
const validationSchema = {
  email: (value) => {
    if (!value) return 'Email is required';
    return '';
  }
};
```

---

## Summary

Today we successfully connected our React frontend to our Node.js backend:

✅ **Axios Setup** - Configured API service with interceptors
✅ **Authentication Services** - Created centralized auth API calls
✅ **React Context** - Implemented global authentication state management
✅ **Authentication Forms** - Built login and register forms with validation
✅ **Protected Routes** - Secured routes based on authentication status
✅ **Error Handling** - Added comprehensive error handling and user feedback
✅ **Testing** - Covered testing strategies and common issues

The authentication flow is now complete! Users can register, login, access protected routes, and logout seamlessly.

---

## 📋 Checklists

- [ ] Install and configure Axios for API communication
- [ ] Create authentication service with all CRUD operations
- [ ] Implement React Context for global authentication state
- [ ] Build registration form with client-side validation
- [ ] Build login form with error handling
- [ ] Create protected and public route components
- [ ] Set up routing with authentication guards
- [ ] Implement logout functionality
- [ ] Add loading states and error messages
- [ ] Test complete authentication flow end-to-end
- [ ] Handle CORS issues between frontend and backend
- [ ] Verify localStorage token management
- [ ] Test form validation for all edge cases

---

## 🚀 Next Steps

1. **Practice**: Implement additional features like password reset
2. **Enhance**: Add remember me functionality with persistent sessions
3. **Security**: Implement refresh tokens for better security
4. **UX**: Add loading skeletons and better transitions
5. **Testing**: Write unit tests for authentication components

Tomorrow we'll build a complete blog application with full authentication integration, putting everything we've learned into practice!
