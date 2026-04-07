# Task Manager: Deployment + Polish

## Overview

This guide covers deploying your Task Manager application to production, including backend, frontend, and database deployment, along with final polishing tips.

## Pre-Deployment Checklist

### Backend
- [ ] Update MongoDB connection to use MongoDB Atlas (production database)
- [ ] Set `NODE_ENV=production`
- [ ] Configure CORS for production frontend URL
- [ ] Use a strong, unique JWT secret
- [ ] Remove any console.logs used for debugging
- [ ] Add proper error logging
- [ ] Test all API endpoints with Postman

### Frontend
- [ ] Update API URL to production backend URL
- [ ] Remove any console.logs used for debugging
- [ ] Build for production
- [ ] Test the production build locally

## Backend Deployment (Render)

### Step 1: Prepare Your Backend Repository

1. Create a `render.yaml` file in your backend root:

```yaml
services:
  - type: web
    name: task-manager-api
    env: node
    buildCommand: npm install
    startCommand: node server.js
    envVars:
      - key: NODE_ENV
        value: production
      - key: MONGODB_URI
        sync: false
      - key: JWT_SECRET
        generateValue: true
      - key: ALLOWED_ORIGINS
        sync: false
```

2. Push your backend code to GitHub

### Step 2: Deploy to Render

1. **Create a new Web Service** at [render.com](https://render.com)
2. **Connect your GitHub repository** (backend folder)
3. **Configure the service:**
   - Name: `task-manager-api`
   - Environment: `Node`
   - Build Command: `npm install`
   - Start Command: `node server.js`

4. **Set Environment Variables:**
   - `NODE_ENV`: `production`
   - `MONGODB_URI`: Your MongoDB Atlas connection string
   - `JWT_SECRET`: A strong random secret (use a password generator)
   - `ALLOWED_ORIGINS`: Your frontend URL (e.g., `https://task-manager.vercel.app`)

5. **Deploy** - Render will automatically build and deploy your app

### Step 3: Verify Deployment

After deployment, Render will provide you with a URL like:
```
https://task-manager-api.onrender.com
```

Test your API by visiting:
```
https://task-manager-api.onrender.com/api/auth/register
```

## Frontend Deployment (Vercel)

### Step 1: Prepare Your Frontend

1. **Update environment variables** (`.env.production`):

```env
VITE_API_URL=https://task-manager-api.onrender.com/api
```

2. **Build for production:**

```bash
npm run build
```

3. **Test the production build locally:**

```bash
npm run preview
```

### Step 2: Deploy to Vercel

1. **Install Vercel CLI** (if not installed):

```bash
npm install -g vercel
```

2. **Login to Vercel:**

```bash
vercel login
```

3. **Deploy:**

```bash
cd task-manager-frontend
vercel --prod
```

4. **Configure environment variables in Vercel dashboard:**
   - Go to your project settings
   - Add `VITE_API_URL` with your backend URL

### Alternative: Deploy via GitHub

1. Push your frontend code to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Import your repository
4. Configure build settings:
   - Framework Preset: `Vite`
   - Build Command: `npm run build`
   - Output Directory: `dist`
5. Add environment variables
6. Deploy

## MongoDB Atlas Setup

### Step 1: Create a Cluster

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Sign up or log in
3. Create a new cluster (free tier M0 is sufficient)
4. Choose a cloud provider and region (closest to your users)

### Step 2: Configure Database Access

1. **Create a database user:**
   - Go to Database Access
   - Click "Add New Database User"
   - Choose "Password" authentication
   - Create a strong password
   - Grant "Read and write to any database" permissions

2. **Configure network access:**
   - Go to Network Access
   - Click "Add IP Address"
   - For development, use `0.0.0.0/0` (allow from anywhere)
   - For production, consider restricting to your server IPs

### Step 3: Get Connection String

1. Go to Clusters and click "Connect"
2. Choose "Connect your application"
3. Copy the connection string:

```
mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/task-manager?retryWrites=true&w=majority
```

4. Replace `<username>` and `<password>` with your credentials
5. Use this string as your `MONGODB_URI` environment variable

## Testing Before Deployment

### Manual Testing Checklist

1. **Authentication Flow:**
   - [ ] User registration works
   - [ ] User login works
   - [ ] Protected routes require authentication
   - [ ] Logout clears session

2. **Project Management:**
   - [ ] Create new project
   - [ ] View all projects
   - [ ] View single project with tasks
   - [ ] Update project
   - [ ] Delete project (and associated tasks)

3. **Task Management:**
   - [ ] Create new task
   - [ ] View all tasks
   - [ ] Filter tasks by status/priority
   - [ ] Update task status
   - [ ] Update task details
   - [ ] Delete task

4. **Error Handling:**
   - [ ] Invalid credentials show proper error
   - [ ] Required fields are validated
   - [ ] Network errors are handled gracefully

5. **Cross-Browser Testing:**
   - [ ] Chrome
   - [ ] Firefox
   - [ ] Safari
   - [ ] Edge (if on Windows)

## Post-Deployment Tasks

### 1. Monitor Application

- **Render Dashboard:** Monitor logs and performance
- **Vercel Analytics:** Track frontend performance
- **MongoDB Atlas:** Monitor database operations

### 2. Set Up Error Tracking

Consider integrating [Sentry](https://sentry.io) for error tracking:

**Backend:**
```bash
npm install @sentry/node
```

```javascript
// In server.js
const Sentry = require('@sentry/node');

Sentry.init({
    dsn: process.env.SENTRY_DSN,
    environment: process.env.NODE_ENV
});
```

**Frontend:**
```bash
npm install @sentry/react
```

```javascript
// In main.jsx
import * as Sentry from "@sentry/react";

Sentry.init({
    dsn: import.meta.env.VITE_SENTRY_DSN,
    integrations: [new Sentry.BrowserTracing()],
    tracesSampleRate: 1.0
});
```

### 3. Enable HTTPS

- **Render** and **Vercel** automatically provide HTTPS
- Ensure all API calls use `https://` in production

### 4. Set Up Regular Backups

- **MongoDB Atlas** provides automatic backups (on paid plans)
- Consider setting up manual backup scripts for free tier

## Performance Optimization

### Frontend Optimizations

1. **Code Splitting:**
```javascript
// In App.jsx
const Dashboard = lazy(() => import('./pages/Dashboard'));
const Projects = lazy(() => import('./pages/Projects'));

// Use Suspense for loading states
<Suspense fallback={<Loading />}>
    <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
    </Routes>
</Suspense>
```

2. **Optimize Images:**
   - Use WebP format
   - Compress images before upload
   - Use lazy loading

3. **Minimize Bundle Size:**
   - Remove unused dependencies
   - Use tree shaking
   - Analyze bundle with `npm run build`

### Backend Optimizations

1. **Add Indexes to MongoDB:**

```javascript
// In your models
UserSchema.index({ email: 1 });
TaskSchema.index({ user: 1, status: 1 });
TaskSchema.index({ project: 1, createdAt: -1 });
```

2. **Implement Caching:**

```javascript
// Using node-cache
const NodeCache = require('node-cache');
const cache = new NodeCache({ stdTTL: 300 });

// Cache frequently accessed data
exports.getProjects = async (req, res, next) => {
    const cacheKey = `projects_${req.user.id}`;
    const cached = cache.get(cacheKey);
    
    if (cached) {
        return res.status(200).json(cached);
    }
    
    // Fetch from database and cache result
    const projects = await Project.find({ user: req.user.id });
    cache.set(cacheKey, { success: true, count: projects.length, data: projects });
    
    res.status(200).json({ success: true, count: projects.length, data: projects });
};
```

3. **Enable Compression:**

```bash
npm install compression
```

```javascript
// In app.js
const compression = require('compression');
app.use(compression());
```

## Security Best Practices

### 1. Rate Limiting

Already implemented in the backend:
```javascript
const limiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: 100 // limit each IP to 100 requests per windowMs
});
```

### 2. Input Validation

Use `express-validator` for additional validation:

```bash
npm install express-validator
```

```javascript
const { body, validationResult } = require('express-validator');

router.post('/tasks',
    body('title').notEmpty().trim().escape(),
    body('description').optional().trim().escape(),
    body('priority').isIn(['low', 'medium', 'high']),
    (req, res, next) => {
        const errors = validationResult(req);
        if (!errors.isEmpty()) {
            return res.status(400).json({ errors: errors.array() });
        }
        next();
    },
    createTask
);
```

### 3. CORS Configuration

Ensure CORS is properly configured:

```javascript
// In app.js
app.use(cors({
    origin: process.env.ALLOWED_ORIGINS?.split(',') || 'http://localhost:3000',
    credentials: true,
    methods: ['GET', 'POST', 'PUT', 'DELETE', 'OPTIONS'],
    allowedHeaders: ['Content-Type', 'Authorization']
}));
```

## Final Polish

### 1. Add a Favicon

```html
<!-- In index.html -->
<link rel="icon" type="image/svg+xml" href="/favicon.svg" />
```

### 2. Add Meta Tags

```html
<!-- In index.html -->
<meta name="description" content="Task Manager - Organize your work, boost your productivity">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta property="og:title" content="Task Manager">
<meta property="og:description" content="Organize your work, boost your productivity">
```

### 3. Add Loading States

Ensure all async operations have proper loading indicators:

```javascript
const [loading, setLoading] = useState(false);

const handleSubmit = async () => {
    setLoading(true);
    try {
        await apiCall();
    } finally {
        setLoading(false);
    }
};
```

### 4. Add Toast Notifications

```bash
npm install react-hot-toast
```

```javascript
import toast from 'react-hot-toast';

// Success
toast.success('Task created successfully!');

// Error
toast.error('Failed to create task');
```

### 5. Add Confirmation Dialogs

For destructive actions:

```javascript
const handleDelete = () => {
    if (window.confirm('Are you sure you want to delete this item?')) {
        // Delete logic
    }
};
```

## Sharing Your Project

### 1. Update GitHub Repository

- Add a comprehensive README.md
- Include screenshots
- Add live demo link
- Add setup instructions

### 2. README Template

```markdown
# Task Manager

A full-stack MERN application for managing tasks and projects.

## Features

- User authentication (register/login)
- Create, update, delete projects
- Create, update, delete tasks
- Filter tasks by status and priority
- Set due dates and priorities
- Responsive design

## Live Demo

[Visit the live application](https://task-manager.vercel.app)

## Tech Stack

- **Frontend:** React, Vite, React Router
- **Backend:** Node.js, Express.js
- **Database:** MongoDB, Mongoose
- **Authentication:** JWT
- **Deployment:** Vercel (frontend), Render (backend)

## Getting Started

### Prerequisites

- Node.js
- MongoDB

### Installation

1. Clone the repository
2. Install dependencies for both frontend and backend
3. Set up environment variables
4. Run the application

## API Documentation

[View API documentation](./API.md)

## License

MIT
```

## Key Takeaways

- Always use environment variables for sensitive data
- Test thoroughly before deploying to production
- Use HTTPS in production for security
- Monitor your application for errors and performance
- Keep regular backups of your database
- Implement proper error handling and user feedback
- Optimize for performance (caching, compression, indexes)
- Follow security best practices (validation, rate limiting, CORS)
- Document your project well for others to understand
- Share your work and gather feedback for improvements

## Next Steps

After deploying your Task Manager:

1. **Gather user feedback** and iterate on features
2. **Add more features** like:
   - Task comments
   - File attachments
   - Team collaboration
   - Notifications
   - Calendar view
3. **Learn from the experience** and start your next MERN project!