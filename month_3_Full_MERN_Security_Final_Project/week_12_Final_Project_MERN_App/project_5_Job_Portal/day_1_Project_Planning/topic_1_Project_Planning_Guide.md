# Job Portal: Project Planning Guide

## Overview

A job portal application where employers can post job listings and job seekers can search, apply, and manage their applications.

## Project: Job Portal

### Features

**Core Features (MVP):**
- User registration (Job Seeker/Employer)
- Job posting by employers
- Job search with filters
- Apply to jobs
- Application tracking
- User profiles/resumes

**Additional Features:**
- Job recommendations
- Saved jobs
- Company profiles
- Application messaging
- Job alerts (email)
- Admin dashboard

### Database Schema

```javascript
// User Schema
{
    name: String,
    email: String,
    password: String (hashed),
    role: String (seeker/employer/admin),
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
    createdAt: Date
}

// Job Schema
{
    title: String,
    description: String,
    requirements: [String],
    company: ObjectId (ref: User),
    location: String,
    type: String (full-time/part-time/contract/remote),
    salary: {
        min: Number,
        max: Number,
        currency: String
    },
    category: String,
    skills: [String],
    status: String (open/closed),
    createdAt: Date,
    deadline: Date
}

// Application Schema
{
    job: ObjectId (ref: Job),
    applicant: ObjectId (ref: User),
    coverLetter: String,
    resume: String,
    status: String (pending/reviewed/interview/rejected/accepted),
    createdAt: Date
}
```

### API Endpoints

```
# Auth
POST /api/auth/register
POST /api/auth/login
GET /api/auth/me
PUT /api/auth/profile

# Jobs
GET /api/jobs
GET /api/jobs/:id
POST /api/jobs (employer)
PUT /api/jobs/:id (employer)
DELETE /api/jobs/:id (employer)

# Applications
GET /api/applications (seeker: own, employer: for their jobs)
POST /api/applications (apply to job)
PUT /api/applications/:id/status (employer updates status)

# Users
GET /api/users/:id
GET /api/users/:id/applications (seeker's applications)
```

### Frontend Pages

- Home (featured jobs)
- Job Listing (with filters)
- Job Detail
- Post Job (employer)
- Dashboard (seeker: applications, employer: received applications)
- Profile
- Login/Register

## Development Timeline

- Day 1: Project Planning
- Day 2: Backend Implementation
- Day 3: Frontend Implementation
- Day 4: Deployment + Polish

## Key Takeaways

- Separate user roles clearly (seeker vs employer)
- Implement robust search and filtering
- Handle application workflow properly
- Consider email notifications for applications