# Task Manager: Backend Implementation

## Overview

This guide walks you through building a complete backend API for the Task Manager application, including authentication, CRUD operations for projects and tasks, and best practices.

## Project Structure

```
task-manager-backend/
├── src/
│   ├── config/
│   │   └── database.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── projectController.js
│   │   └── taskController.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Project.js
│   │   └── Task.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── projectRoutes.js
│   │   └── taskRoutes.js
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
    "name": "task-manager-api",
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
        "express-validator": "^7.0.0"
    },
    "devDependencies": {
        "nodemon": "^3.0.0"
    }
}
```

## Environment Variables

```env
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/task-manager
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRES_IN=30d
ALLOWED_ORIGINS=http://localhost:3000
```

## Models

### User Model (src/models/User.js)

```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');

const UserSchema = new mongoose.Schema({
    name: {
        type: String,
        required: [true, 'Please add a name'],
        trim: true
    },
    email: {
        type: String,
        required: [true, 'Please add an email'],
        unique: true,
        lowercase: true,
        match: [
            /^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,3})+$/,
            'Please add a valid email'
        ]
    },
    password: {
        type: String,
        required: [true, 'Please add a password'],
        minlength: 6,
        select: false
    },
    createdAt: {
        type: Date,
        default: Date.now
    }
});

// Hash password before saving
UserSchema.pre('save', async function(next) {
    if (!this.isModified('password')) return next();
    const salt = await bcrypt.genSalt(10);
    this.password = await bcrypt.hash(this.password, salt);
});

// Match password for login
UserSchema.methods.matchPassword = async function(enteredPassword) {
    return await bcrypt.compare(enteredPassword, this.password);
};

// Generate JWT token
UserSchema.methods.getSignedJwtToken = function() {
    return jwt.sign({ id: this._id }, process.env.JWT_SECRET, {
        expiresIn: process.env.JWT_EXPIRES_IN
    });
};

module.exports = mongoose.model('User', UserSchema);
```

### Project Model (src/models/Project.js)

```javascript
const mongoose = require('mongoose');

const ProjectSchema = new mongoose.Schema({
    name: {
        type: String,
        required: [true, 'Please add a project name'],
        trim: true,
        maxlength: [100, 'Name cannot exceed 100 characters']
    },
    description: {
        type: String,
        trim: true,
        maxlength: [500, 'Description cannot exceed 500 characters']
    },
    user: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User',
        required: true
    },
    color: {
        type: String,
        default: '#3B82F6'
    },
    createdAt: {
        type: Date,
        default: Date.now
    },
    updatedAt: {
        type: Date
    }
});

// Update the updatedAt timestamp before saving
ProjectSchema.pre('save', function(next) {
    this.updatedAt = Date.now();
    next();
});

module.exports = mongoose.model('Project', ProjectSchema);
```

### Task Model (src/models/Task.js)

```javascript
const mongoose = require('mongoose');

const TaskSchema = new mongoose.Schema({
    title: {
        type: String,
        required: [true, 'Please add a task title'],
        trim: true,
        maxlength: [200, 'Title cannot exceed 200 characters']
    },
    description: {
        type: String,
        trim: true,
        maxlength: [2000, 'Description cannot exceed 2000 characters']
    },
    project: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'Project',
        required: true
    },
    user: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User',
        required: true
    },
    status: {
        type: String,
        enum: ['todo', 'in-progress', 'done'],
        default: 'todo'
    },
    priority: {
        type: String,
        enum: ['low', 'medium', 'high'],
        default: 'medium'
    },
    dueDate: {
        type: Date
    },
    completedAt: {
        type: Date
    },
    createdAt: {
        type: Date,
        default: Date.now
    },
    updatedAt: {
        type: Date
    }
});

// Update the updatedAt timestamp before saving
TaskSchema.pre('save', function(next) {
    this.updatedAt = Date.now();
    
    // Set completedAt when status changes to done
    if (this.status === 'done' && !this.completedAt) {
        this.completedAt = Date.now();
    }
    
    // Clear completedAt if status is not done
    if (this.status !== 'done') {
        this.completedAt = undefined;
    }
    
    next();
});

module.exports = mongoose.model('Task', TaskSchema);
```

## Controllers

### Auth Controller (src/controllers/authController.js)

```javascript
const User = require('../models/User');
const ErrorResponse = require('../middleware/error');

// @desc    Register a new user
// @route   POST /api/auth/register
// @access  Public
exports.register = async (req, res, next) => {
    const { name, email, password } = req.body;
    
    try {
        const user = await User.create({ name, email, password });
        sendTokenResponse(user, 201, res);
    } catch (err) {
        next(err);
    }
};

// @desc    Login user
// @route   POST /api/auth/login
// @access  Public
exports.login = async (req, res, next) => {
    const { email, password } = req.body;
    
    // Validate email & password
    if (!email || !password) {
        return next(new ErrorResponse('Please provide email and password', 400));
    }
    
    try {
        const user = await User.findOne({ email }).select('+password');
        
        if (!user) {
            return next(new ErrorResponse('Invalid credentials', 401));
        }
        
        const isMatch = await user.matchPassword(password);
        
        if (!isMatch) {
            return next(new ErrorResponse('Invalid credentials', 401));
        }
        
        sendTokenResponse(user, 200, res);
    } catch (err) {
        next(err);
    }
};

// @desc    Get current logged in user
// @route   GET /api/auth/me
// @access  Private
exports.getMe = async (req, res, next) => {
    try {
        const user = await User.findById(req.user.id);
        res.status(200).json({ success: true, data: user });
    } catch (err) {
        next(err);
    }
};

// Token creation function
const sendTokenResponse = (user, statusCode, res) => {
    const token = user.getSignedJwtToken();
    res.status(statusCode).json({ success: true, token, user });
};
```

### Project Controller (src/controllers/projectController.js)

```javascript
const Project = require('../models/Project');
const Task = require('../models/Task');
const ErrorResponse = require('../middleware/error');

// @desc    Get all projects for logged in user
// @route   GET /api/projects
// @access  Private
exports.getProjects = async (req, res, next) => {
    try {
        const projects = await Project.find({ user: req.user.id })
            .sort({ createdAt: -1 });
        
        res.status(200).json({ 
            success: true, 
            count: projects.length, 
            data: projects 
        });
    } catch (err) {
        next(err);
    }
};

// @desc    Get single project
// @route   GET /api/projects/:id
// @access  Private
exports.getProject = async (req, res, next) => {
    try {
        const project = await Project.findById(req.params.id);
        
        if (!project) {
            return next(new ErrorResponse('Project not found', 404));
        }
        
        // Check if user owns the project
        if (project.user.toString() !== req.user.id) {
            return next(new ErrorResponse('Not authorized to access this project', 403));
        }
        
        // Get tasks for this project
        const tasks = await Task.find({ project: req.params.id })
            .sort({ createdAt: -1 });
        
        res.status(200).json({ 
            success: true, 
            data: { ...project.toObject(), tasks } 
        });
    } catch (err) {
        next(err);
    }
};

// @desc    Create new project
// @route   POST /api/projects
// @access  Private
exports.createProject = async (req, res, next) => {
    try {
        req.body.user = req.user.id;
        const project = await Project.create(req.body);
        res.status(201).json({ success: true, data: project });
    } catch (err) {
        next(err);
    }
};

// @desc    Update project
// @route   PUT /api/projects/:id
// @access  Private
exports.updateProject = async (req, res, next) => {
    try {
        let project = await Project.findById(req.params.id);
        
        if (!project) {
            return next(new ErrorResponse('Project not found', 404));
        }
        
        // Check ownership
        if (project.user.toString() !== req.user.id) {
            return next(new ErrorResponse('Not authorized to update this project', 403));
        }
        
        project = await Project.findByIdAndUpdate(req.params.id, req.body, {
            new: true,
            runValidators: true
        });
        
        res.status(200).json({ success: true, data: project });
    } catch (err) {
        next(err);
    }
};

// @desc    Delete project
// @route   DELETE /api/projects/:id
// @access  Private
exports.deleteProject = async (req, res, next) => {
    try {
        const project = await Project.findById(req.params.id);
        
        if (!project) {
            return next(new ErrorResponse('Project not found', 404));
        }
        
        // Check ownership
        if (project.user.toString() !== req.user.id) {
            return next(new ErrorResponse('Not authorized to delete this project', 403));
        }
        
        // Delete all tasks associated with this project
        await Task.deleteMany({ project: req.params.id });
        
        await project.deleteOne();
        
        res.status(200).json({ success: true, data: {} });
    } catch (err) {
        next(err);
    }
};
```

### Task Controller (src/controllers/taskController.js)

```javascript
const Task = require('../models/Task');
const Project = require('../models/Project');
const ErrorResponse = require('../middleware/error');

// @desc    Get all tasks (optionally filtered by project)
// @route   GET /api/tasks
// @access  Private
exports.getTasks = async (req, res, next) => {
    try {
        const { project, status, priority } = req.query;
        
        // Build query
        let query = { user: req.user.id };
        
        if (project) query.project = project;
        if (status) query.status = status;
        if (priority) query.priority = priority;
        
        const tasks = await Task.find(query)
            .populate('project', 'name color')
            .sort({ createdAt: -1 });
        
        res.status(200).json({ 
            success: true, 
            count: tasks.length, 
            data: tasks 
        });
    } catch (err) {
        next(err);
    }
};

// @desc    Get single task
// @route   GET /api/tasks/:id
// @access  Private
exports.getTask = async (req, res, next) => {
    try {
        const task = await Task.findById(req.params.id)
            .populate('project', 'name color');
        
        if (!task) {
            return next(new ErrorResponse('Task not found', 404));
        }
        
        // Check if user owns the task
        if (task.user.toString() !== req.user.id) {
            return next(new ErrorResponse('Not authorized to access this task', 403));
        }
        
        res.status(200).json({ success: true, data: task });
    } catch (err) {
        next(err);
    }
};

// @desc    Create new task
// @route   POST /api/tasks
// @access  Private
exports.createTask = async (req, res, next) => {
    try {
        req.body.user = req.user.id;
        
        // Verify project exists and user owns it
        const project = await Project.findById(req.body.project);
        if (!project) {
            return next(new ErrorResponse('Project not found', 404));
        }
        if (project.user.toString() !== req.user.id) {
            return next(new ErrorResponse('Not authorized to add tasks to this project', 403));
        }
        
        const task = await Task.create(req.body);
        res.status(201).json({ success: true, data: task });
    } catch (err) {
        next(err);
    }
};

// @desc    Update task
// @route   PUT /api/tasks/:id
// @access  Private
exports.updateTask = async (req, res, next) => {
    try {
        let task = await Task.findById(req.params.id);
        
        if (!task) {
            return next(new ErrorResponse('Task not found', 404));
        }
        
        // Check ownership
        if (task.user.toString() !== req.user.id) {
            return next(new ErrorResponse('Not authorized to update this task', 403));
        }
        
        task = await Task.findByIdAndUpdate(req.params.id, req.body, {
            new: true,
            runValidators: true
        });
        
        res.status(200).json({ success: true, data: task });
    } catch (err) {
        next(err);
    }
};

// @desc    Delete task
// @route   DELETE /api/tasks/:id
// @access  Private
exports.deleteTask = async (req, res, next) => {
    try {
        const task = await Task.findById(req.params.id);
        
        if (!task) {
            return next(new ErrorResponse('Task not found', 404));
        }
        
        // Check ownership
        if (task.user.toString() !== req.user.id) {
            return next(new ErrorResponse('Not authorized to delete this task', 403));
        }
        
        await task.deleteOne();
        
        res.status(200).json({ success: true, data: {} });
    } catch (err) {
        next(err);
    }
};
```

## Middleware

### Auth Middleware (src/middleware/auth.js)

```javascript
const jwt = require('jsonwebtoken');
const User = require('../models/User');
const ErrorResponse = require('./error');

exports.protect = async (req, res, next) => {
    let token;
    
    // Check for token in Authorization header
    if (req.headers.authorization && req.headers.authorization.startsWith('Bearer')) {
        token = req.headers.authorization.split(' ')[1];
    }
    
    if (!token) {
        return next(new ErrorResponse('Not authorized to access this route', 401));
    }
    
    try {
        const decoded = jwt.verify(token, process.env.JWT_SECRET);
        req.user = await User.findById(decoded.id);
        next();
    } catch (err) {
        return next(new ErrorResponse('Not authorized to access this route', 401));
    }
};
```

### Error Middleware (src/middleware/error.js)

```javascript
class ErrorResponse extends Error {
    constructor(message, statusCode) {
        super(message);
        this.statusCode = statusCode;
    }
}

const errorHandler = (err, req, res, next) => {
    let error = { ...err };
    error.message = err.message;
    
    // Log error for debugging
    console.error(err);
    
    // Mongoose bad ObjectId
    if (err.name === 'CastError') {
        const message = 'Resource not found';
        error = new ErrorResponse(message, 404);
    }
    
    // Mongoose duplicate key
    if (err.code === 11000) {
        const message = 'Duplicate field value entered';
        error = new ErrorResponse(message, 400);
    }
    
    // Mongoose validation error
    if (err.name === 'ValidationError') {
        const message = Object.values(err.errors).map(val => val.message);
        error = new ErrorResponse(message, 400);
    }
    
    res.status(error.statusCode || 500).json({
        success: false,
        error: error.message || 'Server Error'
    });
};

module.exports = ErrorResponse;
module.exports.default = errorHandler;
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

// Connect to database
connectDB();

// Security middleware
app.use(helmet());

// CORS configuration
app.use(cors({ 
    origin: process.env.ALLOWED_ORIGINS?.split(',') || 'http://localhost:3000',
    credentials: true
}));

// Body parser middleware
app.use(express.json());

// Rate limiting
const limiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: 100 // limit each IP to 100 requests per windowMs
});
app.use('/api', limiter);

// Routes
app.use('/api/auth', require('./routes/authRoutes'));
app.use('/api/projects', require('./routes/projectRoutes'));
app.use('/api/tasks', require('./routes/taskRoutes'));

// Error handler
app.use(errorHandler);

module.exports = app;
```

### Database Config (src/config/database.js)

```javascript
const mongoose = require('mongoose');

const connectDB = async () => {
    try {
        const conn = await mongoose.connect(process.env.MONGODB_URI, {
            useNewUrlParser: true,
            useUnifiedTopology: true
        });
        console.log(`MongoDB Connected: ${conn.connection.host}`);
    } catch (err) {
        console.error(err);
        process.exit(1);
    }
};

module.exports = connectDB;
```

## Routes

### Auth Routes (src/routes/authRoutes.js)

```javascript
const express = require('express');
const router = express.Router();
const { register, login, getMe } = require('../controllers/authController');
const { protect } = require('../middleware/auth');

router.post('/register', register);
router.post('/login', login);
router.get('/me', protect, getMe);

module.exports = router;
```

### Project Routes (src/routes/projectRoutes.js)

```javascript
const express = require('express');
const router = express.Router();
const {
    getProjects,
    getProject,
    createProject,
    updateProject,
    deleteProject
} = require('../controllers/projectController');
const { protect } = require('../middleware/auth');

// All routes are protected
router.use(protect);

router.route('/')
    .get(getProjects)
    .post(createProject);

router.route('/:id')
    .get(getProject)
    .put(updateProject)
    .delete(deleteProject);

module.exports = router;
```

### Task Routes (src/routes/taskRoutes.js)

```javascript
const express = require('express');
const router = express.Router();
const {
    getTasks,
    getTask,
    createTask,
    updateTask,
    deleteTask
} = require('../controllers/taskController');
const { protect } = require('../middleware/auth');

// All routes are protected
router.use(protect);

router.route('/')
    .get(getTasks)
    .post(createTask);

router.route('/:id')
    .get(getTask)
    .put(updateTask)
    .delete(deleteTask);

module.exports = router;
```

## Server (server.js)

```javascript
const app = require('./src/app');
require('dotenv').config();

const PORT = process.env.PORT || 5000;

const server = app.listen(PORT, () => {
    console.log(`Server running in ${process.env.NODE_ENV} mode on port ${PORT}`);
});

// Handle unhandled promise rejections
process.on('unhandledRejection', (err, promise) => {
    console.log(`Error: ${err.message}`);
    server.close(() => process.exit(1));
});
```

## Testing with Postman

Test all endpoints in this order:

### Authentication
1. **Register**: `POST /api/auth/register`
   ```json
   {
       "name": "John Doe",
       "email": "john@example.com",
       "password": "password123"
   }
   ```

2. **Login**: `POST /api/auth/login`
   ```json
   {
       "email": "john@example.com",
       "password": "password123"
   }
   ```

3. **Get Me**: `GET /api/auth/me` (include Authorization header with token)

### Projects
4. **Create Project**: `POST /api/projects`
   ```json
   {
       "name": "My First Project",
       "description": "A test project",
       "color": "#10B981"
   }
   ```

5. **Get All Projects**: `GET /api/projects`

6. **Get Single Project**: `GET /api/projects/:id`

7. **Update Project**: `PUT /api/projects/:id`

8. **Delete Project**: `DELETE /api/projects/:id`

### Tasks
9. **Create Task**: `POST /api/tasks`
   ```json
   {
       "title": "Complete backend",
       "description": "Build the API for the task manager",
       "project": "<project-id>",
       "status": "todo",
       "priority": "high",
       "dueDate": "2024-12-31"
   }
   ```

10. **Get All Tasks**: `GET /api/tasks`

11. **Get Tasks by Project**: `GET /api/tasks?project=<project-id>`

12. **Update Task**: `PUT /api/tasks/:id`

13. **Delete Task**: `DELETE /api/tasks/:id`

## Key Takeaways

- Organize code into logical folders (MVC pattern)
- Use environment variables for sensitive data
- Implement proper error handling with custom middleware
- Protect routes with JWT authentication
- Validate user input and ownership
- Use Mongoose middleware for automatic timestamp updates
- Test API endpoints thoroughly with Postman before frontend integration