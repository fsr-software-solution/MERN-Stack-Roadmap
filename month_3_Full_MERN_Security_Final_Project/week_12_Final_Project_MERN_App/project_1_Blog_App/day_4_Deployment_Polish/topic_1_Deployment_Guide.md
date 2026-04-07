# Blog App: Deployment + Polish

## Overview

This guide covers deploying your Blog Application to production.

## Pre-Deployment Checklist

### Backend
- Update MongoDB connection to use MongoDB Atlas
- Set NODE_ENV=production
- Configure CORS for production frontend URL
- Use strong JWT secret

### Frontend
- Update API URL to production backend URL
- Build for production

## Backend Deployment (Render)

1. Create new Web Service on Render
2. Connect GitHub repository
3. Set environment variables:
   - MONGODB_URI (MongoDB Atlas)
   - JWT_SECRET
   - ALLOWED_ORIGINS

## Frontend Deployment (Vercel)

1. Build production version:
```bash
npm run build
```

2. Deploy to Vercel:
```bash
vercel --prod
```

## MongoDB Atlas Setup

1. Create free cluster at mongodb.com/cloud/atlas
2. Create database user
3. Whitelist IP addresses (0.0.0.0/0 for all)
4. Get connection string

## Testing Before Deployment

- Test all CRUD operations
- Test authentication flow
- Test error handling
- Test on different browsers

## Post-Deployment

- Monitor application logs
- Set up error tracking (Sentry)
- Enable HTTPS
- Regular backups

## Key Takeaways

- Always use environment variables
- Test thoroughly before deploying
- Use HTTPS in production
- Monitor your application
- Keep backups of your database