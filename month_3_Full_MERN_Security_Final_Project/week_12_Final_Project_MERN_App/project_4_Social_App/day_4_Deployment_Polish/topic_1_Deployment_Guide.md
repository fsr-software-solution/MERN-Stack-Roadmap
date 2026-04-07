# Social App: Deployment + Polish

## Overview

This guide covers deploying your Social App to production, including real-time features, image handling, and scaling considerations.

## Pre-Deployment Checklist

### Backend
- [ ] Use MongoDB Atlas for production database
- [ ] Set `NODE_ENV=production`
- [ ] Configure CORS for production frontend URL
- [ ] Use strong JWT secret
- [ ] Set up image storage (Cloudinary or AWS S3)
- [ ] Implement rate limiting
- [ ] Add proper error logging

### Frontend
- [ ] Update API URL to production backend URL
- [ ] Build for production
- [ ] Optimize images and assets
- [ ] Enable HTTPS

## Real-Time Features with Socket.io

### Backend Setup

```bash
npm install socket.io
```

```javascript
// server.js
const http = require('http');
const { Server } = require('socket.io');
const app = require('./src/app');

const server = http.createServer(app);
const io = new Server(server, {
    cors: {
        origin: process.env.ALLOWED_ORIGINS?.split(',') || 'http://localhost:3000',
        methods: ['GET', 'POST']
    }
});

io.on('connection', (socket) => {
    console.log('User connected:', socket.id);

    socket.on('join', (userId) => {
        socket.join(userId);
    });

    socket.on('disconnect', () => {
        console.log('User disconnected:', socket.id);
    });
});

// Emit notifications
const emitNotification = (userId, notification) => {
    io.to(userId).emit('notification', notification);
};

module.exports = { app, server, io, emitNotification };
```

### Frontend Setup

```bash
npm install socket.io-client
```

```javascript
// src/utils/socket.js
import { io } from 'socket.io-client';

const socket = io(import.meta.env.VITE_API_URL.replace('/api', ''), {
    auth: {
        token: localStorage.getItem('token')
    }
});

export default socket;
```

```javascript
// In component
import socket from '../utils/socket';

useEffect(() => {
    socket.emit('join', user._id);
    
    socket.on('notification', (data) => {
        // Update notifications state
        setNotifications(prev => [data, ...prev]);
    });

    return () => {
        socket.off('notification');
    };
}, [user._id]);
```

## Image Upload with Cloudinary

### Backend Configuration

```bash
npm install cloudinary multer-storage-cloudinary
```

```javascript
// src/config/cloudinary.js
const cloudinary = require('cloudinary').v2;
const { CloudinaryStorage } = require('multer-storage-cloudinary');
const multer = require('multer');

cloudinary.config({
    cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
    api_key: process.env.CLOUDINARY_API_KEY,
    api_secret: process.env.CLOUDINARY_API_SECRET
});

const storage = new CloudinaryStorage({
    cloudinary: cloudinary,
    params: {
        folder: 'social-app',
        allowed_formats: ['jpg', 'jpeg', 'png', 'webp'],
        transformation: [{ width: 800, height: 800, crop: 'limit' }]
    }
});

const upload = multer({ storage });

module.exports = upload;
```

```javascript
// In post routes
const upload = require('../config/cloudinary');

router.post('/', protect, upload.single('image'), createPost);
```

## Security Best Practices

### 1. Content Moderation

```javascript
const badWords = require('bad-words');
const filter = new badWords();

// In post/comment creation
if (filter.isProfane(content)) {
    return next(new ErrorResponse('Content contains inappropriate language', 400));
}
```

### 2. Rate Limiting for Actions

```javascript
const rateLimit = require('express-rate-limit');

const followLimiter = rateLimit({
    windowMs: 60 * 60 * 1000, // 1 hour
    max: 50, // Limit follows per hour
    message: 'Too many follow requests, please try again later'
});

router.post('/:id/follow', protect, followLimiter, followUser);
```

### 3. Input Sanitization

```javascript
const sanitizeHtml = require('sanitize-html');

// Clean user input
const cleanContent = sanitizeHtml(content, {
    allowedTags: [],
    allowedAttributes: {}
});
```

## Performance Optimization

### 1. Pagination

```javascript
// In post controller
const page = parseInt(req.query.page) || 1;
const limit = parseInt(req.query.limit) || 20;
const skip = (page - 1) * limit;

const posts = await Post.find(query)
    .populate('author', 'username avatar')
    .sort({ createdAt: -1 })
    .skip(skip)
    .limit(limit);
```

### 2. Virtual Populating

```javascript
// Add virtual for post count
UserSchema.virtual('postsCount', {
    ref: 'Post',
    localField: '_id',
    foreignField: 'author',
    count: true
});

// Enable virtuals in queries
UserSchema.set('toJSON', { virtuals: true });
UserSchema.set('toObject', { virtuals: true });
```

### 3. Caching User Data

```javascript
const nodeCache = require('node-cache');
const userCache = new nodeCache({ stdTTL: 300 }); // 5 minutes

// Cache user profile
const getCachedUser = async (userId) => {
    const cached = userCache.get(userId);
    if (cached) return JSON.parse(cached);
    
    const user = await User.findById(userId);
    userCache.set(userId, JSON.stringify(user));
    return user;
};
```

## Database Indexing

```javascript
// Add indexes for better performance
UserSchema.index({ username: 1 });
PostSchema.index({ author: 1, createdAt: -1 });
PostSchema.index({ 'comments.author': 1 });
NotificationSchema.index({ recipient: 1, createdAt: -1 });
NotificationSchema.index({ read: 1 });
```

## Deployment Steps

### Backend (Render/Railway)

1. Set environment variables:
   - `MONGODB_URI` (MongoDB Atlas)
   - `JWT_SECRET`
   - `ALLOWED_ORIGINS`
   - `CLOUDINARY_*` (if using Cloudinary)

2. Deploy the application

### Frontend (Vercel)

1. Update `.env.production`:
```env
VITE_API_URL=https://your-social-app-api.onrender.com/api
```

2. Build and deploy:
```bash
npm run build
vercel --prod
```

## Testing Checklist

### Functional Testing
- [ ] User registration and login
- [ ] Creating and deleting posts
- [ ] Liking and unliking posts
- [ ] Adding and deleting comments
- [ ] Following and unfollowing users
- [ ] Viewing feed
- [ ] Viewing profiles
- [ ] Receiving notifications

### Performance Testing
- [ ] Feed loading time
- [ ] Image upload speed
- [ ] Real-time notification delivery
- [ ] Pagination working correctly

## Key Takeaways

- Use Socket.io for real-time notifications
- Implement image uploads with Cloudinary
- Add content moderation for user-generated content
- Use pagination for better performance
- Cache frequently accessed data
- Add proper database indexes
- Test thoroughly before deployment