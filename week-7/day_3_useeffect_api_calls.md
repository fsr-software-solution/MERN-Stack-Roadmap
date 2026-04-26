# Day 3: useEffect + API Calls

## Introduction to useEffect

The `useEffect` hook is one of the most important hooks in React. It allows you to perform side effects in functional components, such as data fetching, subscriptions, DOM manipulation, and more.

## What are Side Effects?

Side effects are operations that affect something outside the component scope:
- API calls to fetch data
- Subscriptions (like WebSocket connections)
- DOM manipulation
- Setting up timers
- Local storage operations

## Basic useEffect Syntax

```jsx
import { useEffect } from 'react';

function MyComponent() {
  useEffect(() => {
    // Side effect code here
    console.log('Component mounted or updated');
    
    // Optional cleanup function
    return () => {
      console.log('Cleanup before component unmounts');
    };
  }, []); // Dependency array

  return <div>Hello World</div>;
}
```

## Dependency Array

The dependency array controls when the effect runs:

### No Dependency Array (Runs on every render)
```jsx
useEffect(() => {
  console.log('Runs on every render');
});
```

### Empty Dependency Array (Runs only once)
```jsx
useEffect(() => {
  console.log('Runs only once when component mounts');
}, []);
```

### With Dependencies (Runs when dependencies change)
```jsx
useEffect(() => {
  console.log('Runs when count or name changes');
}, [count, name]);
```

## Data Fetching with useEffect

### Basic API Call Example
```jsx
import { useState, useEffect } from 'react';

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchUser = async () => {
      try {
        setLoading(true);
        const response = await fetch(`https://jsonplaceholder.typicode.com/users/${userId}`);
        
        if (!response.ok) {
          throw new Error('Failed to fetch user');
        }
        
        const userData = await response.json();
        setUser(userData);
        setError(null);
      } catch (err) {
        setError(err.message);
        setUser(null);
      } finally {
        setLoading(false);
      }
    };

    fetchUser();
  }, [userId]); // Re-run when userId changes

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error}</div>;
  if (!user) return <div>No user found</div>;

  return (
    <div>
      <h2>{user.name}</h2>
      <p>Email: {user.email}</p>
      <p>Phone: {user.phone}</p>
      <p>Website: {user.website}</p>
    </div>
  );
}
```

### Multiple API Calls
```jsx
function Dashboard() {
  const [users, setUsers] = useState([]);
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const fetchData = async () => {
      try {
        const [usersResponse, postsResponse] = await Promise.all([
          fetch('https://jsonplaceholder.typicode.com/users'),
          fetch('https://jsonplaceholder.typicode.com/posts')
        ]);

        const usersData = await usersResponse.json();
        const postsData = await postsResponse.json();

        setUsers(usersData);
        setPosts(postsData);
      } catch (error) {
        console.error('Error fetching data:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, []);

  if (loading) return <div>Loading dashboard...</div>;

  return (
    <div>
      <h2>Dashboard</h2>
      <section>
        <h3>Users ({users.length})</h3>
        <ul>
          {users.map(user => (
            <li key={user.id}>{user.name}</li>
          ))}
        </ul>
      </section>
      
      <section>
        <h3>Posts ({posts.length})</h3>
        <ul>
          {posts.slice(0, 5).map(post => (
            <li key={post.id}>{post.title}</li>
          ))}
        </ul>
      </section>
    </div>
  );
}
```

## Using Axios for API Calls

Axios is a popular HTTP client that provides a more powerful and flexible API for making requests.

### Installing Axios
```bash
npm install axios
```

### Basic Axios Usage
```jsx
import { useState, useEffect } from 'react';
import axios from 'axios';

function PostsList() {
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const fetchPosts = async () => {
      try {
        setLoading(true);
        const response = await axios.get('https://jsonplaceholder.typicode.com/posts');
        setPosts(response.data);
      } catch (error) {
        console.error('Error fetching posts:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchPosts();
  }, []);

  if (loading) return <div>Loading posts...</div>;

  return (
    <div>
      <h2>Posts</h2>
      {posts.map(post => (
        <div key={post.id} style={{ border: '1px solid #ccc', margin: '10px', padding: '10px' }}>
          <h3>{post.title}</h3>
          <p>{post.body}</p>
        </div>
      ))}
    </div>
  );
}
```

### Creating a Custom API Hook
```jsx
import { useState, useEffect } from 'react';
import axios from 'axios';

function useApi(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchData = async () => {
      try {
        setLoading(true);
        const response = await axios.get(url);
        setData(response.data);
        setError(null);
      } catch (err) {
        setError(err.message);
        setData(null);
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, [url]);

  return { data, loading, error };
}

// Usage
function UserList() {
  const { data: users, loading, error } = useApi('https://jsonplaceholder.typicode.com/users');

  if (loading) return <div>Loading users...</div>;
  if (error) return <div>Error: {error}</div>;

  return (
    <div>
      <h2>Users</h2>
      <ul>
        {users?.map(user => (
          <li key={user.id}>{user.name} - {user.email}</li>
        ))}
      </ul>
    </div>
  );
}
```

## Advanced useEffect Patterns

### Cleanup Functions
```jsx
function TimerComponent() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(prev => prev + 1);
    }, 1000);

    // Cleanup function
    return () => {
      clearInterval(interval);
      console.log('Timer cleaned up');
    };
  }, []); // Empty dependency array means this runs only once

  return <div>Timer: {seconds}s</div>;
}
```

### Event Listeners
```jsx
function WindowSizeComponent() {
  const [windowSize, setWindowSize] = useState({
    width: window.innerWidth,
    height: window.innerHeight
  });

  useEffect(() => {
    const handleResize = () => {
      setWindowSize({
        width: window.innerWidth,
        height: window.innerHeight
      });
    };

    window.addEventListener('resize', handleResize);

    // Cleanup
    return () => {
      window.removeEventListener('resize', handleResize);
    };
  }, []);

  return (
    <div>
      <p>Window width: {windowSize.width}px</p>
      <p>Window height: {windowSize.height}px</p>
    </div>
  );
}
```

### WebSocket Connection
```jsx
function ChatComponent() {
  const [messages, setMessages] = useState([]);
  const [socket, setSocket] = useState(null);

  useEffect(() => {
    // Create WebSocket connection
    const newSocket = new WebSocket('ws://localhost:8080');
    setSocket(newSocket);

    newSocket.onmessage = (event) => {
      const message = JSON.parse(event.data);
      setMessages(prev => [...prev, message]);
    };

    // Cleanup
    return () => {
      newSocket.close();
    };
  }, []);

  const sendMessage = (message) => {
    if (socket) {
      socket.send(JSON.stringify(message));
    }
  };

  return (
    <div>
      <h2>Chat</h2>
      <div>
        {messages.map((msg, index) => (
          <div key={index}>{msg.text}</div>
        ))}
      </div>
      <button onClick={() => sendMessage({ text: 'Hello!' })}>
        Send Hello
      </button>
    </div>
  );
}
```

## Handling POST, PUT, DELETE Requests

### POST Request
```jsx
function CreateUserForm() {
  const [formData, setFormData] = useState({ name: '', email: '' });
  const [loading, setLoading] = useState(false);
  const [message, setMessage] = useState('');

  const handleSubmit = async (e) => {
    e.preventDefault();
    setLoading(true);

    try {
      const response = await axios.post('https://jsonplaceholder.typicode.com/users', formData);
      setMessage(`User created with ID: ${response.data.id}`);
      setFormData({ name: '', email: '' });
    } catch (error) {
      setMessage('Error creating user');
    } finally {
      setLoading(false);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        placeholder="Name"
        value={formData.name}
        onChange={(e) => setFormData({ ...formData, name: e.target.value })}
        required
      />
      <input
        type="email"
        placeholder="Email"
        value={formData.email}
        onChange={(e) => setFormData({ ...formData, email: e.target.value })}
        required
      />
      <button type="submit" disabled={loading}>
        {loading ? 'Creating...' : 'Create User'}
      </button>
      {message && <p>{message}</p>}
    </form>
  );
}
```

### PUT Request
```jsx
function UpdateUser({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    axios.get(`https://jsonplaceholder.typicode.com/users/${userId}`)
      .then(response => setUser(response.data))
      .catch(error => console.error('Error fetching user:', error));
  }, [userId]);

  const handleUpdate = async () => {
    if (!user) return;

    setLoading(true);
    try {
      const updatedUser = { ...user, name: user.name + ' (Updated)' };
      const response = await axios.put(
        `https://jsonplaceholder.typicode.com/users/${userId}`,
        updatedUser
      );
      setUser(response.data);
    } catch (error) {
      console.error('Error updating user:', error);
    } finally {
      setLoading(false);
    }
  };

  if (!user) return <div>Loading user...</div>;

  return (
    <div>
      <input
        type="text"
        value={user.name}
        onChange={(e) => setUser({ ...user, name: e.target.value })}
      />
      <button onClick={handleUpdate} disabled={loading}>
        {loading ? 'Updating...' : 'Update User'}
      </button>
    </div>
  );
}
```

### DELETE Request
```jsx
function DeleteUser({ userId, onDelete }) {
  const [loading, setLoading] = useState(false);

  const handleDelete = async () => {
    if (!window.confirm('Are you sure you want to delete this user?')) {
      return;
    }

    setLoading(true);
    try {
      await axios.delete(`https://jsonplaceholder.typicode.com/users/${userId}`);
      onDelete(userId);
    } catch (error) {
      console.error('Error deleting user:', error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <button onClick={handleDelete} disabled={loading}>
      {loading ? 'Deleting...' : 'Delete User'}
    </button>
  );
}
```

## Error Handling and Retry Logic

### Custom Hook with Retry
```jsx
function useApiWithRetry(url, retries = 3) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let retryCount = 0;

    const fetchData = async () => {
      try {
        setLoading(true);
        const response = await axios.get(url);
        setData(response.data);
        setError(null);
      } catch (err) {
        if (retryCount < retries) {
          retryCount++;
          console.log(`Retrying... Attempt ${retryCount}`);
          setTimeout(fetchData, 1000 * retryCount);
        } else {
          setError(err.message);
          setData(null);
        }
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, [url, retries]);

  return { data, loading, error };
}
```

## Debouncing API Calls

```jsx
import { useState, useEffect } from 'react';

function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);

  return debouncedValue;
}

function SearchComponent() {
  const [searchTerm, setSearchTerm] = useState('');
  const [results, setResults] = useState([]);
  const [loading, setLoading] = useState(false);

  const debouncedSearchTerm = useDebounce(searchTerm, 500);

  useEffect(() => {
    if (debouncedSearchTerm) {
      const searchResults = async () => {
        setLoading(true);
        try {
          const response = await axios.get(
            `https://jsonplaceholder.typicode.com/users?name_like=${debouncedSearchTerm}`
          );
          setResults(response.data);
        } catch (error) {
          console.error('Search error:', error);
        } finally {
          setLoading(false);
        }
      };

      searchResults();
    } else {
      setResults([]);
    }
  }, [debouncedSearchTerm]);

  return (
    <div>
      <input
        type="text"
        placeholder="Search users..."
        value={searchTerm}
        onChange={(e) => setSearchTerm(e.target.value)}
      />
      {loading && <div>Searching...</div>}
      <ul>
        {results.map(user => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    </div>
  );
}
```

## Best Practices

1. **Always include dependency arrays** to prevent infinite loops
2. **Clean up side effects** to prevent memory leaks
3. **Handle loading and error states** properly
4. **Use custom hooks** for reusable API logic
5. **Implement proper error boundaries** for better UX
6. **Debounce search inputs** to reduce API calls
7. **Use abort controllers** for cancelable requests

## Common Pitfalls

1. **Missing dependencies** causing stale closures
2. **Infinite loops** from incorrect dependency arrays
3. **Not cleaning up** subscriptions or timers
4. **Race conditions** with async operations
5. **Memory leaks** from uncleaned effects

## Practice Exercise

Create a component that:
1. Fetches a list of posts from an API
2. Allows users to search posts by title (with debouncing)
3. Shows loading and error states
4. Implements retry logic for failed requests
5. Cleanly handles component unmounting

## Summary

`useEffect` is essential for:
- Handling side effects in functional components
- Data fetching and API integration
- Managing subscriptions and timers
- DOM manipulation
- Cleanup and memory management

Combined with proper API handling techniques, `useEffect` enables you to build dynamic, data-driven React applications.

## Checklists

- [ ] Understand useEffect syntax and dependency array
- [ ] Implement basic data fetching with useEffect
- [ ] Handle loading, error, and success states
- [ ] Create custom hooks for API calls
- [ ] Use axios for HTTP requests
- [ ] Implement cleanup functions
- [ ] Handle different HTTP methods (GET, POST, PUT, DELETE)
- [ ] Add debouncing for search functionality
- [ ] Implement retry logic for failed requests
- [ ] Practice proper error handling
- [ ] Understand and prevent infinite loops
- [ ] Test component unmounting and cleanup
