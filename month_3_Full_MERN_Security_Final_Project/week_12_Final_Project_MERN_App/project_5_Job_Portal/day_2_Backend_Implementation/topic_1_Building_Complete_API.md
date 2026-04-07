# Job Portal: Backend Implementation

## Overview

This guide walks you through building a complete backend API for the Job Portal, including user management, job postings, applications, and role-based access control.

## Project Structure

```
job-portal-backend/
├── src/
│   ├── config/
│   │   └── database.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── jobController.js
│   │   ├── applicationController.js
│   │   └── userController.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Job.js
│   │   └── Application.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── jobRoutes.js
│   │   ├── applicationRoutes.js
│   │   └── userRoutes.js
│   ├── middleware/
│   │   ├── auth.js
│   │   └── error.js
│   └── app.js
├── .env
├── package.json
└── server.js
```

## Key Models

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
        lowercase: true
    },
    password: {
        type: String,
        required: [true, 'Please add a password'],
        minlength: 6,
        select: false
    },
    role: {
        type: String,
        enum: ['seeker', 'employer', 'admin'],
        default: 'seeker'
    },
    profile: {
        bio: String,
        resume: String,
        skills: [String],
        experience: [{
            title: String,
            company: String,
            startDate: Date,
            endDate: Date,
            description: String
        }],
        education: [{
            degree: String,
            school: String,
            year: Date
        }]
    },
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

### Job Model (src/models/Job.js)

```javascript
const mongoose = require('mongoose');

const JobSchema = new mongoose.Schema({
    title: {
        type: String,
        required: [true, 'Please add a job title'],
        trim: true
    },
    description: {
        type: String,
        required: [true, 'Please add a job description']
    },
    requirements: [{
        type: String
    }],
    company: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User',
        required: true
    },
    location: {
        type: String,
        required: true
    },
    type: {
        type: String,
        enum: ['full-time', 'part-time', 'contract', 'remote'],
        required: true
    },
    salary: {
        min: Number,
        max: Number,
        currency: {
            type: String,
            default: 'USD'
        }
    },
    category: {
        type: String,
        required: true
    },
    skills: [{
        type: String
    }],
    status: {
        type: String,
        enum: ['open', 'closed'],
        default: 'open'
    },
    createdAt: {
        type: Date,
        default: Date.now
    },
    deadline: Date
});

// Index for text search
JobSchema.index({ title: 'text', description: 'text', skills: 'text' });

module.exports = mongoose.model('Job', JobSchema);
```

### Application Model (src/models/Application.js)

```javascript
const mongoose = require('mongoose');

const ApplicationSchema = new mongoose.Schema({
    job: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'Job',
        required: true
    },
    applicant: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User',
        required: true
    },
    coverLetter: {
        type: String,
        maxlength: 2000
    },
    resume: String,
    status: {
        type: String,
        enum: ['pending', 'reviewed', 'interview', 'rejected', 'accepted'],
        default: 'pending'
    },
    createdAt: {
        type: Date,
        default: Date.now
    }
});

// Prevent duplicate applications
ApplicationSchema.index({ job: 1, applicant: 1 }, { unique: true });

module.exports = mongoose.model('Application', ApplicationSchema);
```

## Key Controllers

### Job Controller (src/controllers/jobController.js)

```javascript
const Job = require('../models/Job');
const ErrorResponse = require('../middleware/error');

// @desc    Get all jobs with filtering
// @route   GET /api/jobs
// @access  Public
exports.getJobs = async (req, res, next) => {
    try {
        const page = parseInt(req.query.page, 10) || 1;
        const limit = parseInt(req.query.limit, 10) || 12;
        const skip = (page - 1) * limit;

        let query = { status: 'open' };

        if (req.query.search) {
            query.$text = { $search: req.query.search };
        }
        if (req.query.type) query.type = req.query.type;
        if (req.query.location) query.location = new RegExp(req.query.location, 'i');
        if (req.query.category) query.category = req.query.category;
        if (req.query.skills) {
            query.skills = { $in: req.query.skills.split(',') };
        }

        const jobs = await Job.find(query)
            .populate('company', 'name email')
            .sort({ createdAt: -1 })
            .skip(skip)
            .limit(limit);

        const total = await Job.countDocuments(query);

        res.status(200).json({
            success: true,
            count: jobs.length,
            total,
            page,
            pages: Math.ceil(total / limit),
            data: jobs
        });
    } catch (err) {
        next(err);
    }
};

// @desc    Get single job
// @route   GET /api/jobs/:id
// @access  Public
exports.getJob = async (req, res, next) => {
    try {
        const job = await Job.findById(req.params.id)
            .populate('company', 'name email');
        
        if (!job) {
            return next(new ErrorResponse('Job not found', 404));
        }
        
        res.status(200).json({ success: true, data: job });
    } catch (err) {
        next(err);
    }
};

// @desc    Create job
// @route   POST /api/jobs
// @access  Private/Employer
exports.createJob = async (req, res, next) => {
    try {
        if (req.user.role !== 'employer') {
            return next(new ErrorResponse('Only employers can post jobs', 403));
        }

        req.body.company = req.user.id;
        const job = await Job.create(req.body);
        
        res.status(201).json({ success: true, data: job });
    } catch (err) {
        next(err);
    }
};

// @desc    Update job
// @route   PUT /api/jobs/:id
// @access  Private/Employer
exports.updateJob = async (req, res, next) => {
    try {
        let job = await Job.findById(req.params.id);
        
        if (!job) {
            return next(new ErrorResponse('Job not found', 404));
        }
        
        if (job.company.toString() !== req.user.id && req.user.role !== 'admin') {
            return next(new ErrorResponse('Not authorized', 403));
        }
        
        job = await Job.findByIdAndUpdate(req.params.id, req.body, {
            new: true,
            runValidators: true
        });
        
        res.status(200).json({ success: true, data: job });
    } catch (err) {
        next(err);
    }
};

// @desc    Delete job
// @route   DELETE /api/jobs/:id
// @access  Private/Employer
exports.deleteJob = async (req, res, next) => {
    try {
        const job = await Job.findById(req.params.id);
        
        if (!job) {
            return next(new ErrorResponse('Job not found', 404));
        }
        
        if (job.company.toString() !== req.user.id && req.user.role !== 'admin') {
            return next(new ErrorResponse('Not authorized', 403));
        }
        
        await job.deleteOne();
        res.status(200).json({ success: true, data: {} });
    } catch (err) {
        next(err);
    }
};
```

### Application Controller (src/controllers/applicationController.js)

```javascript
const Application = require('../models/Application');
const Job = require('../models/Job');
const ErrorResponse = require('../middleware/error');

// @desc    Get applications
// @route   GET /api/applications
// @access  Private
exports.getApplications = async (req, res, next) => {
    try {
        let query = {};

        if (req.user.role === 'seeker') {
            query.applicant = req.user.id;
        } else if (req.user.role === 'employer') {
            // Get jobs posted by this employer
            const userJobs = await Job.find({ company: req.user.id }).select('_id');
            query.job = { $in: userJobs };
        }

        const applications = await Application.find(query)
            .populate('job', 'title company')
            .populate('applicant', 'name email')
            .sort({ createdAt: -1 });

        res.status(200).json({ success: true, count: applications.length, data: applications });
    } catch (err) {
        next(err);
    }
};

// @desc    Apply to job
// @route   POST /api/applications
// @access  Private/Seeker
exports.applyToJob = async (req, res, next) => {
    try {
        if (req.user.role !== 'seeker') {
            return next(new ErrorResponse('Only job seekers can apply', 403));
        }

        const job = await Job.findById(req.body.job);
        if (!job) {
            return next(new ErrorResponse('Job not found', 404));
        }

        if (job.status !== 'open') {
            return next(new ErrorResponse('This job is no longer accepting applications', 400));
        }

        req.body.applicant = req.user.id;
        
        const application = await Application.create(req.body);
        
        res.status(201).json({ success: true, data: application });
    } catch (err) {
        if (err.code === 11000) {
            return next(new ErrorResponse('You have already applied to this job', 400));
        }
        next(err);
    }
};

// @desc    Update application status
// @route   PUT /api/applications/:id/status
// @access  Private/Employer
exports.updateApplicationStatus = async (req, res, next) => {
    try {
        const { status } = req.body;
        
        const application = await Application.findById(req.params.id)
            .populate('job');
        
        if (!application) {
            return next(new ErrorResponse('Application not found', 404));
        }
        
        // Check if user is the employer who posted the job
        if (application.job.company.toString() !== req.user.id && req.user.role !== 'admin') {
            return next(new ErrorResponse('Not authorized', 403));
        }
        
        application.status = status;
        await application.save();
        
        res.status(200).json({ success: true, data: application });
    } catch (err) {
        next(err);
    }
};
```

## Routes

### Job Routes (src/routes/jobRoutes.js)

```javascript
const express = require('express');
const router = express.Router();
const { protect } = require('../middleware/auth');
const {
    getJobs,
    getJob,
    createJob,
    updateJob,
    deleteJob
} = require('../controllers/jobController');

router.route('/')
    .get(getJobs)
    .post(protect, createJob);

router.route('/:id')
    .get(getJob)
    .put(protect, updateJob)
    .delete(protect, deleteJob);

module.exports = router;
```

### Application Routes (src/routes/applicationRoutes.js)

```javascript
const express = require('express');
const router = express.Router();
const { protect } = require('../middleware/auth');
const {
    getApplications,
    applyToJob,
    updateApplicationStatus
} = require('../controllers/applicationController');

router.use(protect);

router.route('/')
    .get(getApplications)
    .post(applyToJob);

router.route('/:id/status')
    .put(updateApplicationStatus);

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
app.use(express.json());

const limiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    max: 100
});
app.use('/api', limiter);

app.use('/api/auth', require('./routes/authRoutes'));
app.use('/api/jobs', require('./routes/jobRoutes'));
app.use('/api/applications', require('./routes/applicationRoutes'));
app.use('/api/users', require('./routes/userRoutes'));

app.use(errorHandler);

module.exports = app;
```

## Testing with Postman

### Authentication
1. Register as seeker: `POST /api/auth/register` (role: seeker)
2. Register as employer: `POST /api/auth/register` (role: employer)
3. Login: `POST /api/auth/login`

### Jobs
4. Get all jobs: `GET /api/jobs`
5. Create job (employer): `POST /api/jobs`
6. Update job: `PUT /api/jobs/:id`
7. Delete job: `DELETE /api/jobs/:id`

### Applications
8. Apply to job (seeker): `POST /api/applications`
9. Get applications: `GET /api/applications`
10. Update status (employer): `PUT /api/applications/:id/status`

## Key Takeaways

- Use role-based access control (seeker, employer, admin)
- Implement proper authorization for job and application operations
- Use MongoDB text search for job searching
- Prevent duplicate applications with unique index
- Handle application workflow with status updates
- Populate related data for better API responses