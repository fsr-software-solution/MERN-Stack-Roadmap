# Day 4: Deployment & Production Setup

## Overview

Today we'll learn how to deploy our complete MERN blog application to production. We'll cover deployment strategies for both frontend and backend, set up MongoDB Atlas for cloud database hosting, configure environment variables for production, and implement best practices for a production-ready application.

## Learning Objectives

By the end of this lesson, you will be able to:
- Deploy React frontend to Vercel/Netlify
- Deploy Node.js backend to Render/Railway
- Set up MongoDB Atlas cloud database
- Configure production environment variables
- Implement CORS for production domains
- Set up custom domains and SSL certificates
- Monitor and debug production applications

---

## 1. Preparing for Production

### Code Preparation Checklist

#### Backend Preparation
```javascript
// backend/server.js - Production-ready server setup
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const mongoose = require('mongoose');
const rateLimit = require('express-rate-limit');
require('dotenv').config();

const app = express();

// Security middleware
app.use(helmet()); // Security headers

// Rate limiting
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100 // limit each IP to 100 requests per windowMs
});
app.use('/api/', limiter);

// CORS configuration
const corsOptions = {
  origin: process.env.NODE_ENV === 'production' 
    ? ['https://your-frontend-domain.vercel.app', 'https://your-custom-domain.com']
    : ['http://localhost:3000'],
  credentials: true,
  optionsSuccessStatus: 200
};
app.use(cors(corsOptions));

// Body parser middleware
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true, limit: '10mb' }));

// Database connection
mongoose.connect(process.env.MONGODB_URI)
  .then(() => console.log('Connected to MongoDB'))
  .catch(err => console.error('MongoDB connection error:', err));

// Routes
app.use('/api/auth', require('./routes/auth'));
app.use('/api/posts', require('./routes/posts'));
app.use('/api/comments', require('./routes/comments'));

// Health check endpoint
app.get('/health', (req, res) => {
  res.status(200).json({ 
    status: 'OK', 
    timestamp: new Date().toISOString(),
    environment: process.env.NODE_ENV 
  });
});

// Error handling middleware
app.use((error, req, res, next) => {
  console.error(error.stack);
  res.status(500).json({ 
    error: process.env.NODE_ENV === 'production' 
      ? 'Internal server error' 
      : error.message 
  });
});

// 404 handler
app.use('*', (req, res) => {
  res.status(404).json({ error: 'Route not found' });
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

#### Frontend Preparation
```javascript
// src/services/api.js - Production API configuration
import axios from 'axios';

const API_BASE_URL = process.env.REACT_APP_API_URL || 
  (process.env.NODE_ENV === 'production' 
    ? 'https://your-backend-domain.onrender.com/api' 
    : 'http://localhost:5000/api');

const api = axios.create({
  baseURL: API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
  },
  timeout: 10000, // 10 second timeout
});

// Request interceptor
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

// Response interceptor
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem('token');
      localStorage.removeItem('user');
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default api;
```

### Environment Variables Setup

#### Backend Environment Variables
```bash
# backend/.env
NODE_ENV=production
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/your-database
JWT_SECRET=your_super_secret_jwt_key_at_least_32_characters_long
JWT_EXPIRES_IN=7d
FRONTEND_URL=https://your-frontend-domain.vercel.app
```

#### Frontend Environment Variables
```bash
# frontend/.env.production
REACT_APP_API_URL=https://your-backend-domain.onrender.com/api
REACT_APP_ENV=production
```

---

## 2. MongoDB Atlas Setup

### Creating MongoDB Atlas Cluster

1. **Sign Up for MongoDB Atlas**
   - Go to [https://www.mongodb.com/atlas](https://www.mongodb.com/atlas)
   - Create a free account
   - Choose the "Free" plan (M0 Sandbox)

2. **Create a Cluster**
   - Click "Build a Cluster"
   - Choose cloud provider (AWS, Google Cloud, or Azure)
   - Select a region closest to your users
   - Leave cluster settings as default for free tier
   - Click "Create Cluster"

3. **Configure Security**
   - Create a database user:
     - Username: Your app username
     - Password: Generate a strong password
   - Add IP address:
     - For development: Add your current IP
     - For production: Add `0.0.0.0/0` (allows access from anywhere)

4. **Get Connection String**
   - Click "Connect" on your cluster
   - Choose "Connect your application"
   - Copy the connection string
   - Replace `<password>` with your database user password

### Connection String Format
```
mongodb+srv://username:password@cluster-name.mongodb.net/database-name?retryWrites=true&w=majority
```

### Database Setup
```javascript
// backend/config/database.js
const mongoose = require('mongoose');

const connectDB = async () => {
  try {
    const conn = await mongoose.connect(process.env.MONGODB_URI, {
      useNewUrlParser: true,
      useUnifiedTopology: true,
    });
    
    console.log(`MongoDB Connected: ${conn.connection.host}`);
    
    // Create indexes for better performance
    const db = conn.connection.db;
    
    // User indexes
    await db.collection('users').createIndex({ email: 1 }, { unique: true });
    await db.collection('users').createIndex({ username: 1 }, { unique: true });
    
    // Post indexes
    await db.collection('posts').createIndex({ title: 'text', content: 'text' });
    await db.collection('posts').createIndex({ author: 1 });
    await db.collection('posts').createIndex({ createdAt: -1 });
    
    // Comment indexes
    await db.collection('comments').createIndex({ post: 1 });
    await db.collection('comments').createIndex({ author: 1 });
    await db.collection('comments').createIndex({ createdAt: -1 });
    
  } catch (error) {
    console.error('Database connection error:', error);
    process.exit(1);
  }
};

module.exports = connectDB;
```

---

## 3. Frontend Deployment (Vercel)

### Deploying to Vercel

1. **Install Vercel CLI**
```bash
npm i -g vercel
```

2. **Login to Vercel**
```bash
vercel login
```

3. **Deploy from Project Root**
```bash
cd frontend
vercel
```

4. **Follow the Prompts**
   - Set up and deploy? → Yes
   - Which scope? → Your account
   - Link to existing project? → No
   - Project name? → your-blog-app
   - In which directory is your code located? → ./
   - Want to override settings? → No

5. **Configure Environment Variables**
```bash
vercel env add REACT_APP_API_URL production
# Enter your backend URL when prompted
```

### Vercel Configuration File
Create `vercel.json` in frontend root:
```json
{
  "version": 2,
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/static-build",
      "config": {
        "distDir": "build"
      }
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "/index.html"
    }
  ],
  "env": {
    "REACT_APP_API_URL": "@react-app-api-url"
  }
}
```

### Custom Domain Setup
1. Go to Vercel dashboard
2. Select your project
3. Go to "Settings" → "Domains"
4. Add your custom domain
5. Configure DNS records as instructed

---

## 4. Backend Deployment (Render)

### Deploying to Render

1. **Prepare Backend for Render**
   - Create `render.yaml` in backend root:
```yaml
services:
  - type: web
    name: blog-api
    env: node
    plan: free
    buildCommand: "npm install"
    startCommand: "npm start"
    envVars:
      - key: NODE_ENV
        value: production
      - key: PORT
        value: 5000
```

2. **Update package.json**
```json
{
  "name": "blog-backend",
  "version": "1.0.0",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "engines": {
    "node": ">=14.0.0"
  }
}
```

3. **Deploy via GitHub**
   - Push your backend code to GitHub
   - Go to [https://render.com](https://render.com)
   - Click "New" → "Web Service"
   - Connect your GitHub account
   - Select your repository
   - Configure settings:
     - Name: blog-api
     - Region: Choose closest to users
     - Branch: main
     - Root Directory: backend
     - Runtime: Node
     - Build Command: `npm install`
     - Start Command: `npm start`
     - Instance Type: Free

4. **Add Environment Variables**
   In Render dashboard → your service → Environment:
   ```
   NODE_ENV=production
   MONGODB_URI=your_mongodb_atlas_connection_string
   JWT_SECRET=your_jwt_secret
   JWT_EXPIRES_IN=7d
   FRONTEND_URL=https://your-frontend-domain.vercel.app
   ```

### Alternative: Railway Deployment

1. **Install Railway CLI**
```bash
npm install -g @railway/cli
```

2. **Login and Deploy**
```bash
railway login
cd backend
railway init
railway up
```

3. **Add Environment Variables**
```bash
railway variables set NODE_ENV=production
railway variables set MONGODB_URI=your_connection_string
railway variables set JWT_SECRET=your_jwt_secret
```

---

## 5. Production Security & Performance

### Security Best Practices

#### Helmet.js Configuration
```javascript
// backend/middleware/security.js
const helmet = require('helmet');

const securityMiddleware = helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'", "https://fonts.googleapis.com"],
      fontSrc: ["'self'", "https://fonts.gstatic.com"],
      imgSrc: ["'self'", "data:", "https:"],
      scriptSrc: ["'self'"],
    },
  },
  hsts: {
    maxAge: 31536000,
    includeSubDomains: true,
    preload: true
  }
});

module.exports = securityMiddleware;
```

#### Rate Limiting
```javascript
// backend/middleware/rateLimit.js
const rateLimit = require('express-rate-limit');

// General rate limiting
const generalLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // limit each IP to 100 requests per windowMs
  message: 'Too many requests from this IP, please try again later.'
});

// Strict rate limiting for auth routes
const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5, // limit each IP to 5 auth requests per windowMs
  message: 'Too many authentication attempts, please try again later.',
  skipSuccessfulRequests: true
});

module.exports = { generalLimiter, authLimiter };
```

### Performance Optimization

#### Caching Strategy
```javascript
// backend/middleware/cache.js
const NodeCache = require('node-cache');
const cache = new NodeCache({ stdTTL: 300 }); // 5 minutes cache

const cacheMiddleware = (duration = 300) => {
  return (req, res, next) => {
    const key = req.originalUrl;
    const cachedResponse = cache.get(key);
    
    if (cachedResponse) {
      return res.json(cachedResponse);
    }
    
    res.sendResponse = res.json;
    res.json = (body) => {
      cache.set(key, body, duration);
      res.sendResponse(body);
    };
    
    next();
  };
};

module.exports = cacheMiddleware;
```

#### Compression Middleware
```javascript
// backend/server.js
const compression = require('compression');
app.use(compression()); // Compress all responses
```

---

## 6. Monitoring & Debugging

### Logging Setup
```javascript
// backend/utils/logger.js
const winston = require('winston');

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  defaultMeta: { service: 'blog-api' },
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' }),
  ],
});

if (process.env.NODE_ENV !== 'production') {
  logger.add(new winston.transports.Console({
    format: winston.format.simple()
  }));
}

module.exports = logger;
```

### Health Check Endpoint
```javascript
// backend/routes/health.js
const express = require('express');
const mongoose = require('mongoose');
const router = express.Router();

router.get('/health', async (req, res) => {
  const health = {
    uptime: process.uptime(),
    message: 'OK',
    timestamp: Date.now(),
    environment: process.env.NODE_ENV,
    database: mongoose.connection.readyState === 1 ? 'connected' : 'disconnected'
  };
  
  res.status(200).json(health);
});

module.exports = router;
```

### Error Tracking (Sentry)
```javascript
// backend/utils/sentry.js
const Sentry = require('@sentry/node');

if (process.env.NODE_ENV === 'production') {
  Sentry.init({
    dsn: process.env.SENTRY_DSN,
    environment: process.env.NODE_ENV,
  });
}

module.exports = Sentry;
```

---

## 7. CI/CD Pipeline

### GitHub Actions for Backend
Create `.github/workflows/backend.yml`:
```yaml
name: Backend CI/CD

on:
  push:
    branches: [ main ]
    paths: [ 'backend/**' ]
  pull_request:
    branches: [ main ]
    paths: [ 'backend/**' ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
        cache-dependency-path: backend/package-lock.json
    
    - name: Install dependencies
      run: |
        cd backend
        npm ci
    
    - name: Run tests
      run: |
        cd backend
        npm test
      env:
        MONGODB_TEST_URI: mongodb://localhost:27017/test
    
    - name: Deploy to Render
      if: github.ref == 'refs/heads/main'
      run: |
        curl -X POST https://api.render.com/v1/services/srv-xxx/deploys \
          -H "Authorization: Bearer ${{ secrets.RENDER_API_KEY }}" \
          -H "Content-Type: application/json"
```

### GitHub Actions for Frontend
Create `.github/workflows/frontend.yml`:
```yaml
name: Frontend CI/CD

on:
  push:
    branches: [ main ]
    paths: [ 'frontend/**' ]
  pull_request:
    branches: [ main ]
    paths: [ 'frontend/**' ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
        cache-dependency-path: frontend/package-lock.json
    
    - name: Install dependencies
      run: |
        cd frontend
        npm ci
    
    - name: Run tests
      run: |
        cd frontend
        npm test -- --coverage --watchAll=false
    
    - name: Build
      run: |
        cd frontend
        npm run build
    
    - name: Deploy to Vercel
      if: github.ref == 'refs/heads/main'
      uses: amondnet/vercel-action@v20
      with:
        vercel-token: ${{ secrets.VERCEL_TOKEN }}
        vercel-org-id: ${{ secrets.ORG_ID }}
        vercel-project-id: ${{ secrets.PROJECT_ID }}
        working-directory: frontend
```

---

## 8. Production Checklist

### Pre-Deployment Checklist

#### Backend
- [ ] All environment variables are set
- [ ] MongoDB Atlas connection is working
- [ ] CORS is configured for production domains
- [ ] Rate limiting is implemented
- [ ] Security headers are configured
- [ ] Error handling is production-ready
- [ ] Health check endpoint is accessible
- [ ] Logs are properly configured
- [ ] Database indexes are created
- [ ] API endpoints are tested

#### Frontend
- [ ] Environment variables are set for production
- [ ] API URLs point to production backend
- [ ] Build process completes without errors
- [ ] All routes work correctly
- [ ] Authentication flow works end-to-end
- [ ] Responsive design is tested
- [ ] Error boundaries are implemented
- [ ] Loading states are properly handled
- [ ] Form validation works correctly
- [ ] Logout functionality clears all data

### Post-Deployment Checklist

#### Testing
- [ ] Visit frontend URL and verify it loads
- [ ] Test user registration and login
- [ ] Create a blog post
- [ ] Edit and delete the post
- [ ] Add comments to the post
- [ ] Test like/unlike functionality
- [ ] Verify protected routes work
- [ ] Test logout functionality
- [ ] Check mobile responsiveness
- [ ] Test error scenarios

#### Monitoring
- [ ] Check backend logs for errors
- [ ] Monitor API response times
- [ ] Verify database connection is stable
- [ ] Check for any CORS issues
- [ ] Monitor memory usage
- [ ] Set up alerts for downtime
- [ ] Test health check endpoint
- [ ] Verify SSL certificates are valid

---

## 9. Troubleshooting Common Issues

### CORS Issues
**Problem**: Frontend can't access backend API
**Solution**: 
```javascript
// backend/server.js
const cors = require('cors');
app.use(cors({
  origin: ['https://your-frontend-domain.vercel.app', 'http://localhost:3000'],
  credentials: true
}));
```

### Environment Variables Not Loading
**Problem**: App crashes due to missing environment variables
**Solution**:
```bash
# Verify variables are set in deployment platform
# For Render: Check Environment tab in service settings
# For Vercel: vercel env ls
```

### Database Connection Issues
**Problem**: MongoDB connection fails
**Solution**:
1. Check connection string format
2. Verify database user credentials
3. Ensure IP whitelist includes `0.0.0.0/0`
4. Check cluster status in MongoDB Atlas

### Build Failures
**Problem**: Frontend build fails
**Solution**:
1. Check for missing dependencies
2. Verify environment variables in `.env.production`
3. Check for TypeScript/ESLint errors
4. Ensure all imports are correct

### Slow Performance
**Problem**: Application is slow in production
**Solution**:
1. Add database indexes
2. Implement caching
3. Optimize images and assets
4. Use CDN for static assets
5. Enable gzip compression

---

## 10. Advanced Production Features

### Custom Domain Setup

#### Vercel Custom Domain
1. Go to Vercel dashboard → Project → Settings → Domains
2. Add your custom domain
3. Configure DNS records:
   ```
   Type: CNAME
   Name: @
   Value: cname.vercel-dns.com
   ```

#### Render Custom Domain
1. Go to Render dashboard → Service → Settings → Custom Domains
2. Add your custom domain
3. Configure DNS records as shown in Render dashboard

### SSL Certificate Management
Both Vercel and Render provide free SSL certificates automatically. For custom domains:
- SSL is provisioned automatically
- Certificates renew automatically
- HTTPS redirects are handled by the platform

### Analytics Integration

#### Google Analytics
```javascript
// src/components/Analytics.js
import React, { useEffect } from 'react';

const Analytics = () => {
  useEffect(() => {
    if (process.env.NODE_ENV === 'production') {
      const script = document.createElement('script');
      script.src = `https://www.googletagmanager.com/gtag/js?id=${process.env.REACT_APP_GA_ID}`;
      script.async = true;
      document.head.appendChild(script);

      window.dataLayer = window.dataLayer || [];
      function gtag(){dataLayer.push(arguments);}
      gtag('js', new Date());
      gtag('config', process.env.REACT_APP_GA_ID);
    }
  }, []);

  return null;
};

export default Analytics;
```

### Performance Monitoring

#### Web Vitals
```javascript
// src/utils/reportWebVitals.js
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';

const reportWebVitals = (onPerfEntry) => {
  if (onPerfEntry && onPerfEntry instanceof Function) {
    getCLS(onPerfEntry);
    getFID(onPerfEntry);
    getFCP(onPerfEntry);
    getLCP(onPerfEntry);
    getTTFB(onPerfEntry);
  }
};

export default reportWebVitals;
```

---

## Summary

Today we successfully deployed our complete MERN blog application to production:

✅ **MongoDB Atlas** - Set up cloud database with proper security
✅ **Frontend Deployment** - Deployed React app to Vercel with custom domain
✅ **Backend Deployment** - Deployed Node.js API to Render with environment variables
✅ **Security Configuration** - Implemented CORS, rate limiting, and security headers
✅ **Performance Optimization** - Added caching, compression, and monitoring
✅ **CI/CD Pipeline** - Set up automated deployment with GitHub Actions
✅ **Production Monitoring** - Implemented logging, health checks, and error tracking
✅ **Troubleshooting** - Covered common deployment issues and solutions

Your MERN blog application is now live and accessible to users worldwide!

---

## 📋 Checklists

### Pre-Deployment
- [ ] Set up MongoDB Atlas cluster and get connection string
- [ ] Configure all backend environment variables
- [ ] Set up frontend production environment variables
- [ ] Implement CORS for production domains
- [ ] Add security middleware (helmet, rate limiting)
- [ ] Create health check endpoint
- [ ] Set up proper error handling
- [ ] Add database indexes for performance
- [ ] Test application locally with production settings

### Deployment
- [ ] Deploy backend to Render/Railway
- [ ] Deploy frontend to Vercel/Netlify
- [ ] Configure custom domains (optional)
- [ ] Set up SSL certificates
- [ ] Verify all environment variables are loaded
- [ ] Test API endpoints in production
- [ ] Test frontend-backend connectivity
- [ ] Set up monitoring and logging

### Post-Deployment
- [ ] Test complete user registration flow
- [ ] Test login and authentication
- [ ] Create, edit, and delete blog posts
- [ ] Test comment system
- [ ] Verify authorization (users can't edit others' content)
- [ ] Test mobile responsiveness
- [ ] Check performance and load times
- [ ] Set up analytics tracking
- [ ] Monitor error logs and fix any issues
- [ ] Test error scenarios and edge cases

### Maintenance
- [ ] Set up automated backups for database
- [ ] Configure monitoring alerts
- [ ] Set up log rotation
- [ ] Plan for scaling (if needed)
- [ ] Document deployment process
- [ ] Create rollback plan
- [ ] Set up staging environment
- [ ] Regular security updates

---

## 🚀 Next Steps

1. **Enhance Features**: Add search, user profiles, notifications
2. **Scale Up**: Move to paid plans for better performance
3. **SEO Optimization**: Implement server-side rendering with Next.js
4. **Advanced Analytics**: Set up detailed user behavior tracking
5. **A/B Testing**: Implement feature flags and testing framework
6. **Mobile App**: Create React Native mobile applications
7. **Microservices**: Split into microservices architecture
8. **DevOps**: Implement Kubernetes for container orchestration

Congratulations! You've successfully built and deployed a complete full-stack MERN application with authentication, demonstrating all the key skills needed for modern web development!
