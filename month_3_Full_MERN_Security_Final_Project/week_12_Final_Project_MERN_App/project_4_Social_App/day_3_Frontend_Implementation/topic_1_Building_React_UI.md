# Social App: Frontend Implementation

## Overview

This guide walks you through building the React frontend for the Social App, including feed, posts, follows, likes, comments, and notifications.

## Project Setup

```bash
npm create vite@latest social-app-frontend -- --template react
cd social-app-frontend
npm install
npm install react-router-dom axios react-icons date-fns
```

## Key Components

### Post Component (src/components/Post.jsx)

```javascript
import { useState } from 'react';
import { Link } from 'react-router-dom';
import { FaHeart, FaRegHeart, FaComment, FaRegComment } from 'react-icons/fa';
import { formatDistanceToNow } from 'date-fns';
import { useAuth } from '../context/AuthContext';
import { postsAPI } from '../utils/api';

const Post = ({ post, onLike, onDelete }) => {
    const { user } = useAuth();
    const [showComments, setShowComments] = useState(false);
    const [newComment, setNewComment] = useState('');
    const [liked, setLiked] = useState(post.likes.includes(user?._id));
    const [likesCount, setLikesCount] = useState(post.likes.length);

    const handleLike = async () => {
        try {
            if (liked) {
                await postsAPI.unlike(post._id);
                setLikesCount(prev => prev - 1);
            } else {
                await postsAPI.like(post._id);
                setLikesCount(prev => prev + 1);
            }
            setLiked(!liked);
            if (onLike) onLike();
        } catch (error) {
            console.error('Error liking post:', error);
        }
    };

    const handleAddComment = async (e) => {
        e.preventDefault();
        if (!newComment.trim()) return;

        try {
            await postsAPI.addComment(post._id, { content: newComment });
            setNewComment('');
            if (onLike) onLike(); // Refresh post
        } catch (error) {
            console.error('Error adding comment:', error);
        }
    };

    return (
        <div className="post">
            <div className="post-header">
                <Link to={`/users/${post.author._id}`} className="post-author">
                    <img src={post.author.avatar} alt={post.author.username} />
                    <span>{post.author.username}</span>
                </Link>
                <span className="post-time">
                    {formatDistanceToNow(new Date(post.createdAt))} ago
                </span>
                {post.author._id === user?._id && (
                    <button className="delete-btn" onClick={() => onDelete(post._id)}>
                        ×
                    </button>
                )}
            </div>

            <p className="post-content">{post.content}</p>

            {post.image && (
                <img src={post.image} alt="Post" className="post-image" />
            )}

            <div className="post-actions">
                <button className={`like-btn ${liked ? 'liked' : ''}`} onClick={handleLike}>
                    {liked ? <FaHeart /> : <FaRegHeart />}
                    <span>{likesCount}</span>
                </button>
                <button className="comment-btn" onClick={() => setShowComments(!showComments)}>
                    {showComments ? <FaComment /> : <FaRegComment />}
                    <span>{post.comments?.length || 0}</span>
                </button>
            </div>

            {showComments && (
                <div className="comments-section">
                    <form onSubmit={handleAddComment} className="comment-form">
                        <input
                            type="text"
                            value={newComment}
                            onChange={(e) => setNewComment(e.target.value)}
                            placeholder="Add a comment..."
                        />
                    </form>

                    <div className="comments-list">
                        {post.comments?.map((comment) => (
                            <div key={comment._id} className="comment">
                                <Link to={`/users/${comment.author._id}`}>
                                    <strong>{comment.author.username}</strong>
                                </Link>
                                <span> {comment.content}</span>
                            </div>
                        ))}
                    </div>
                </div>
            )}
        </div>
    );
};

export default Post;
```

### Feed Page (src/pages/Feed.jsx)

```javascript
import { useEffect, useState } from 'react';
import { postsAPI } from '../utils/api';
import Post from '../components/Post';
import CreatePostModal from '../components/CreatePostModal';

const Feed = () => {
    const [posts, setPosts] = useState([]);
    const [loading, setLoading] = useState(true);
    const [showModal, setShowModal] = useState(false);

    const fetchPosts = async () => {
        try {
            const response = await postsAPI.getFeed();
            setPosts(response.data.data);
        } catch (error) {
            console.error('Error fetching feed:', error);
        } finally {
            setLoading(false);
        }
    };

    useEffect(() => {
        fetchPosts();
    }, []);

    const handleDeletePost = async (postId) => {
        if (!window.confirm('Delete this post?')) return;
        try {
            await postsAPI.delete(postId);
            setPosts(posts.filter(p => p._id !== postId));
        } catch (error) {
            console.error('Error deleting post:', error);
        }
    };

    return (
        <div className="feed-page">
            <div className="feed-header">
                <h1>Home</h1>
                <button className="btn-primary" onClick={() => setShowModal(true)}>
                    Create Post
                </button>
            </div>

            {loading ? (
                <div className="loading">Loading...</div>
            ) : (
                <div className="feed">
                    {posts.map(post => (
                        <Post 
                            key={post._id} 
                            post={post} 
                            onDelete={handleDeletePost}
                        />
                    ))}
                </div>
            )}

            <CreatePostModal 
                isOpen={showModal} 
                onClose={() => setShowModal(false)}
                onPostCreated={fetchPosts}
            />
        </div>
    );
};

export default Feed;
```

### Profile Page (src/pages/Profile.jsx)

```javascript
import { useEffect, useState } from 'react';
import { useParams } from 'react-router-dom';
import { usersAPI, postsAPI } from '../utils/api';
import { useAuth } from '../context/AuthContext';
import Post from '../components/Post';

const Profile = () => {
    const { id } = useParams();
    const { user: currentUser } = useAuth();
    const [user, setUser] = useState(null);
    const [posts, setPosts] = useState([]);
    const [loading, setLoading] = useState(true);
    const [following, setFollowing] = useState(false);

    const isOwnProfile = currentUser?._id === id;

    useEffect(() => {
        const fetchData = async () => {
            try {
                const [userRes, postsRes] = await Promise.all([
                    usersAPI.getProfile(id),
                    postsAPI.getUserPosts(id)
                ]);
                setUser(userRes.data.data);
                setPosts(postsRes.data.data);
                setFollowing(userRes.data.data.followers?.some(f => f._id === currentUser?._id));
            } catch (error) {
                console.error('Error fetching profile:', error);
            } finally {
                setLoading(false);
            }
        };
        fetchData();
    }, [id, currentUser?._id]);

    const handleFollow = async () => {
        try {
            if (following) {
                await usersAPI.unfollow(id);
                setFollowing(false);
            } else {
                await usersAPI.follow(id);
                setFollowing(true);
            }
        } catch (error) {
            console.error('Error following user:', error);
        }
    };

    if (loading) return <div>Loading...</div>;
    if (!user) return <div>User not found</div>;

    return (
        <div className="profile-page">
            <div className="profile-header">
                <img src={user.avatar} alt={user.username} className="profile-avatar" />
                <div className="profile-info">
                    <h1>{user.username}</h1>
                    {user.bio && <p className="profile-bio">{user.bio}</p>}
                    <div className="profile-stats">
                        <span><strong>{user.postsCount}</strong> posts</span>
                        <span><strong>{user.followers?.length || 0}</strong> followers</span>
                        <span><strong>{user.following?.length || 0}</strong> following</span>
                    </div>
                </div>
            </div>

            {!isOwnProfile && (
                <button 
                    className={`btn-${following ? 'secondary' : 'primary'}`}
                    onClick={handleFollow}
                >
                    {following ? 'Unfollow' : 'Follow'}
                </button>
            )}

            <div className="profile-posts">
                <h2>Posts</h2>
                {posts.length === 0 ? (
                    <p>No posts yet</p>
                ) : (
                    posts.map(post => (
                        <Post key={post._id} post={post} />
                    ))
                )}
            </div>
        </div>
    );
};

export default Profile;
```

### Notifications Page (src/pages/Notifications.jsx)

```javascript
import { useEffect, useState } from 'react';
import { Link } from 'react-router-dom';
import { notificationsAPI } from '../utils/api';
import { FaHeart, FaComment, FaUserPlus } from 'react-icons/fa';
import { formatDistanceToNow } from 'date-fns';

const Notifications = () => {
    const [notifications, setNotifications] = useState([]);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        const fetchNotifications = async () => {
            try {
                const response = await notificationsAPI.getAll();
                setNotifications(response.data.data);
            } catch (error) {
                console.error('Error fetching notifications:', error);
            } finally {
                setLoading(false);
            }
        };
        fetchNotifications();
    }, []);

    const getIcon = (type) => {
        switch (type) {
            case 'like': return <FaHeart className="icon-like" />;
            case 'comment': return <FaComment className="icon-comment" />;
            case 'follow': return <FaUserPlus className="icon-follow" />;
            default: return null;
        }
    };

    const getMessage = (notification) => {
        switch (notification.type) {
            case 'like': return 'liked your post';
            case 'comment': return 'commented on your post';
            case 'follow': return 'started following you';
            default: return '';
        }
    };

    if (loading) return <div>Loading...</div>;

    return (
        <div className="notifications-page">
            <h1>Notifications</h1>

            {notifications.length === 0 ? (
                <p>No notifications yet</p>
            ) : (
                <div className="notifications-list">
                    {notifications.map(notification => (
                        <div 
                            key={notification._id} 
                            className={`notification ${notification.read ? 'read' : 'unread'}`}
                        >
                            <div className="notification-icon">
                                {getIcon(notification.type)}
                            </div>
                            <div className="notification-content">
                                <Link to={`/users/${notification.from._id}`}>
                                    <strong>{notification.from.username}</strong>
                                </Link>
                                <span> {getMessage(notification)}</span>
                                <span className="notification-time">
                                    {formatDistanceToNow(new Date(notification.createdAt))} ago
                                </span>
                            </div>
                        </div>
                    ))}
                </div>
            )}
        </div>
    );
};

export default Notifications;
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

// Users API
export const usersAPI = {
    getProfile: (id) => api.get(`/users/${id}`),
    follow: (id) => api.post(`/users/${id}/follow`),
    unfollow: (id) => api.delete(`/users/${id}/follow`)
};

// Posts API
export const postsAPI = {
    getFeed: () => api.get('/posts/feed'),
    getUserPosts: (id) => api.get(`/users/${id}/posts`),
    create: (data) => api.post('/posts', data),
    delete: (id) => api.delete(`/posts/${id}`),
    like: (id) => api.post(`/posts/${id}/like`),
    unlike: (id) => api.delete(`/posts/${id}/like`),
    addComment: (id, data) => api.post(`/posts/${id}/comments`, data)
};

// Notifications API
export const notificationsAPI = {
    getAll: () => api.get('/notifications')
};

export default api;
```

## App Setup (src/App.jsx)

```javascript
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { AuthProvider } from './context/AuthContext';
import PrivateRoute from './components/common/PrivateRoute';
import Navbar from './components/common/Navbar';
import Feed from './pages/Feed';
import Profile from './pages/Profile';
import Notifications from './pages/Notifications';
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
                        <Route path="/" element={
                            <PrivateRoute><Feed /></PrivateRoute>
                        } />
                        <Route path="/login" element={<Login />} />
                        <Route path="/register" element={<Register />} />
                        <Route path="/users/:id" element={
                            <PrivateRoute><Profile /></PrivateRoute>
                        } />
                        <Route path="/notifications" element={
                            <PrivateRoute><Notifications /></PrivateRoute>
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
/* Post Styles */
.post {
    background: white;
    border-radius: 0.5rem;
    padding: 1rem;
    margin-bottom: 1rem;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.post-header {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 0.75rem;
}

.post-author {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    text-decoration: none;
    color: inherit;
}

.post-author img {
    width: 40px;
    height: 40px;
    border-radius: 50%;
}

.post-time {
    color: #6b7280;
    font-size: 0.875rem;
    margin-left: auto;
}

.post-content {
    margin-bottom: 0.75rem;
    line-height: 1.5;
}

.post-image {
    width: 100%;
    border-radius: 0.5rem;
    margin-bottom: 0.75rem;
}

.post-actions {
    display: flex;
    gap: 1rem;
    padding-top: 0.75rem;
    border-top: 1px solid #e5e7eb;
}

.like-btn, .comment-btn {
    display: flex;
    align-items: center;
    gap: 0.25rem;
    background: none;
    border: none;
    cursor: pointer;
    color: #6b7280;
}

.like-btn.liked {
    color: #ef4444;
}

/* Comments */
.comments-section {
    margin-top: 1rem;
    padding-top: 1rem;
    border-top: 1px solid #e5e7eb;
}

.comment-form input {
    width: 100%;
    padding: 0.5rem;
    border: 1px solid #e5e7eb;
    border-radius: 0.25rem;
    margin-bottom: 0.5rem;
}

.comment {
    margin-bottom: 0.5rem;
}

.comment a {
    font-weight: 500;
    text-decoration: none;
}

/* Profile */
.profile-header {
    display: flex;
    gap: 2rem;
    background: white;
    padding: 2rem;
    border-radius: 0.5rem;
    margin-bottom: 1rem;
}

.profile-avatar {
    width: 120px;
    height: 120px;
    border-radius: 50%;
}

.profile-stats {
    display: flex;
    gap: 1.5rem;
    margin-top: 0.5rem;
}

/* Notifications */
.notification {
    display: flex;
    align-items: center;
    gap: 1rem;
    padding: 1rem;
    background: white;
    border-radius: 0.5rem;
    margin-bottom: 0.5rem;
}

.notification.unread {
    background: #eff6ff;
}

.notification-icon {
    font-size: 1.25rem;
}

.icon-like { color: #ef4444; }
.icon-comment { color: #3b82f6; }
.icon-follow { color: #10b981; }
```

## Key Takeaways

- Use React Context for authentication state
- Implement real-time-like interactions with optimistic updates
- Handle likes, comments, and follows with proper API calls
- Format dates with date-fns for better UX
- Use proper authorization checks before actions
- Implement notifications for social interactions