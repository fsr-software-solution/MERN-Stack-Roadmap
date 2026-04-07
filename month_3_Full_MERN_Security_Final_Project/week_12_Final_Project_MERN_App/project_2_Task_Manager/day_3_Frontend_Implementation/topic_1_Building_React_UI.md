# Task Manager: Frontend Implementation

## Overview

This guide walks you through building the React frontend for the Task Manager application, including authentication, project management, and task management features.

## Project Setup

```bash
npm create vite@latest task-manager-frontend -- --template react
cd task-manager-frontend
npm install
npm install react-router-dom axios
```

## Project Structure

```
task-manager-frontend/
├── src/
│   ├── components/
│   │   ├── common/
│   │   │   ├── Navbar.jsx
│   │   │   ├── PrivateRoute.jsx
│   │   │   ├── Loading.jsx
│   │   │   └── Modal.jsx
│   │   ├── projects/
│   │   │   ├── ProjectList.jsx
│   │   │   ├── ProjectCard.jsx
│   │   │   └── ProjectForm.jsx
│   │   └── tasks/
│   │       ├── TaskList.jsx
│   │       ├── TaskCard.jsx
│   │       ├── TaskForm.jsx
│   │       └── TaskFilter.jsx
│   ├── context/
│   │   └── AuthContext.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   ├── Dashboard.jsx
│   │   ├── Projects.jsx
│   │   └── ProjectDetail.jsx
│   ├── utils/
│   │   └── api.js
│   ├── App.jsx
│   └── main.jsx
├── .env
└── package.json
```

## Environment Variables

```env
VITE_API_URL=http://localhost:5000/api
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

// Handle response errors
api.interceptors.response.use(
    (response) => response,
    (error) => {
        if (error.response?.status === 401) {
            localStorage.removeItem('token');
            window.location.href = '/login';
        }
        return Promise.reject(error);
    }
);

// Auth API
export const authAPI = {
    register: (data) => api.post('/auth/register', data),
    login: (data) => api.post('/auth/login', data),
    getMe: () => api.get('/auth/me')
};

// Projects API
export const projectsAPI = {
    getAll: () => api.get('/projects'),
    getOne: (id) => api.get(`/projects/${id}`),
    create: (data) => api.post('/projects', data),
    update: (id, data) => api.put(`/projects/${id}`, data),
    delete: (id) => api.delete(`/projects/${id}`)
};

// Tasks API
export const tasksAPI = {
    getAll: (params) => api.get('/tasks', { params }),
    getOne: (id) => api.get(`/tasks/${id}`),
    create: (data) => api.post('/tasks', data),
    update: (id, data) => api.put(`/tasks/${id}`, data),
    delete: (id) => api.delete(`/tasks/${id}`)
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

## Common Components

### Navbar (src/components/common/Navbar.jsx)

```javascript
import { Link, useNavigate } from 'react-router-dom';
import { useAuth } from '../../context/AuthContext';

const Navbar = () => {
    const { user, logout, isAuthenticated } = useAuth();
    const navigate = useNavigate();

    const handleLogout = () => {
        logout();
        navigate('/login');
    };

    return (
        <nav className="navbar">
            <div className="nav-container">
                <Link to="/" className="nav-logo">
                    Task Manager
                </Link>
                <div className="nav-links">
                    {isAuthenticated ? (
                        <>
                            <Link to="/dashboard">Dashboard</Link>
                            <Link to="/projects">Projects</Link>
                            <span className="nav-user">Hello, {user?.name}</span>
                            <button onClick={handleLogout} className="btn-logout">
                                Logout
                            </button>
                        </>
                    ) : (
                        <>
                            <Link to="/login">Login</Link>
                            <Link to="/register">Register</Link>
                        </>
                    )}
                </div>
            </div>
        </nav>
    );
};

export default Navbar;
```

### PrivateRoute (src/components/common/PrivateRoute.jsx)

```javascript
import { Navigate } from 'react-router-dom';
import { useAuth } from '../../context/AuthContext';

const PrivateRoute = ({ children }) => {
    const { isAuthenticated, loading } = useAuth();

    if (loading) {
        return <div>Loading...</div>;
    }

    return isAuthenticated ? children : <Navigate to="/login" />;
};

export default PrivateRoute;
```

### Loading (src/components/common/Loading.jsx)

```javascript
const Loading = () => {
    return (
        <div className="loading-container">
            <div className="spinner"></div>
            <p>Loading...</p>
        </div>
    );
};

export default Loading;
```

### Modal (src/components/common/Modal.jsx)

```javascript
import { useEffect } from 'react';

const Modal = ({ isOpen, onClose, title, children }) => {
    useEffect(() => {
        if (isOpen) {
            document.body.style.overflow = 'hidden';
        } else {
            document.body.style.overflow = 'unset';
        }
        return () => {
            document.body.style.overflow = 'unset';
        };
    }, [isOpen]);

    if (!isOpen) return null;

    return (
        <div className="modal-overlay" onClick={onClose}>
            <div className="modal-content" onClick={(e) => e.stopPropagation()}>
                <div className="modal-header">
                    <h2>{title}</h2>
                    <button className="modal-close" onClick={onClose}>
                        &times;
                    </button>
                </div>
                <div className="modal-body">{children}</div>
            </div>
        </div>
    );
};

export default Modal;
```

## Project Components

### ProjectList (src/components/projects/ProjectList.jsx)

```javascript
import { useEffect, useState } from 'react';
import { projectsAPI } from '../../utils/api';
import ProjectCard from './ProjectCard';
import ProjectForm from './ProjectForm';
import Modal from '../common/Modal';

const ProjectList = () => {
    const [projects, setProjects] = useState([]);
    const [loading, setLoading] = useState(true);
    const [isModalOpen, setIsModalOpen] = useState(false);

    const fetchProjects = async () => {
        try {
            const response = await projectsAPI.getAll();
            setProjects(response.data.data);
        } catch (error) {
            console.error('Error fetching projects:', error);
        } finally {
            setLoading(false);
        }
    };

    useEffect(() => {
        fetchProjects();
    }, []);

    const handleCreateProject = async (projectData) => {
        await projectsAPI.create(projectData);
        fetchProjects();
        setIsModalOpen(false);
    };

    const handleDeleteProject = async (id) => {
        if (window.confirm('Are you sure you want to delete this project?')) {
            await projectsAPI.delete(id);
            fetchProjects();
        }
    };

    if (loading) return <div>Loading projects...</div>;

    return (
        <div className="project-list">
            <div className="project-header">
                <h1>My Projects</h1>
                <button onClick={() => setIsModalOpen(true)} className="btn-primary">
                    + New Project
                </button>
            </div>

            {projects.length === 0 ? (
                <p className="no-projects">No projects yet. Create your first one!</p>
            ) : (
                <div className="projects-grid">
                    {projects.map((project) => (
                        <ProjectCard
                            key={project._id}
                            project={project}
                            onDelete={handleDeleteProject}
                        />
                    ))}
                </div>
            )}

            <Modal
                isOpen={isModalOpen}
                onClose={() => setIsModalOpen(false)}
                title="Create New Project"
            >
                <ProjectForm onSubmit={handleCreateProject} />
            </Modal>
        </div>
    );
};

export default ProjectList;
```

### ProjectCard (src/components/projects/ProjectCard.jsx)

```javascript
import { Link } from 'react-router-dom';

const ProjectCard = ({ project, onDelete }) => {
    const taskCount = project.tasks?.length || 0;
    const completedCount = project.tasks?.filter(t => t.status === 'done').length || 0;

    return (
        <div className="project-card" style={{ borderLeftColor: project.color }}>
            <div className="project-card-header">
                <div
                    className="project-color"
                    style={{ backgroundColor: project.color }}
                />
                <h3>{project.name}</h3>
            </div>
            <p className="project-description">{project.description}</p>
            <div className="project-stats">
                <span>{completedCount}/{taskCount} tasks</span>
            </div>
            <div className="project-actions">
                <Link to={`/projects/${project._id}`} className="btn-secondary">
                    View Tasks
                </Link>
                <button
                    onClick={() => onDelete(project._id)}
                    className="btn-danger"
                >
                    Delete
                </button>
            </div>
        </div>
    );
};

export default ProjectCard;
```

### ProjectForm (src/components/projects/ProjectForm.jsx)

```javascript
import { useState } from 'react';

const ProjectForm = ({ onSubmit, initialData }) => {
    const [formData, setFormData] = useState({
        name: initialData?.name || '',
        description: initialData?.description || '',
        color: initialData?.color || '#3B82F6'
    });

    const colors = ['#3B82F6', '#10B981', '#F59E0B', '#EF4444', '#8B5CF6', '#EC4899'];

    const handleSubmit = (e) => {
        e.preventDefault();
        onSubmit(formData);
    };

    return (
        <form onSubmit={handleSubmit} className="project-form">
            <div className="form-group">
                <label>Project Name *</label>
                <input
                    type="text"
                    value={formData.name}
                    onChange={(e) => setFormData({ ...formData, name: e.target.value })}
                    placeholder="Enter project name"
                    required
                />
            </div>

            <div className="form-group">
                <label>Description</label>
                <textarea
                    value={formData.description}
                    onChange={(e) => setFormData({ ...formData, description: e.target.value })}
                    placeholder="Enter project description"
                    rows="3"
                />
            </div>

            <div className="form-group">
                <label>Color</label>
                <div className="color-picker">
                    {colors.map((color) => (
                        <button
                            key={color}
                            type="button"
                            className={`color-option ${formData.color === color ? 'selected' : ''}`}
                            style={{ backgroundColor: color }}
                            onClick={() => setFormData({ ...formData, color })}
                        />
                    ))}
                </div>
            </div>

            <button type="submit" className="btn-primary">
                {initialData ? 'Update Project' : 'Create Project'}
            </button>
        </form>
    );
};

export default ProjectForm;
```

## Task Components

### TaskList (src/components/tasks/TaskList.jsx)

```javascript
import { useEffect, useState } from 'react';
import { tasksAPI } from '../../utils/api';
import TaskCard from './TaskCard';
import TaskForm from './TaskForm';
import TaskFilter from './TaskFilter';
import Modal from '../common/Modal';

const TaskList = ({ projectId }) => {
    const [tasks, setTasks] = useState([]);
    const [loading, setLoading] = useState(true);
    const [isModalOpen, setIsModalOpen] = useState(false);
    const [filters, setFilters] = useState({});

    const fetchTasks = async () => {
        try {
            const params = projectId ? { project: projectId } : {};
            const response = await tasksAPI.getAll(params);
            setTasks(response.data.data);
        } catch (error) {
            console.error('Error fetching tasks:', error);
        } finally {
            setLoading(false);
        }
    };

    useEffect(() => {
        fetchTasks();
    }, [projectId]);

    const handleCreateTask = async (taskData) => {
        await tasksAPI.create(taskData);
        fetchTasks();
        setIsModalOpen(false);
    };

    const handleUpdateTask = async (id, taskData) => {
        await tasksAPI.update(id, taskData);
        fetchTasks();
    };

    const handleDeleteTask = async (id) => {
        if (window.confirm('Are you sure you want to delete this task?')) {
            await tasksAPI.delete(id);
            fetchTasks();
        }
    };

    const handleFilter = (newFilters) => {
        setFilters(newFilters);
    };

    const filteredTasks = tasks.filter(task => {
        if (filters.status && task.status !== filters.status) return false;
        if (filters.priority && task.priority !== filters.priority) return false;
        return true;
    });

    if (loading) return <div>Loading tasks...</div>;

    return (
        <div className="task-list">
            <div className="task-header">
                <h2>Tasks</h2>
                <div className="task-header-actions">
                    <TaskFilter onFilter={handleFilter} />
                    <button onClick={() => setIsModalOpen(true)} className="btn-primary">
                        + New Task
                    </button>
                </div>
            </div>

            {filteredTasks.length === 0 ? (
                <p className="no-tasks">No tasks found.</p>
            ) : (
                <div className="tasks-container">
                    {filteredTasks.map((task) => (
                        <TaskCard
                            key={task._id}
                            task={task}
                            onUpdate={handleUpdateTask}
                            onDelete={handleDeleteTask}
                        />
                    ))}
                </div>
            )}

            <Modal
                isOpen={isModalOpen}
                onClose={() => setIsModalOpen(false)}
                title="Create New Task"
            >
                <TaskForm
                    onSubmit={handleCreateTask}
                    projectId={projectId}
                />
            </Modal>
        </div>
    );
};

export default TaskList;
```

### TaskCard (src/components/tasks/TaskCard.jsx)

```javascript
import { useState } from 'react';
import Modal from '../common/Modal';
import TaskForm from './TaskForm';

const TaskCard = ({ task, onUpdate, onDelete }) => {
    const [isEditModalOpen, setIsEditModalOpen] = useState(false);

    const getStatusColor = (status) => {
        switch (status) {
            case 'todo': return '#6B7280';
            case 'in-progress': return '#3B82F6';
            case 'done': return '#10B981';
            default: return '#6B7280';
        }
    };

    const getPriorityColor = (priority) => {
        switch (priority) {
            case 'low': return '#10B981';
            case 'medium': return '#F59E0B';
            case 'high': return '#EF4444';
            default: return '#6B7280';
        }
    };

    const handleStatusChange = async (newStatus) => {
        await onUpdate(task._id, { status: newStatus });
    };

    const formatDate = (date) => {
        if (!date) return '';
        return new Date(date).toLocaleDateString();
    };

    return (
        <>
            <div className={`task-card ${task.status === 'done' ? 'completed' : ''}`}>
                <div className="task-card-header">
                    <div
                        className="task-status-indicator"
                        style={{ backgroundColor: getStatusColor(task.status) }}
                    />
                    <h4>{task.title}</h4>
                    <span
                        className="task-priority"
                        style={{ color: getPriorityColor(task.priority) }}
                    >
                        {task.priority}
                    </span>
                </div>

                {task.description && (
                    <p className="task-description">{task.description}</p>
                )}

                <div className="task-meta">
                    {task.dueDate && (
                        <span className="task-due-date">
                            Due: {formatDate(task.dueDate)}
                        </span>
                    )}
                    {task.project && (
                        <span className="task-project">
                            Project: {task.project.name}
                        </span>
                    )}
                </div>

                <div className="task-actions">
                    <select
                        value={task.status}
                        onChange={(e) => handleStatusChange(e.target.value)}
                        className="task-status-select"
                    >
                        <option value="todo">To Do</option>
                        <option value="in-progress">In Progress</option>
                        <option value="done">Done</option>
                    </select>
                    <button
                        onClick={() => setIsEditModalOpen(true)}
                        className="btn-secondary"
                    >
                        Edit
                    </button>
                    <button onClick={() => onDelete(task._id)} className="btn-danger">
                        Delete
                    </button>
                </div>
            </div>

            <Modal
                isOpen={isEditModalOpen}
                onClose={() => setIsEditModalOpen(false)}
                title="Edit Task"
            >
                <TaskForm
                    onSubmit={async (data) => {
                        await onUpdate(task._id, data);
                        setIsEditModalOpen(false);
                    }}
                    initialData={task}
                    projectId={task.project?._id}
                />
            </Modal>
        </>
    );
};

export default TaskCard;
```

### TaskForm (src/components/tasks/TaskForm.jsx)

```javascript
import { useState, useEffect } from 'react';
import { projectsAPI } from '../../utils/api';

const TaskForm = ({ onSubmit, initialData, projectId }) => {
    const [formData, setFormData] = useState({
        title: initialData?.title || '',
        description: initialData?.description || '',
        project: projectId || initialData?.project?._id || '',
        status: initialData?.status || 'todo',
        priority: initialData?.priority || 'medium',
        dueDate: initialData?.dueDate ? new Date(initialData.dueDate).toISOString().split('T')[0] : ''
    });
    const [projects, setProjects] = useState([]);

    useEffect(() => {
        const fetchProjects = async () => {
            try {
                const response = await projectsAPI.getAll();
                setProjects(response.data.data);
            } catch (error) {
                console.error('Error fetching projects:', error);
            }
        };
        fetchProjects();
    }, []);

    const handleSubmit = (e) => {
        e.preventDefault();
        onSubmit(formData);
    };

    return (
        <form onSubmit={handleSubmit} className="task-form">
            <div className="form-group">
                <label>Title *</label>
                <input
                    type="text"
                    value={formData.title}
                    onChange={(e) => setFormData({ ...formData, title: e.target.value })}
                    placeholder="Enter task title"
                    required
                />
            </div>

            <div className="form-group">
                <label>Description</label>
                <textarea
                    value={formData.description}
                    onChange={(e) => setFormData({ ...formData, description: e.target.value })}
                    placeholder="Enter task description"
                    rows="3"
                />
            </div>

            <div className="form-group">
                <label>Project *</label>
                <select
                    value={formData.project}
                    onChange={(e) => setFormData({ ...formData, project: e.target.value })}
                    required
                >
                    <option value="">Select a project</option>
                    {projects.map((project) => (
                        <option key={project._id} value={project._id}>
                            {project.name}
                        </option>
                    ))}
                </select>
            </div>

            <div className="form-row">
                <div className="form-group">
                    <label>Status</label>
                    <select
                        value={formData.status}
                        onChange={(e) => setFormData({ ...formData, status: e.target.value })}
                    >
                        <option value="todo">To Do</option>
                        <option value="in-progress">In Progress</option>
                        <option value="done">Done</option>
                    </select>
                </div>

                <div className="form-group">
                    <label>Priority</label>
                    <select
                        value={formData.priority}
                        onChange={(e) => setFormData({ ...formData, priority: e.target.value })}
                    >
                        <option value="low">Low</option>
                        <option value="medium">Medium</option>
                        <option value="high">High</option>
                    </select>
                </div>
            </div>

            <div className="form-group">
                <label>Due Date</label>
                <input
                    type="date"
                    value={formData.dueDate}
                    onChange={(e) => setFormData({ ...formData, dueDate: e.target.value })}
                />
            </div>

            <button type="submit" className="btn-primary">
                {initialData ? 'Update Task' : 'Create Task'}
            </button>
        </form>
    );
};

export default TaskForm;
```

### TaskFilter (src/components/tasks/TaskFilter.jsx)

```javascript
import { useState } from 'react';

const TaskFilter = ({ onFilter }) => {
    const [filters, setFilters] = useState({});

    const handleChange = (key, value) => {
        const newFilters = { ...filters, [key]: value || undefined };
        setFilters(newFilters);
        onFilter(newFilters);
    };

    return (
        <div className="task-filter">
            <select
                value={filters.status || ''}
                onChange={(e) => handleChange('status', e.target.value)}
            >
                <option value="">All Status</option>
                <option value="todo">To Do</option>
                <option value="in-progress">In Progress</option>
                <option value="done">Done</option>
            </select>

            <select
                value={filters.priority || ''}
                onChange={(e) => handleChange('priority', e.target.value)}
            >
                <option value="">All Priorities</option>
                <option value="low">Low</option>
                <option value="medium">Medium</option>
                <option value="high">High</option>
            </select>
        </div>
    );
};

export default TaskFilter;
```

## Pages

### Home Page (src/pages/Home.jsx)

```javascript
import { Link } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';

const Home = () => {
    const { isAuthenticated } = useAuth();

    return (
        <div className="home-page">
            <div className="hero">
                <h1>Task Manager</h1>
                <p>Organize your work, boost your productivity</p>
                {isAuthenticated ? (
                    <Link to="/dashboard" className="btn-primary btn-large">
                        Go to Dashboard
                    </Link>
                ) : (
                    <div className="auth-buttons">
                        <Link to="/login" className="btn-secondary">
                            Login
                        </Link>
                        <Link to="/register" className="btn-primary">
                            Get Started
                        </Link>
                    </div>
                )}
            </div>

            <div className="features">
                <div className="feature">
                    <h3>Organize Projects</h3>
                    <p>Create and manage multiple projects with ease</p>
                </div>
                <div className="feature">
                    <h3>Track Tasks</h3>
                    <p>Set priorities, due dates, and track progress</p>
                </div>
                <div className="feature">
                    <h3>Stay Productive</h3>
                    <p>Filter and search to find what you need quickly</p>
                </div>
            </div>
        </div>
    );
};

export default Home;
```

### Dashboard Page (src/pages/Dashboard.jsx)

```javascript
import { useEffect, useState } from 'react';
import { Link } from 'react-router-dom';
import { projectsAPI, tasksAPI } from '../utils/api';

const Dashboard = () => {
    const [stats, setStats] = useState({
        totalProjects: 0,
        totalTasks: 0,
        completedTasks: 0,
        pendingTasks: 0
    });
    const [recentTasks, setRecentTasks] = useState([]);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        const fetchDashboardData = async () => {
            try {
                const [projectsRes, tasksRes] = await Promise.all([
                    projectsAPI.getAll(),
                    tasksAPI.getAll()
                ]);

                const tasks = tasksRes.data.data;
                const completedTasks = tasks.filter(t => t.status === 'done').length;

                setStats({
                    totalProjects: projectsRes.data.count,
                    totalTasks: tasksRes.data.count,
                    completedTasks,
                    pendingTasks: tasksRes.data.count - completedTasks
                });

                setRecentTasks(tasks.slice(0, 5));
            } catch (error) {
                console.error('Error fetching dashboard data:', error);
            } finally {
                setLoading(false);
            }
        };

        fetchDashboardData();
    }, []);

    if (loading) return <div>Loading dashboard...</div>;

    return (
        <div className="dashboard">
            <h1>Dashboard</h1>

            <div className="stats-grid">
                <div className="stat-card">
                    <h3>Projects</h3>
                    <p className="stat-number">{stats.totalProjects}</p>
                </div>
                <div className="stat-card">
                    <h3>Total Tasks</h3>
                    <p className="stat-number">{stats.totalTasks}</p>
                </div>
                <div className="stat-card">
                    <h3>Completed</h3>
                    <p className="stat-number completed">{stats.completedTasks}</p>
                </div>
                <div className="stat-card">
                    <h3>Pending</h3>
                    <p className="stat-number pending">{stats.pendingTasks}</p>
                </div>
            </div>

            <div className="dashboard-section">
                <div className="section-header">
                    <h2>Recent Tasks</h2>
                    <Link to="/tasks" className="view-all">View All</Link>
                </div>
                {recentTasks.length === 0 ? (
                    <p>No tasks yet. Create your first task!</p>
                ) : (
                    <div className="recent-tasks">
                        {recentTasks.map(task => (
                            <div key={task._id} className="recent-task-item">
                                <span className={`task-status ${task.status}`}>
                                    {task.status}
                                </span>
                                <span className="task-title">{task.title}</span>
                            </div>
                        ))}
                    </div>
                )}
            </div>

            <div className="quick-actions">
                <Link to="/projects" className="btn-secondary">
                    View Projects
                </Link>
                <Link to="/tasks" className="btn-primary">
                    Manage Tasks
                </Link>
            </div>
        </div>
    );
};

export default Dashboard;
```

### Projects Page (src/pages/Projects.jsx)

```javascript
import ProjectList from '../components/projects/ProjectList';

const Projects = () => {
    return (
        <div className="projects-page">
            <ProjectList />
        </div>
    );
};

export default Projects;
```

### Project Detail Page (src/pages/ProjectDetail.jsx)

```javascript
import { useEffect, useState } from 'react';
import { useParams, Link } from 'react-router-dom';
import { projectsAPI } from '../utils/api';
import TaskList from '../components/tasks/TaskList';
import ProjectForm from '../components/projects/ProjectForm';
import Modal from '../components/common/Modal';

const ProjectDetail = () => {
    const { id } = useParams();
    const [project, setProject] = useState(null);
    const [loading, setLoading] = useState(true);
    const [isEditModalOpen, setIsEditModalOpen] = useState(false);

    const fetchProject = async () => {
        try {
            const response = await projectsAPI.getOne(id);
            setProject(response.data.data);
        } catch (error) {
            console.error('Error fetching project:', error);
        } finally {
            setLoading(false);
        }
    };

    useEffect(() => {
        fetchProject();
    }, [id]);

    const handleUpdateProject = async (data) => {
        await projectsAPI.update(id, data);
        fetchProject();
        setIsEditModalOpen(false);
    };

    if (loading) return <div>Loading project...</div>;
    if (!project) return <div>Project not found</div>;

    return (
        <div className="project-detail">
            <div className="project-detail-header">
                <Link to="/projects" className="back-link">
                    ← Back to Projects
                </Link>
                <div className="project-title-row">
                    <div
                        className="project-color"
                        style={{ backgroundColor: project.color }}
                    />
                    <h1>{project.name}</h1>
                    <button
                        onClick={() => setIsEditModalOpen(true)}
                        className="btn-secondary"
                    >
                        Edit
                    </button>
                </div>
                {project.description && (
                    <p className="project-description">{project.description}</p>
                )}
            </div>

            <TaskList projectId={id} />

            <Modal
                isOpen={isEditModalOpen}
                onClose={() => setIsEditModalOpen(false)}
                title="Edit Project"
            >
                <ProjectForm
                    onSubmit={handleUpdateProject}
                    initialData={project}
                />
            </Modal>
        </div>
    );
};

export default ProjectDetail;
```

### Login Page (src/pages/Login.jsx)

```javascript
import { useState } from 'react';
import { Link, useNavigate } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';

const Login = () => {
    const [formData, setFormData] = useState({ email: '', password: '' });
    const [error, setError] = useState('');
    const { login } = useAuth();
    const navigate = useNavigate();

    const handleSubmit = async (e) => {
        e.preventDefault();
        try {
            await login(formData);
            navigate('/dashboard');
        } catch (err) {
            setError(err.response?.data?.error || 'Login failed');
        }
    };

    return (
        <div className="auth-page">
            <div className="auth-container">
                <h1>Login</h1>
                {error && <div className="error-message">{error}</div>}
                <form onSubmit={handleSubmit}>
                    <div className="form-group">
                        <label>Email</label>
                        <input
                            type="email"
                            value={formData.email}
                            onChange={(e) => setFormData({ ...formData, email: e.target.value })}
                            required
                        />
                    </div>
                    <div className="form-group">
                        <label>Password</label>
                        <input
                            type="password"
                            value={formData.password}
                            onChange={(e) => setFormData({ ...formData, password: e.target.value })}
                            required
                        />
                    </div>
                    <button type="submit" className="btn-primary">
                        Login
                    </button>
                </form>
                <p className="auth-switch">
                    Don't have an account? <Link to="/register">Register</Link>
                </p>
            </div>
        </div>
    );
};

export default Login;
```

### Register Page (src/pages/Register.jsx)

```javascript
import { useState } from 'react';
import { Link, useNavigate } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';

const Register = () => {
    const [formData, setFormData] = useState({
        name: '',
        email: '',
        password: '',
        confirmPassword: ''
    });
    const [error, setError] = useState('');
    const { register } = useAuth();
    const navigate = useNavigate();

    const handleSubmit = async (e) => {
        e.preventDefault();
        if (formData.password !== formData.confirmPassword) {
            setError('Passwords do not match');
            return;
        }
        try {
            await register({
                name: formData.name,
                email: formData.email,
                password: formData.password
            });
            navigate('/dashboard');
        } catch (err) {
            setError(err.response?.data?.error || 'Registration failed');
        }
    };

    return (
        <div className="auth-page">
            <div className="auth-container">
                <h1>Register</h1>
                {error && <div className="error-message">{error}</div>}
                <form onSubmit={handleSubmit}>
                    <div className="form-group">
                        <label>Name</label>
                        <input
                            type="text"
                            value={formData.name}
                            onChange={(e) => setFormData({ ...formData, name: e.target.value })}
                            required
                        />
                    </div>
                    <div className="form-group">
                        <label>Email</label>
                        <input
                            type="email"
                            value={formData.email}
                            onChange={(e) => setFormData({ ...formData, email: e.target.value })}
                            required
                        />
                    </div>
                    <div className="form-group">
                        <label>Password</label>
                        <input
                            type="password"
                            value={formData.password}
                            onChange={(e) => setFormData({ ...formData, password: e.target.value })}
                            required
                            minLength="6"
                        />
                    </div>
                    <div className="form-group">
                        <label>Confirm Password</label>
                        <input
                            type="password"
                            value={formData.confirmPassword}
                            onChange={(e) => setFormData({ ...formData, confirmPassword: e.target.value })}
                            required
                        />
                    </div>
                    <button type="submit" className="btn-primary">
                        Register
                    </button>
                </form>
                <p className="auth-switch">
                    Already have an account? <Link to="/login">Login</Link>
                </p>
            </div>
        </div>
    );
};

export default Register;
```

## App Setup (src/App.jsx)

```javascript
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { AuthProvider } from './context/AuthContext';
import PrivateRoute from './components/common/PrivateRoute';
import Navbar from './components/common/Navbar';
import Home from './pages/Home';
import Login from './pages/Login';
import Register from './pages/Register';
import Dashboard from './pages/Dashboard';
import Projects from './pages/Projects';
import ProjectDetail from './pages/ProjectDetail';
import './App.css';

function App() {
    return (
        <AuthProvider>
            <BrowserRouter>
                <Navbar />
                <main className="main-content">
                    <Routes>
                        <Route path="/" element={<Home />} />
                        <Route path="/login" element={<Login />} />
                        <Route path="/register" element={<Register />} />
                        <Route path="/dashboard" element={
                            <PrivateRoute><Dashboard /></PrivateRoute>
                        } />
                        <Route path="/projects" element={
                            <PrivateRoute><Projects /></PrivateRoute>
                        } />
                        <Route path="/projects/:id" element={
                            <PrivateRoute><ProjectDetail /></PrivateRoute>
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
/* Reset and Base Styles */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
    background-color: #f5f5f5;
    color: #333;
}

/* Navbar */
.navbar {
    background: #1f2937;
    padding: 1rem 2rem;
    position: sticky;
    top: 0;
    z-index: 100;
}

.nav-container {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.nav-logo {
    color: white;
    font-size: 1.5rem;
    font-weight: bold;
    text-decoration: none;
}

.nav-links {
    display: flex;
    align-items: center;
    gap: 1.5rem;
}

.nav-links a {
    color: #d1d5db;
    text-decoration: none;
    transition: color 0.2s;
}

.nav-links a:hover {
    color: white;
}

.nav-user {
    color: #9ca3af;
}

/* Main Content */
.main-content {
    max-width: 1200px;
    margin: 0 auto;
    padding: 2rem;
}

/* Buttons */
.btn-primary {
    background: #3B82F6;
    color: white;
    padding: 0.75rem 1.5rem;
    border: none;
    border-radius: 0.5rem;
    cursor: pointer;
    font-size: 1rem;
    transition: background 0.2s;
}

.btn-primary:hover {
    background: #2563eb;
}

.btn-secondary {
    background: #6B7280;
    color: white;
    padding: 0.75rem 1.5rem;
    border: none;
    border-radius: 0.5rem;
    cursor: pointer;
    font-size: 1rem;
    text-decoration: none;
    display: inline-block;
}

.btn-danger {
    background: #EF4444;
    color: white;
    padding: 0.5rem 1rem;
    border: none;
    border-radius: 0.5rem;
    cursor: pointer;
}

/* Forms */
.form-group {
    margin-bottom: 1rem;
}

.form-group label {
    display: block;
    margin-bottom: 0.5rem;
    font-weight: 500;
}

.form-group input,
.form-group textarea,
.form-group select {
    width: 100%;
    padding: 0.75rem;
    border: 1px solid #d1d5db;
    border-radius: 0.5rem;
    font-size: 1rem;
}

/* Project Cards */
.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 1.5rem;
    margin-top: 1.5rem;
}

.project-card {
    background: white;
    border-radius: 0.5rem;
    padding: 1.5rem;
    border-left: 4px solid;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.project-card-header {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 0.5rem;
}

.project-card-header h3 {
    font-size: 1.25rem;
}

.project-color {
    width: 12px;
    height: 12px;
    border-radius: 50%;
}

.project-stats {
    color: #6B7280;
    font-size: 0.875rem;
    margin: 0.5rem 0;
}

.project-actions {
    display: flex;
    gap: 0.5rem;
    margin-top: 1rem;
}

/* Task Cards */
.tasks-container {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    margin-top: 1rem;
}

.task-card {
    background: white;
    border-radius: 0.5rem;
    padding: 1rem 1.5rem;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.task-card.completed {
    opacity: 0.7;
}

.task-card-header {
    display: flex;
    align-items: center;
    gap: 0.75rem;
}

.task-status-indicator {
    width: 10px;
    height: 10px;
    border-radius: 50%;
}

.task-priority {
    margin-left: auto;
    font-size: 0.875rem;
    font-weight: 500;
    text-transform: capitalize;
}

.task-description {
    color: #6B7280;
    margin: 0.5rem 0;
}

.task-meta {
    display: flex;
    gap: 1rem;
    font-size: 0.875rem;
    color: #6B7280;
    margin: 0.5rem 0;
}

.task-actions {
    display: flex;
    gap: 0.5rem;
    margin-top: 1rem;
}

/* Dashboard */
.stats-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
    gap: 1rem;
    margin: 2rem 0;
}

.stat-card {
    background: white;
    padding: 1.5rem;
    border-radius: 0.5rem;
    text-align: center;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.stat-number {
    font-size: 2rem;
    font-weight: bold;
    color: #3B82F6;
}

.stat-number.completed {
    color: #10B981;
}

.stat-number.pending {
    color: #F59E0B;
}

/* Modal */
.modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: rgba(0, 0, 0, 0.5);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 1000;
}

.modal-content {
    background: white;
    border-radius: 0.5rem;
    padding: 1.5rem;
    width: 90%;
    max-width: 500px;
    max-height: 90vh;
    overflow-y: auto;
}

.modal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1rem;
}

.modal-close {
    background: none;
    border: none;
    font-size: 1.5rem;
    cursor: pointer;
    color: #6B7280;
}

/* Auth Pages */
.auth-page {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: calc(100vh - 200px);
}

.auth-container {
    background: white;
    padding: 2rem;
    border-radius: 0.5rem;
    width: 100%;
    max-width: 400px;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.auth-container h1 {
    text-align: center;
    margin-bottom: 1.5rem;
}

.error-message {
    background: #fef2f2;
    color: #ef4444;
    padding: 0.75rem;
    border-radius: 0.5rem;
    margin-bottom: 1rem;
    text-align: center;
}

.auth-switch {
    text-align: center;
    margin-top: 1rem;
    color: #6B7280;
}

.auth-switch a {
    color: #3B82F6;
    text-decoration: none;
}

/* Home Page */
.hero {
    text-align: center;
    padding: 4rem 2rem;
}

.hero h1 {
    font-size: 3rem;
    margin-bottom: 1rem;
}

.hero p {
    font-size: 1.25rem;
    color: #6B7280;
    margin-bottom: 2rem;
}

.auth-buttons {
    display: flex;
    gap: 1rem;
    justify-content: center;
}

.features {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 2rem;
    margin-top: 3rem;
}

.feature {
    background: white;
    padding: 2rem;
    border-radius: 0.5rem;
    text-align: center;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.feature h3 {
    margin-bottom: 0.5rem;
}

.feature p {
    color: #6B7280;
}
```

## Key Takeaways

- Use React Context for global authentication state
- Create reusable API utility functions with axios interceptors
- Implement protected routes for authenticated pages
- Build reusable components (Modal, Loading, Cards)
- Handle loading and error states properly
- Use environment variables for API configuration
- Implement proper form handling and validation
- Use React Router for navigation between pages