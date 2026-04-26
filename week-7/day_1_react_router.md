# Day 1: React Router

## Introduction to React Router

React Router is the standard routing library for React applications. It enables navigation between different components in a Single Page Application (SPA) without page reloads, providing a seamless user experience similar to traditional multi-page websites.

## What is Client-Side Routing?

In traditional web applications, routing is handled by the server. When you click a link, the browser sends a request to the server, which returns a new HTML page. In client-side routing:

- The entire application is loaded once
- Navigation happens within the browser
- Different "pages" are actually different React components
- The URL changes without page refresh

## Installing React Router

```bash
npm install react-router-dom
```

## Core Concepts

### 1. BrowserRouter

The `BrowserRouter` component wraps your entire application and enables routing functionality.

```jsx
import { BrowserRouter } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      {/* Your app components go here */}
    </BrowserRouter>
  );
}
```

### 2. Routes and Route

The `Routes` component acts as a container for individual `Route` components. Each `Route` maps a URL path to a specific component.

```jsx
import { Routes, Route } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/contact" element={<Contact />} />
      </Routes>
    </BrowserRouter>
  );
}
```

### 3. Link Component

Use the `Link` component for navigation instead of regular `<a>` tags to prevent page reloads.

```jsx
import { Link } from 'react-router-dom';

function Navigation() {
  return (
    <nav>
      <Link to="/">Home</Link>
      <Link to="/about">About</Link>
      <Link to="/contact">Contact</Link>
    </nav>
  );
}
```

## Basic Routing Example

Here's a complete example of a simple routing setup:

```jsx
// App.jsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';
import Home from './components/Home';
import About from './components/About';
import Contact from './components/Contact';
import NotFound from './components/NotFound';

function App() {
  return (
    <BrowserRouter>
      <div>
        <nav>
          <Link to="/">Home</Link> | 
          <Link to="/about">About</Link> | 
          <Link to="/contact">Contact</Link>
        </nav>
        
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/about" element={<About />} />
          <Route path="/contact" element={<Contact />} />
          <Route path="*" element={<NotFound />} />
        </Routes>
      </div>
    </BrowserRouter>
  );
}

export default App;
```

```jsx
// components/Home.jsx
function Home() {
  return <h1>Welcome to the Home Page!</h1>;
}

export default Home;
```

```jsx
// components/About.jsx
function About() {
  return <h1>About Us</h1>;
}

export default About;
```

```jsx
// components/Contact.jsx
function Contact() {
  return <h1>Contact Us</h1>;
}

export default Contact;
```

```jsx
// components/NotFound.jsx
function NotFound() {
  return <h1>404 - Page Not Found</h1>;
}

export default NotFound;
```

## Dynamic Routing

You can create dynamic routes using URL parameters:

```jsx
import { useParams } from 'react-router-dom';

function UserProfile() {
  const { userId } = useParams();
  
  return <h1>User Profile: {userId}</h1>;
}

// In your Routes:
<Route path="/users/:userId" element={<UserProfile />} />
```

## Nested Routes

React Router supports nested routing for more complex applications:

```jsx
function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      <nav>
        <Link to="profile">Profile</Link>
        <Link to="settings">Settings</Link>
      </nav>
      
      <Routes>
        <Route path="profile" element={<Profile />} />
        <Route path="settings" element={<Settings />} />
      </Routes>
    </div>
  );
}

// In your main Routes:
<Route path="/dashboard" element={<Dashboard />}>
  <Route path="profile" element={<Profile />} />
  <Route path="settings" element={<Settings />} />
</Route>
```

## Protected Routes

Protected routes ensure that only authenticated users can access certain pages:

```jsx
import { Navigate } from 'react-router-dom';

function ProtectedRoute({ children }) {
  const isAuthenticated = localStorage.getItem('token');
  
  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }
  
  return children;
}

// Usage:
<Route 
  path="/dashboard" 
  element={
    <ProtectedRoute>
      <Dashboard />
    </ProtectedRoute>
  } 
/>
```

## Navigation Hooks

React Router provides hooks for programmatic navigation:

```jsx
import { useNavigate, useLocation } from 'react-router-dom';

function SomeComponent() {
  const navigate = useNavigate();
  const location = useLocation();
  
  const handleLogin = () => {
    // After successful login
    navigate('/dashboard');
  };
  
  const goBack = () => {
    navigate(-1); // Go back one page
  };
  
  return (
    <div>
      <p>Current path: {location.pathname}</p>
      <button onClick={handleLogin}>Go to Dashboard</button>
      <button onClick={goBack}>Go Back</button>
    </div>
  );
}
```

## Best Practices

1. **Use descriptive route paths** - Make your URLs meaningful and SEO-friendly
2. **Implement 404 handling** - Always include a catch-all route for undefined paths
3. **Use protected routes** - Secure sensitive pages behind authentication
4. **Keep routes organized** - Consider moving route definitions to a separate file
5. **Use lazy loading** - Load components only when needed for better performance

```jsx
// Lazy loading example
import { lazy, Suspense } from 'react';

const Home = lazy(() => import('./components/Home'));
const About = lazy(() => import('./components/About'));

function App() {
  return (
    <BrowserRouter>
      <Suspense fallback={<div>Loading...</div>}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/about" element={<About />} />
        </Routes>
      </Suspense>
    </BrowserRouter>
  );
}
```

## Common Use Cases

### 1. Tab-based Navigation
```jsx
function Tabs() {
  const [activeTab, setActiveTab] = useState('home');
  
  return (
    <div>
      <nav>
        <Link to="?tab=home" onClick={() => setActiveTab('home')}>Home</Link>
        <Link to="?tab=profile" onClick={() => setActiveTab('profile')}>Profile</Link>
      </nav>
      
      <Routes>
        <Route path="/" element={<HomeTab />} />
        <Route path="/?tab=profile" element={<ProfileTab />} />
      </Routes>
    </div>
  );
}
```

### 2. Search Parameters
```jsx
import { useSearchParams } from 'react-router-dom';

function SearchResults() {
  const [searchParams, setSearchParams] = useSearchParams();
  const query = searchParams.get('q');
  
  const handleSearch = (newQuery) => {
    setSearchParams({ q: newQuery });
  };
  
  return (
    <div>
      <input 
        type="text" 
        value={query || ''} 
        onChange={(e) => handleSearch(e.target.value)}
        placeholder="Search..."
      />
      <p>Searching for: {query}</p>
    </div>
  );
}
```

## Practice Exercise

Create a simple blog application with the following routes:
- `/` - Home page with list of blog posts
- `/posts/:id` - Individual blog post page
- `/about` - About page
- `/contact` - Contact page
- `/login` - Login page (protected route example)

## Summary

React Router is essential for building modern React applications that require navigation between different views. It provides:

- Declarative routing configuration
- Dynamic routing with parameters
- Nested routing support
- Navigation hooks for programmatic control
- Protected routes for authentication
- SEO-friendly URLs

Mastering React Router will enable you to build complex, multi-page applications within the React ecosystem.

## Checklists

- [ ] Install react-router-dom package
- [ ] Set up BrowserRouter wrapper
- [ ] Create basic routes with Route components
- [ ] Implement navigation with Link components
- [ ] Add a 404 catch-all route
- [ ] Practice dynamic routing with URL parameters
- [ ] Implement protected routes for authentication
- [ ] Use navigation hooks (useNavigate, useLocation)
- [ ] Organize routes in a separate configuration file
- [ ] Test all routes and navigation functionality
