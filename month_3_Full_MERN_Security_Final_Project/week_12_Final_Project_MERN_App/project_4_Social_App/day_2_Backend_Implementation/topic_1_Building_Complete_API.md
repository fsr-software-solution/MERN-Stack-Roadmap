# Social App: Backend Implementation

## Overview

This guide walks you through building a complete backend API for the Social App, including user management, posts, follows, likes, comments, and notifications.

## Project Structure

```
social-app-backend/
├── src/
│   ├── config/
│   │   └── database.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── userController.js
│   │   ├── postController.js
│   │   └── notificationController.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Post.js
│   │   └── Notification.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── userRoutes.js
│   │   ├── postRoutes.js
│   │   └── notificationRoutes.js
│   ├── middleware/
│   │   ├── auth.js
│   │   └── error.js
│   └── app.js
├── .env
├── package.json
└── server.js
```

## Package.json

```json
{
    "name": "social-app-api",
    "version": "1.0.0",
    "main": "server.js",
    "scripts": {
        "start": "node server.js",
        "dev": "nodemon server.js"
    },
    "dependencies": {
        "express": "^4.18.0",
        "mongoose": "^7.0.0",
        "dotenv": "^16.0.0",
        "bcryptjs": "^2.4.3",
        "jsonwebtoken": "^9.0.0",
        "cors": "^2.8.5",
        "helmet": "^7.0.0",
        "express-rate-limit": "^6.0.0",
        "multer": "^1.4.5-lts.1",
        "sharp": "^0.32.0"
    },
    "devDependencies": {
        "nodemon": "^3.0.0"
    }
}
```

## Key Models

### User Model (src/models/User.js)

```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');

const UserSchema = new mongoose.Schema({
    username: {
        type: String,
        required: [true, 'Please add a username'],
        unique: true,
        lowercase: true,
        trim: true,
        maxlength: 30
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
        select: false
    },
    bio: {
        type: String,
        maxlength: 160
    },
    avatar: {
        type: String,
        default: '/default-avatar.jpg'
    },
    followers: [{
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User'
    }],
    following: [{
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User'
    }],
    createdAt: {
        type: Date,
        default: Date.now
    }
});

// Hash password
UserSchema.pre('save', async function(next) {
    if (!this.isModified('password')) return next();
    const salt = await bcrypt.genSalt(10);
    this.password = await bcrypt.hash(this.password, salt);
});

// Match password
UserSchema.methods.matchPassword = async function(enteredPassword) {
    return await bcrypt.compare(enteredPassword, this.password);
};

// Generate JWT
UserSchema.methods.getSignedJwtToken = function() {
    return jwt.sign({ id: this._id }, process.env.JWT_SECRET, {
        expiresIn: process.env.JWT_EXPIRES_IN
    });
};

module.exports = mongoose.model('User', UserSchema);
```

### Post Model (src/models/Post.js)

```javascript
const mongoose = require('mongoose');

const PostSchema = new mongoose.Schema({
    author: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User',
        required: true
    },
    content: {
        type: String,
        required: [true, 'Please add post content'],
        maxlength: 500
    },
    image: String,
    likes: [{
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User'
    }],
    comments: [{
        author: {
            type: mongoose.Schema.Types.ObjectId,
            ref: 'User',
            required: true
        },
        content: {
            type: String,
            required: true,
            maxlength: 200
        },
        createdAt: {
            type: Date,
            default: Date.now
        }
    }],
    hashtags: [String],
    createdAt: {
        type: Date,
        default: Date.now
    }
});

// Extract hashtags from content
PostSchema.pre('save', function(next) {
    const hashtagRegex = /#\w+/g;
    const matches = this.content.match(hashtagRegex);
    if (matches) {
        this.hashtags = [...new Set(matches.map(tag => tag.toLowerCase()))];
    }
    next();
});

module.exports = mongoose.model('Post', PostSchema);
```

### Notification Model (src/models/Notification.js)

```javascript
const mongoose = require('mongoose');

const NotificationSchema = new mongoose.Schema({
    recipient: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User',
        required: true
    },
    from: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User',
        required: true
    },
    type: {
        type: String,
        enum: ['like', 'comment', 'follow'],
        required: true
    },
    post: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'Post'
    },
    read: {
        type: Boolean,
        default: false
    },
    createdAt: {
        type: Date,
        default: Date.now
    }
});

module.exports = mongoose.model('Notification', NotificationSchema);
```

## Key Controllers

### User Controller (src/controllers/userController.js)

```javascript
const User = require('../models/User');
const Notification = require('../models/Notification');
const ErrorResponse = require('../middleware/error');

// @desc    Get user profile
// @route   GET /api/users/:id
// @access  Public
exports.getUserProfile = async (req, res, next) => {
    try {
        const user = await User.findById(req.params.id)
            .populate('followers', 'username avatar')
            .populate('following', 'username avatar');
        
        if (!user) {
            return next(new ErrorResponse('User not found', 404));
        }
        
        const postsCount = await require('../models/Post').countDocuments({ author: req.params.id });
        
        res.status(200).json({
            success: true,
            data: {
                ...user.toObject(),
                postsCount
            }
        });
    } catch (err) {
        next(err);
    }
};

// @desc    Follow user
// @route   POST /api/users/:id/follow
// @access  Private
exports.followUser = async (req, res, next) => {
    try {
        const userToFollow = await User.findById(req.params.id);
        
        if (!userToFollow) {
            return next(new ErrorResponse('User not found', 404));
        }
        
        if (userToFollow._id.toString() === req.user.id) {
            return next(new ErrorResponse('Cannot follow yourself', 400));
        }
        
        if (userToFollow.followers.includes(req.user.id)) {
            return next(new ErrorResponse('Already following this user', 400));
        }
        
        // Add to following/followers
        await User.findByIdAndUpdate(req.user.id, { $addToSet: { following: req.params.id } });
        await User.findByIdAndUpdate(req.params.id, { $addToSet: { followers: req.user.id } });
        
        // Create notification
        await Notification.create({
            recipient: req.params.id,
            from: req.user.id,
            type: 'follow'
        });
        
        res.status(200).json({ success: true, message: 'User followed successfully' });
    } catch (err) {
        next(err);
    }
};

// @desc    Unfollow user
// @route   DELETE /api/users/:id/follow
// @access  Private
exports.unfollowUser = async (req, res, next) => {
    try {
        const userToUnfollow = await User.findById(req.params.id);
        
        if (!userToUnfollow) {
            return next(new ErrorResponse('User not found', 404));
        }
        
        await User.findByIdAndUpdate(req.user.id, { $pull: { following: req.params.id } });
        await User.findByIdAndUpdate(req.params.id, { $pull: { followers: req.user.id } });
        
        res.status(200).json({ success: true, message: 'User unfollowed successfully' });
    } catch (err) {
        next(err);
    }
};

// @desc    Get user's posts
// @route   GET /api/users/:id/posts
// @access  Public
exports.getUserPosts = async (req, res, next) => {
    try {
        const posts = await require('../models/Post').find({ author: req.params.id })
            .populate('author', 'username avatar')
            .sort({ createdAt: -1 });
        
        res.status(200).json({ success: true, count: posts.length, data: posts });
    } catch (err) {
        next(err);
    }
};
```

### Post Controller (src/controllers/postController.js)

```javascript
const Post = require('../models/Post');
const User = require('../models/User');
const Notification = require('../models/Notification');
const ErrorResponse = require('../middleware/error');

// @desc    Get feed posts (from followed users)
// @route   GET /api/posts/feed
// @access  Private
exports.getFeedPosts = async (req, res, next) => {
    try {
        const user = await User.findById(req.user.id);
        
        // Get posts from followed users and own posts
        const posts = await Post.find({
            author: { $in: [...user.following, req.user.id] }
        })
            .populate('author', 'username avatar bio')
            .sort({ createdAt: -1 })
            .limit(50);
        
        res.status(200).json({ success: true, count: posts.length, data: posts });
    } catch (err) {
        next(err);
    }
};

// @desc    Create post
// @route   POST /api/posts
// @access  Private
exports.createPost = async (req, res, next) => {
    try {
        req.body.author = req.user.id;
        const post = await Post.create(req.body);
        
        const populatedPost = await Post.findById(post._id)
            .populate('author', 'username avatar bio');
        
        res.status(21).json({ success: true, data: populatedPost });
    } catch (err) {
        next(err);
    }
};

// @desc    Delete post
// @route   DELETE /api/posts/:id
// @access  Private
exports.deletePost = async (req, res, next) => {
    try {
        const post = await Post.findById(req.params.id);
        
        if (!post) {
            return next(new ErrorResponse('Post not found', 404));
        }
        
        if (post.author.toString() !== req.user.id) {
            return next(new ErrorResponse('Not authorized to delete this post', 403));
        }
        
        await post.deleteOne();
        res.status(200).json({ success: true, data: {} });
    } catch (err) {
        next(err);
    }
};

// @desc    Like post
// @route   POST /api/posts/:id/like
// @access  Private
exports.likePost = async (req, res, next) => {
    try {
        const post = await Post.findById(req.params.id);
        
        if (!post) {
            return next(new ErrorResponse('Post not found', 404));
        }
        
        if (post.likes.includes(req.user.id)) {
            return next(new ErrorResponse('Post already liked', 400));
        }
        
        post.likes.push(req.user.id);
        await post.save();
        
        // Create notification (don't notify own posts)
        if (post.author.toString() !== req.user.id) {
            await Notification.create({
                recipient: post.author,
                from: req.user.id,
                type: 'like',
                post: post._id
            });
        }
        
        res.status(200).json({ success: true, data: post });
    } catch (err) {
        next(err);
    }
};

// @desc    Unlike post
// @route   DELETE /api/posts/:id/like
// @access  Private
exports.unlikePost = async (req, res, next) => {
    try {
        const post = await Post.findById(req.params.id);
        
        if (!post) {
            return next(new ErrorResponse('Post not found', 404));
        }
        
        post.likes = post.likes.filter(id => id.toString() !== req.user.id);
        await post.save();
        
        res.status(200).json({ success: true, data: post });
    } catch (err) {
        next(err);
    }
};

// @desc    Add comment
// @route   POST /api/posts/:id/comments
// @access  Private
exports.addComment = async (req, res, next) => {
    try {
        const { content } = req.body;
        const post = await Post.findById(req.params.id);
        
        if (!post) {
            return next(new ErrorResponse('Post not found', 404));
        }
        
        post.comments.push({
            author: req.user.id,
            content
        });
        
        await post.save();
        
        // Create notification
        if (post.author.toString() !== req.user.id) {
            await Notification.create({
                recipient: post.author,
                from: req.user.id,
                type: 'comment',
                post: post._id
            });
        }
        
        const populatedPost = await Post.findById(post._id)
            .populate('author', 'username avatar')
            .populate('comments.author', 'username avatar');
        
        res.status(200).json({ success: true, data: populatedPost });
    } catch (err) {
        next(err);
    }
};

// @desc    Delete comment
// @route   DELETE /api/posts/:id/comments/:commentId
// @access  Private
exports.deleteComment = async (req, res, next) => {
    try {
        const post = await Post.findById(req.params.id);
        
        if (!post) {
            return next(new ErrorResponse('Post not found', 404));
        }
        
        const comment = post.comments.id(req.params.commentId);
        
        if (!comment) {
            return next(new ErrorResponse('Comment not found', 404));
        }
        
        // Only author of comment or post can delete
        if (comment.author.toString() !== req.user.id && post.author.toString() !== req.user.id) {
            return next(new ErrorResponse('Not authorized', 403));
        }
        
        comment.remove();
        await post.save();
        
        res.status(200).json({ success: true, data: {} });
    } catch (err) {
        next(err);
    }
};
```

### Notification Controller (src/controllers/notificationController.js)

```javascript
const Notification = require('../models/Notification');

// @desc    Get user notifications
// @route   GET /api/notifications
// @access  Private
exports.getNotifications = async (req, res, next) => {
    try {
        const notifications = await Notification.find({ recipient: req.user.id })
            .populate('from', 'username avatar')
            .populate('post', 'content image')
            .sort({ createdAt: -1 })
            .limit(50);
        
        const unreadCount = await Notification.countDocuments({
            recipient: req.user.id,
            read: false
        });
        
        res.status(200).json({
            success: true,
            count: notifications.length,
            unreadCount,
            data: notifications
        });
    } catch (err) {
        next(err);
    }
};

// @desc    Mark notification as read
// @route   PUT /api/notifications/:id/read
// @access  Private
exports.markAsRead = async (req, res, next) => {
    try {
        const notification = await Notification.findOneAndUpdate(
            { _id: req.params.id, recipient: req.user.id },
            { read: true },
            { new: true }
        );
        
        if (!notification) {
            return next(new ErrorResponse('Notification not found', 404));
        }
        
        res.status(200).json({ success: true, data: notification });
    } catch (err) {
        next(err);
    }
};
```

## Routes

### Post Routes (src/routes/postRoutes.js)

```javascript
const express = require('express');
const router = express.Router();
const { protect } = require('../middleware/auth');
const {
    getFeedPosts,
    createPost,
    deletePost,
    likePost,
    unlikePost,
    addComment,
    deleteComment
} = require('../controllers/postController');

router.use(protect);

router.get('/feed', getFeedPosts);
router.post('/', createPost);
router.delete('/:id', deletePost);
router.post('/:id/like', likePost);
router.delete('/:id/like', unlikePost);
router.post('/:id/comments', addComment);
router.delete('/:id/comments/:commentId', deleteComment);

module.exports = router;
```

## App Setup (src/app.js)

```javascript
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const rateLimit = require('express-rate-limit');
const connectDB = require('./config/database');
const errorHandler = require('./middleware/error').default;

const app = express();

connectDB();

app.use(helmet());
app.use(cors({ origin: process.env.ALLOWED_ORIGINS?.split(',') || 'http://localhost:3000' }));
app.use(express.json({ limit: '10mb' }));

const limiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    max: 100
});
app.use('/api', limiter);

app.use('/api/auth', require('./routes/authRoutes'));
app.use('/api/users', require('./routes/userRoutes'));
app.use('/api/posts', require('./routes/postRoutes'));
app.use('/api/notifications', require('./routes/notificationRoutes'));

app.use(errorHandler);

module.exports = app;
```

## Testing with Postman

### Authentication
1. Register: `POST /api/auth/register`
2. Login: `POST /api/auth/login`

### Users
3. Get profile: `GET /api/users/:id`
4. Follow: `POST /api/users/:id/follow`
5. Unfollow: `DELETE /api/users/:id/follow`

### Posts
6. Get feed: `GET /api/posts/feed`
7. Create post: `POST /api/posts`
8. Like: `POST /api/posts/:id/like`
9. Unlike: `DELETE /api/posts/:id/like`
10. Comment: `POST /api/posts/:id/comments`

### Notifications
11. Get notifications: `GET /api/notifications`

## Key Takeaways

- Use proper schema design for social features
- Implement follow/unfollow with notifications
- Handle likes and comments efficiently
- Create feed from followed users' posts
- Use populate for related data
- Implement proper authorization checks