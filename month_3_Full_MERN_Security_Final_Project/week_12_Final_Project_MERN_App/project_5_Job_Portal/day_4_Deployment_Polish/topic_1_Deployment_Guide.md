# Job Portal: Deployment + Polish

## Overview

This guide covers deploying your Job Portal to production, including email notifications, resume uploads, and SEO optimization for job listings.

## Pre-Deployment Checklist

### Backend
- [ ] Use MongoDB Atlas for production database
- [ ] Set `NODE_ENV=production`
- [ ] Configure CORS for production frontend URL
- [ ] Use strong JWT secret
- [ ] Set up email service (SendGrid/Nodemailer)
- [ ] Configure file storage for resumes (Cloudinary/AWS S3)
- [ ] Implement rate limiting
- [ ] Add proper error logging

### Frontend
- [ ] Update API URL to production backend URL
- [ ] Build for production
- [ ] Implement SEO meta tags
- [ ] Enable HTTPS

## Email Notifications

### Setup with Nodemailer

```bash
npm install nodemailer
```

```javascript
// src/config/email.js
const nodemailer = require('nodemailer');

const transporter = nodemailer.createTransport({
    service: 'gmail', // or use SMTP
    auth: {
        user: process.env.EMAIL_USER,
        pass: process.env.EMAIL_PASS
    }
});

const sendEmail = async (options) => {
    const mailOptions = {
        from: process.env.EMAIL_FROM,
        to: options.to,
        subject: options.subject,
        html: options.html
    };

    await transporter.sendMail(mailOptions);
};

module.exports = sendEmail;
```

### Application Notification

```javascript
// In application controller
const sendEmail = require('../config/email');

// When seeker applies
await sendEmail({
    to: employer.email,
    subject: 'New Job Application',
    html: `
        <h1>New Application Received</h1>
        <p>${applicant.name} has applied for "${job.title}"</p>
        <a href="${process.env.FRONTEND_URL}/dashboard">View Applications</a>
    `
});

// When status changes
await sendEmail({
    to: applicant.email,
    subject: 'Application Status Update',
    html: `
        <h1>Application Update</h1>
        <p>Your application for "${job.title}" has been ${newStatus}</p>
    `
});
```

## Resume Upload with Cloudinary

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
        folder: 'job-portal-resumes',
        allowed_formats: ['pdf', 'doc', 'docx'],
        resource_type: 'raw'
    }
});

const upload = multer({ 
    storage,
    limits: { fileSize: 5 * 1024 * 1024 } // 5MB limit
});

module.exports = upload;
```

```javascript
// In application routes
const upload = require('../config/cloudinary');

router.post('/', protect, upload.single('resume'), applyToJob);
```

## SEO Optimization

### Job Schema Markup

```javascript
// In job detail page
const jobSchema = {
    "@context": "https://schema.org",
    "@type": "JobPosting",
    "title": job.title,
    "description": job.description,
    "datePosted": job.createdAt,
    "validThrough": job.deadline,
    "employmentType": job.type,
    "hiringOrganization": {
        "@type": "Organization",
        "name": job.company?.name
    },
    "jobLocation": {
        "@type": "Place",
        "address": job.location
    },
    "baseSalary": job.salary ? {
        "@type": "MonetaryAmount",
        "currency": job.salary.currency,
        "value": {
            "@type": "QuantitativeValue",
            "minValue": job.salary.min,
            "maxValue": job.salary.max
        }
    } : undefined
};

// In Helmet
<Helmet>
    <script type="application/ld+json">
        {JSON.stringify(jobSchema)}
    </script>
</Helmet>
```

### Meta Tags for Jobs

```javascript
import { Helmet } from 'react-helmet-async';

const JobDetail = ({ job }) => (
    <>
        <Helmet>
            <title>{job.title} - {job.company?.name} | Job Portal</title>
            <meta name="description" content={job.description.substring(0, 160)} />
            <meta property="og:title" content={job.title} />
            <meta property="og:description" content={job.description} />
            <meta property="og:type" content="website" />
            <meta name="twitter:card" content="summary_large_image" />
        </Helmet>
        {/* Page content */}
    </>
);
```

## Performance Optimization

### 1. Caching Job Listings

```javascript
const nodeCache = require('node-cache');
const jobCache = new nodeCache({ stdTTL: 300 }); // 5 minutes

// Cache job listings
const getCachedJobs = async (key) => {
    const cached = jobCache.get(key);
    if (cached) return JSON.parse(cached);
    return null;
};

const setCachedJobs = async (key, data) => {
    await jobCache.set(key, JSON.stringify(data));
};
```

### 2. Database Indexing

```javascript
// Add indexes for better search performance
JobSchema.index({ title: 'text', description: 'text' });
JobSchema.index({ location: 1, type: 1 });
JobSchema.index({ status: 1, createdAt: -1 });
ApplicationSchema.index({ applicant: 1, createdAt: -1 });
ApplicationSchema.index({ job: 1, status: 1 });
```

### 3. Pagination

```javascript
// Always use pagination for job listings
const page = parseInt(req.query.page, 10) || 1;
const limit = parseInt(req.query.limit, 10) || 20;
const skip = (page - 1) * limit;

const jobs = await Job.find(query)
    .populate('company', 'name email')
    .sort({ createdAt: -1 })
    .skip(skip)
    .limit(limit);
```

## Security Best Practices

### 1. Input Validation

```javascript
const { body, validationResult } = require('express-validator');

router.post('/',
    protect,
    body('title').notEmpty().trim(),
    body('description').notEmpty().trim(),
    body('location').notEmpty().trim(),
    body('type').isIn(['full-time', 'part-time', 'contract', 'remote']),
    (req, res, next) => {
        const errors = validationResult(req);
        if (!errors.isEmpty()) {
            return res.status(400).json({ errors: errors.array() });
        }
        next();
    },
    createJob
);
```

### 2. File Type Validation

```javascript
const allowedMimeTypes = ['application/pdf', 'application/msword', 
    'application/vnd.openxmlformats-officedocument.wordprocessingml.document'];

const validateResume = (req, res, next) => {
    if (!req.file) {
        return next(new ErrorResponse('Resume is required', 400));
    }
    
    if (!allowedMimeTypes.includes(req.file.mimetype)) {
        return next(new ErrorResponse('Only PDF and Word documents allowed', 400));
    }
    
    next();
};
```

### 3. Rate Limiting for Applications

```javascript
const applyLimiter = rateLimit({
    windowMs: 24 * 60 * 60 * 1000, // 24 hours
    max: 10, // Limit applications per day
    message: 'You can only apply to 10 jobs per day'
});

router.post('/', protect, applyLimiter, applyToJob);
```

## Deployment Steps

### Backend (Render/Railway)

1. Set environment variables:
   - `MONGODB_URI` (MongoDB Atlas)
   - `JWT_SECRET`
   - `ALLOWED_ORIGINS`
   - `EMAIL_USER`, `EMAIL_PASS`
   - `CLOUDINARY_*` (for resume storage)

2. Deploy the application

### Frontend (Vercel)

1. Update `.env.production`:
```env
VITE_API_URL=https://your-job-portal-api.onrender.com/api
```

2. Build and deploy:
```bash
npm run build
vercel --prod
```

## Testing Checklist

### Functional Testing
- [ ] User registration (seeker/employer)
- [ ] Job posting (employer only)
- [ ] Job search with filters
- [ ] Apply to jobs (seeker only)
- [ ] View applications (role-based)
- [ ] Update application status (employer)
- [ ] Email notifications
- [ ] Resume upload

### Cross-Role Testing
- [ ] Seeker can't post jobs
- [ ] Employer can't apply to jobs
- [ ] Users can only see their own applications
- [ ] Employers can only manage applications for their jobs

### Performance Testing
- [ ] Job search response time
- [ ] Pagination working correctly
- [ ] File upload handling
- [ ] Email delivery

## Key Takeaways

- Implement role-based access control properly
- Use email notifications for application updates
- Store resumes securely with Cloudinary or S3
- Add SEO meta tags for job listings
- Use proper validation for file uploads
- Implement rate limiting to prevent spam
- Cache job listings for better performance
- Add proper database indexes for search
- Test all role-based permissions thoroughly