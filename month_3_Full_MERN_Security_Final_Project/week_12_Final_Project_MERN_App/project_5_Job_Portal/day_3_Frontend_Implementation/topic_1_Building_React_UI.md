# Job Portal: Frontend Implementation

## Overview

This guide walks you through building the React frontend for the Job Portal, including job search, applications, and role-based dashboards.

## Project Setup

```bash
npm create vite@latest job-portal-frontend -- --template react
cd job-portal-frontend
npm install
npm install react-router-dom axios react-icons date-fns
```

## Key Components

### Job Card (src/components/JobCard.jsx)

```javascript
import { Link } from 'react-router-dom';
import { FaMapMarkerAlt, FaClock, FaDollarSign } from 'react-icons/fa';
import { formatDistanceToNow } from 'date-fns';

const JobCard = ({ job }) => {
    return (
        <div className="job-card">
            <div className="job-card-header">
                <h3>{job.title}</h3>
                <span className={`job-type ${job.type}`}>{job.type}</span>
            </div>
            
            <div className="company-name">
                {job.company?.name}
            </div>
            
            <div className="job-meta">
                <span><FaMapMarkerAlt /> {job.location}</span>
                <span><FaClock /> {formatDistanceToNow(new Date(job.createdAt))} ago</span>
                {job.salary?.min && (
                    <span><FaDollarSign /> {job.salary.min} - {job.salary.max}</span>
                )}
            </div>
            
            <div className="job-skills">
                {job.skills?.slice(0, 5).map((skill, index) => (
                    <span key={index} className="skill-tag">{skill}</span>
                ))}
            </div>
            
            <Link to={`/jobs/${job._id}`} className="btn-primary">
                View Details
            </Link>
        </div>
    );
};

export default JobCard;
```

### Job Listing Page (src/pages/JobListing.jsx)

```javascript
import { useEffect, useState } from 'react';
import { useSearchParams } from 'react-router-dom';
import { jobsAPI } from '../utils/api';
import JobCard from '../components/JobCard';
import JobFilters from '../components/JobFilters';

const JobListing = () => {
    const [searchParams, setSearchParams] = useSearchParams();
    const [jobs, setJobs] = useState([]);
    const [loading, setLoading] = useState(true);
    const [totalPages, setTotalPages] = useState(1);

    const page = parseInt(searchParams.get('page')) || 1;
    const search = searchParams.get('search') || '';
    const type = searchParams.get('type') || '';
    const location = searchParams.get('location') || '';
    const category = searchParams.get('category') || '';

    useEffect(() => {
        const fetchJobs = async () => {
            try {
                const params = { page, limit: 12 };
                if (search) params.search = search;
                if (type) params.type = type;
                if (location) params.location = location;
                if (category) params.category = category;

                const response = await jobsAPI.getAll(params);
                setJobs(response.data.data);
                setTotalPages(response.data.pages);
            } catch (error) {
                console.error('Error fetching jobs:', error);
            } finally {
                setLoading(false);
            }
        };
        fetchJobs();
    }, [page, search, type, location, category]);

    const handleFilterChange = (newFilters) => {
        const params = new URLSearchParams();
        Object.entries(newFilters).forEach(([key, value]) => {
            if (value) params.set(key, value);
        });
        setSearchParams(params);
    };

    return (
        <div className="job-listing-page">
            <JobFilters
                filters={{ search, type, location, category }}
                onFilterChange={handleFilterChange}
            />

            <div className="jobs-section">
                <h2>Available Jobs ({jobs.length})</h2>
                
                {loading ? (
                    <div className="loading">Loading...</div>
                ) : (
                    <>
                        <div className="jobs-grid">
                            {jobs.map(job => (
                                <JobCard key={job._id} job={job} />
                            ))}
                        </div>

                        <div className="pagination">
                            {page > 1 && (
                                <button onClick={() => handleFilterChange({ 
                                    search, type, location, category, page: page - 1 
                                })}>
                                    Previous
                                </button>
                            )}
                            <span>Page {page} of {totalPages}</span>
                            {page < totalPages && (
                                <button onClick={() => handleFilterChange({ 
                                    search, type, location, category, page: page + 1 
                                })}>
                                    Next
                                </button>
                            )}
                        </div>
                    </>
                )}
            </div>
        </div>
    );
};

export default JobListing;
```

### Job Detail Page (src/pages/JobDetail.jsx)

```javascript
import { useEffect, useState } from 'react';
import { useParams, useNavigate, Link } from 'react-router-dom';
import { jobsAPI, applicationsAPI } from '../utils/api';
import { useAuth } from '../context/AuthContext';
import { formatDistanceToNow } from 'date-fns';

const JobDetail = () => {
    const { id } = useParams();
    const navigate = useNavigate();
    const { user, isAuthenticated } = useAuth();
    const [job, setJob] = useState(null);
    const [loading, setLoading] = useState(true);
    const [applying, setApplying] = useState(false);
    const [formData, setFormData] = useState({
        coverLetter: '',
        resume: ''
    });

    useEffect(() => {
        const fetchJob = async () => {
            try {
                const response = await jobsAPI.getOne(id);
                setJob(response.data.data);
            } catch (error) {
                console.error('Error fetching job:', error);
            } finally {
                setLoading(false);
            }
        };
        fetchJob();
    }, [id]);

    const handleApply = async (e) => {
        e.preventDefault();
        setApplying(true);

        try {
            await applicationsAPI.apply({ job: id, ...formData });
            navigate('/dashboard');
        } catch (error) {
            console.error('Error applying:', error);
            alert(error.response?.data?.error || 'Failed to apply');
        } finally {
            setApplying(false);
        }
    };

    if (loading) return <div>Loading...</div>;
    if (!job) return <div>Job not found</div>;

    const isEmployer = user?.role === 'employer';
    const isOwner = job.company?._id === user?._id;

    return (
        <div className="job-detail-page">
            <div className="job-detail-header">
                <h1>{job.title}</h1>
                <div className="company-info">
                    <span>{job.company?.name}</span>
                </div>
            </div>

            <div className="job-detail-content">
                <div className="job-main">
                    <section className="job-description">
                        <h2>Job Description</h2>
                        <p>{job.description}</p>
                    </section>

                    <section className="job-requirements">
                        <h2>Requirements</h2>
                        <ul>
                            {job.requirements?.map((req, index) => (
                                <li key={index}>{req}</li>
                            ))}
                        </ul>
                    </section>
                </div>

                <div className="job-sidebar">
                    <div className="job-meta-card">
                        <div className="meta-item">
                            <span className="label">Location</span>
                            <span className="value">{job.location}</span>
                        </div>
                        <div className="meta-item">
                            <span className="label">Type</span>
                            <span className="value">{job.type}</span>
                        </div>
                        {job.salary?.min && (
                            <div className="meta-item">
                                <span className="label">Salary</span>
                                <span className="value">
                                    ${job.salary.min} - ${job.salary.max}
                                </span>
                            </div>
                        )}
                        <div className="meta-item">
                            <span className="label">Posted</span>
                            <span className="value">
                                {formatDistanceToNow(new Date(job.createdAt))} ago
                            </span>
                        </div>
                    </div>

                    {!isEmployer && isAuthenticated && !isOwner && job.status === 'open' && (
                        <form onSubmit={handleApply} className="apply-form">
                            <h3>Apply for this Job</h3>
                            <div className="form-group">
                                <label>Cover Letter</label>
                                <textarea
                                    value={formData.coverLetter}
                                    onChange={(e) => setFormData({ 
                                        ...formData, 
                                        coverLetter: e.target.value 
                                    })}
                                    rows="4"
                                    placeholder="Tell us why you're a good fit..."
                                />
                            </div>
                            <button 
                                type="submit" 
                                className="btn-primary" 
                                disabled={applying}
                            >
                                {applying ? 'Submitting...' : 'Apply Now'}
                            </button>
                        </form>
                    )}

                    {isOwner && (
                        <Link to={`/jobs/${id}/edit`} className="btn-secondary">
                            Edit Job
                        </Link>
                    )}
                </div>
            </div>
        </div>
    );
};

export default JobDetail;
```

### Dashboard Page (src/pages/Dashboard.jsx)

```javascript
import { useEffect, useState } from 'react';
import { Link } from 'react-router-dom';
import { applicationsAPI } from '../utils/api';
import { useAuth } from '../context/AuthContext';
import { formatDistanceToNow } from 'date-fns';

const Dashboard = () => {
    const { user } = useAuth();
    const [applications, setApplications] = useState([]);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        const fetchApplications = async () => {
            try {
                const response = await applicationsAPI.getAll();
                setApplications(response.data.data);
            } catch (error) {
                console.error('Error fetching applications:', error);
            } finally {
                setLoading(false);
            }
        };
        fetchApplications();
    }, []);

    if (loading) return <div>Loading...</div>;

    return (
        <div className="dashboard-page">
            <h1>Dashboard</h1>

            {user.role === 'seeker' ? (
                <div className="seeker-dashboard">
                    <div className="dashboard-header">
                        <h2>My Applications</h2>
                        <Link to="/jobs" className="btn-primary">
                            Find Jobs
                        </Link>
                    </div>

                    {applications.length === 0 ? (
                        <p>You haven't applied to any jobs yet.</p>
                    ) : (
                        <div className="applications-list">
                            {applications.map(app => (
                                <div key={app._id} className="application-card">
                                    <div className="app-header">
                                        <h3>{app.job?.title}</h3>
                                        <span className={`status ${app.status}`}>
                                            {app.status}
                                        </span>
                                    </div>
                                    <div className="app-meta">
                                        <span>Applied {formatDistanceToNow(new Date(app.createdAt))} ago</span>
                                    </div>
                                    <Link to={`/jobs/${app.job?._id}`} className="btn-secondary">
                                        View Job
                                    </Link>
                                </div>
                            ))}
                        </div>
                    )}
                </div>
            ) : (
                <div className="employer-dashboard">
                    <div className="dashboard-header">
                        <h2>Received Applications</h2>
                        <Link to="/jobs/post" className="btn-primary">
                            Post New Job
                        </Link>
                    </div>

                    {applications.length === 0 ? (
                        <p>No applications received yet.</p>
                    ) : (
                        <div className="applications-list">
                            {applications.map(app => (
                                <div key={app._id} className="application-card">
                                    <div className="app-header">
                                        <h3>{app.applicant?.name}</h3>
                                        <span className={`status ${app.status}`}>
                                            {app.status}
                                        </span>
                                    </div>
                                    <div className="app-meta">
                                        <span>Applied for: {app.job?.title}</span>
                                        <span>{formatDistanceToNow(new Date(app.createdAt))} ago</span>
                                    </div>
                                    <div className="app-actions">
                                        <button 
                                            onClick={() => updateStatus(app._id, 'interview')}
                                            className="btn-secondary"
                                        >
                                            Interview
                                        </button>
                                        <button 
                                            onClick={() => updateStatus(app._id, 'rejected')}
                                            className="btn-danger"
                                        >
                                            Reject
                                        </button>
                                    </div>
                                </div>
                            ))}
                        </div>
                    )}
                </div>
            )}
        </div>
    );
};

export default Dashboard;
```

## API Utility (src/utils/api.js)

```javascript
import axios from 'axios';

const api = axios.create({
    baseURL: import.meta.env.VITE_API_URL,
    headers: { 'Content-Type': 'application/json' }
});

// Add token to requests
api.interceptors.request.use((config) => {
    const token = localStorage.getItem('token');
    if (token) {
        config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
});

// Auth API
export const authAPI = {
    register: (data) => api.post('/auth/register', data),
    login: (data) => api.post('/auth/login', data),
    getMe: () => api.get('/auth/me')
};

// Jobs API
export const jobsAPI = {
    getAll: (params) => api.get('/jobs', { params }),
    getOne: (id) => api.get(`/jobs/${id}`),
    create: (data) => api.post('/jobs', data),
    update: (id, data) => api.put(`/jobs/${id}`, data),
    delete: (id) => api.delete(`/jobs/${id}`)
};

// Applications API
export const applicationsAPI = {
    getAll: () => api.get('/applications'),
    apply: (data) => api.post('/applications', data),
    updateStatus: (id, status) => api.put(`/applications/${id}/status`, { status })
};

export default api;
```

## Auth Context (src/context/AuthContext.jsx)

```javascript
import { createContext, useState, useContext, useEffect } from 'react';
import { authAPI } from '../utils/api';

const AuthContext = createContext(null);

export const useAuth = () => {
    const context = useContext(AuthContext);
    if (!context) throw new Error('useAuth must be used within AuthProvider');
    return context;
};

export const AuthProvider = ({ children }) => {
    const [user, setUser] = useState(null);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        checkAuth();
    }, []);

    const checkAuth = async () => {
        const token = localStorage.getItem('token');
        if (token) {
            try {
                const response = await authAPI.getMe();
                setUser(response.data.data);
            } catch (error) {
                localStorage.removeItem('token');
            }
        }
        setLoading(false);
    };

    const login = async (credentials) => {
        const response = await authAPI.login(credentials);
        localStorage.setItem('token', response.data.token);
        setUser(response.data.user);
    };

    const register = async (userData) => {
        const response = await authAPI.register(userData);
        localStorage.setItem('token', response.data.token);
        setUser(response.data.user);
    };

    const logout = () => {
        localStorage.removeItem('token');
        setUser(null);
    };

    return (
        <AuthContext.Provider value={{ user, loading, login, register, logout, isAuthenticated: !!user }}>
            {children}
        </AuthContext.Provider>
    );
};
```

## App Setup (src/App.jsx)

```javascript
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { AuthProvider } from './context/AuthContext';
import PrivateRoute from './components/common/PrivateRoute';
import Navbar from './components/common/Navbar';
import Home from './pages/Home';
import JobListing from './pages/JobListing';
import JobDetail from './pages/JobDetail';
import Dashboard from './pages/Dashboard';
import PostJob from './pages/PostJob';
import Login from './pages/Login';
import Register from './pages/Register';
import './App.css';

function App() {
    return (
        <AuthProvider>
            <BrowserRouter>
                <Navbar />
                <main className="main-content">
                    <Routes>
                        <Route path="/" element={<Home />} />
                        <Route path="/jobs" element={<JobListing />} />
                        <Route path="/jobs/:id" element={<JobDetail />} />
                        <Route path="/login" element={<Login />} />
                        <Route path="/register" element={<Register />} />
                        <Route path="/dashboard" element={
                            <PrivateRoute><Dashboard /></PrivateRoute>
                        } />
                        <Route path="/jobs/post" element={
                            <PrivateRoute role="employer"><PostJob /></PrivateRoute>
                        } />
                    </Routes>
                </main>
            </BrowserRouter>
        </AuthProvider>
    );
}

export default App;
```

## Basic Styling (src/App.css)

```css
/* Job Card */
.job-card {
    background: white;
    border-radius: 0.5rem;
    padding: 1.5rem;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.job-card-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 0.5rem;
}

.job-type {
    padding: 0.25rem 0.75rem;
    border-radius: 9999px;
    font-size: 0.75rem;
    text-transform: capitalize;
}

.job-type.full-time { background: #dbeafe; color: #1e40af; }
.job-type.part-time { background: #fef3c7; color: #92400e; }
.job-type.contract { background: #fce7f3; color: #9d174d; }
.job-type.remote { background: #d1fae5; color: #065f46; }

.job-meta {
    display: flex;
    gap: 1rem;
    color: #6b7280;
    font-size: 0.875rem;
    margin: 0.5rem 0;
}

.job-meta span {
    display: flex;
    align-items: center;
    gap: 0.25rem;
}

.job-skills {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin: 0.75rem 0;
}

.skill-tag {
    background: #f3f4f6;
    padding: 0.25rem 0.5rem;
    border-radius: 0.25rem;
    font-size: 0.75rem;
}

/* Job Filters */
.job-filters {
    background: white;
    padding: 1.5rem;
    border-radius: 0.5rem;
    margin-bottom: 2rem;
}

.filters-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1rem;
}

.filter-group {
    display: flex;
    flex-direction: column;
}

.filter-group label {
    margin-bottom: 0.25rem;
    font-weight: 500;
}

.filter-group select,
.filter-group input {
    padding: 0.5rem;
    border: 1px solid #e5e7eb;
    border-radius: 0.25rem;
}

/* Dashboard */
.dashboard-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 2rem;
}

.application-card {
    background: white;
    padding: 1rem;
    border-radius: 0.5rem;
    margin-bottom: 1rem;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.app-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 0.5rem;
}

.status {
    padding: 0.25rem 0.5rem;
    border-radius: 0.25rem;
    font-size: 0.75rem;
    text-transform: capitalize;
}

.status.pending { background: #fef3c7; color: #92400e; }
.status.reviewed { background: #dbeafe; color: #1e40af; }
.status.interview { background: #e0e7ff; color: #3730a3; }
.status.rejected { background: #fee2e2; color: #991b1b; }
.status.accepted { background: #d1fae5; color: #065f46; }

.app-meta {
    color: #6b7280;
    font-size: 0.875rem;
    margin-bottom: 0.5rem;
}

.app-actions {
    display: flex;
    gap: 0.5rem;
}

/* Jobs Grid */
.jobs-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
    gap: 1.5rem;
}
```

## Key Takeaways

- Use role-based access control (seeker vs employer)
- Implement proper job search with filters
- Handle application workflow with status updates
- Create separate dashboards for different user roles
- Use proper authorization for actions
- Implement pagination for job listings