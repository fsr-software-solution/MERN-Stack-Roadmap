# useEffect Hook & API Calls in React

## Introduction to useEffect

The `useEffect` Hook lets you perform side effects in functional components. Side effects include:
- Data fetching
- DOM manipulation
- Subscriptions
- Timers
- Logging

### Basic Syntax

```javascript
import React, { useState, useEffect } from 'react';

function Example() {
    const [count, setCount] = useState(0);

    // This effect runs after every render
    useEffect(() => {
        document.title = `You clicked ${count} times`;
    });

    return (
        <div>
            <p>You clicked {count} times</p>
            <button onClick={() => setCount(count + 1)}>
                Click me
            </button>
        </div>
    );
}
```

## The Dependency Array

The second argument to `useEffect` is the dependency array. It controls when the effect runs:

### No Dependency Array (Runs on Every Render)

```javascript
useEffect(() => {
    // This runs after EVERY render
    console.log('Component rendered');
});
```

### Empty Dependency Array (Runs Once on Mount)

```javascript
useEffect(() => {
    // This runs only once, similar to componentDidMount
    console.log('Component mounted');
}, []);
```

### With Dependencies (Runs When Dependencies Change)

```javascript
const [count, setCount] = useState(0);

useEffect(() => {
    // This runs when 'count' changes
    console.log('Count changed:', count);
}, [count]); // Only re-run if count changes
```

### Multiple Dependencies

```javascript
const [name, setName] = useState('');
const [age, setAge] = useState(0);

useEffect(() => {
    // This runs when name OR age changes
    console.log('Name or age changed');
}, [name, age]);
```

## Cleanup Function

Effects can return a cleanup function that runs before the component unmounts or before the next effect:

```javascript
useEffect(() => {
    const timer = setInterval(() => {
        console.log('Tick');
    }, 1000);

    // Cleanup function
    return () => {
        clearInterval(timer);
        console.log('Cleanup');
    };
}, []);
```

## Data Fetching with useEffect

### Basic API Call

```javascript
import React, { useState, useEffect } from 'react';

function UserList() {
    const [users, setUsers] = useState([]);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);

    useEffect(() => {
        const fetchUsers = async () => {
            try {
                const response = await fetch('https://jsonplaceholder.typicode.com/users');
                if (!response.ok) {
                    throw new Error('Failed to fetch users');
                }
                const data = await response.json();
                setUsers(data);
                setLoading(false);
            } catch (err) {
                setError(err.message);
                setLoading(false);
            }
        };

        fetchUsers();
    }, []); // Empty array = run once on mount

    if (loading) return <div>Loading...</div>;
    if (error) return <div>Error: {error}</div>;

    return (
        <ul>
            {users.map(user => (
                <li key={user.id}>{user.name}</li>
            ))}
        </ul>
    );
}
```

### Fetching Based on Props/State

```javascript
function UserPosts({ userId }) {
    const [posts, setPosts] = useState([]);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        const fetchPosts = async () => {
            setLoading(true);
            const response = await fetch(
                `https://jsonplaceholder.typicode.com/posts?userId=${userId}`
            );
            const data = await response.json();
            setPosts(data);
            setLoading(false);
        };

        if (userId) {
            fetchPosts();
        }
    }, [userId]); // Re-fetch when userId changes

    if (loading) return <div>Loading posts...</div>;

    return (
        <ul>
            {posts.map(post => (
                <li key={post.id}>{post.title}</li>
            ))}
        </ul>
    );
}
```

### Using AbortController for Cancellation

```javascript
useEffect(() => {
    const controller = new AbortController();

    const fetchData = async () => {
        try {
            const response = await fetch('/api/data', {
                signal: controller.signal
            });
            const data = await response.json();
            setData(data);
        } catch (error) {
            if (error.name !== 'AbortError') {
                setError(error.message);
            }
        }
    };

    fetchData();

    // Cancel the request if component unmounts
    return () => controller.abort();
}, []);
```

## Custom Hook for Data Fetching

Create a reusable hook for data fetching:

```javascript
// hooks/useFetch.js
import { useState, useEffect } from 'react';

function useFetch(url) {
    const [data, setData] = useState(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);

    useEffect(() => {
        const controller = new AbortController();

        const fetchData = async () => {
            try {
                const response = await fetch(url, {
                    signal: controller.signal
                });
                
                if (!response.ok) {
                    throw new Error(`HTTP error! status: ${response.status}`);
                }
                
                const result = await response.json();
                setData(result);
                setLoading(false);
            } catch (err) {
                if (err.name !== 'AbortError') {
                    setError(err.message);
                    setLoading(false);
                }
            }
        };

        fetchData();

        return () => controller.abort();
    }, [url]);

    return { data, loading, error };
}

export default useFetch;

// Usage in component
function UserProfile() {
    const { data: user, loading, error } = useFetch(
        'https://jsonplaceholder.typicode.com/users/1'
    );

    if (loading) return <div>Loading...</div>;
    if (error) return <div>Error: {error}</div>;

    return (
        <div>
            <h1>{user.name}</h1>
            <p>{user.email}</p>
        </div>
    );
}
```

## Complete Example: Search Component

```javascript
import React, { useState, useEffect } from 'react';

function SearchUsers() {
    const [query, setQuery] = useState('');
    const [users, setUsers] = useState([]);
    const [loading, setLoading] = useState(false);
    const [error, setError] = useState(null);

    useEffect(() => {
        // Don't fetch if query is empty
        if (!query.trim()) {
            setUsers([]);
            return;
        }

        const fetchUsers = async () => {
            setLoading(true);
            setError(null);

            try {
                const response = await fetch(
                    `https://jsonplaceholder.typicode.com/users?name_like=${query}`
                );
                
                if (!response.ok) {
                    throw new Error('Failed to search users');
                }
                
                const data = await response.json();
                setUsers(data);
            } catch (err) {
                setError(err.message);
            } finally {
                setLoading(false);
            }
        };

        // Debounce the search
        const timeoutId = setTimeout(() => {
            fetchUsers();
        }, 300);

        // Cleanup timeout on unmount or query change
        return () => clearTimeout(timeoutId);
    }, [query]);

    return (
        <div>
            <input
                type="text"
                value={query}
                onChange={(e) => setQuery(e.target.value)}
                placeholder="Search users..."
            />

            {loading && <p>Searching...</p>}
            {error && <p style={{ color: 'red' }}>Error: {error}</p>}

            <ul>
                {users.map(user => (
                    <li key={user.id}>
                        {user.name} ({user.email})
                    </li>
                ))}
            </ul>

            {!loading && !error && users.length === 0 && query && (
                <p>No users found.</p>
            )}
        </div>
    );
}

export default SearchUsers;
```

## Key Takeaways

- `useEffect` handles side effects in functional components
- The dependency array controls when effects run
- Empty array `[]` = run once on mount
- No array = run after every render
- Include dependencies that the effect uses
- Always clean up subscriptions and timers
- Use `AbortController` to cancel fetch requests
- Handle loading and error states in UI
- Create custom hooks for reusable data fetching logic
- Debounce user input for search functionality