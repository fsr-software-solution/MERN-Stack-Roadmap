# Async/Await & Fetch API

## Introduction to Async/Await

Async/await is syntactic sugar built on top of Promises that makes asynchronous code look and behave like synchronous code, making it easier to read and write.

### Basic Syntax

```javascript
// Async function declaration
async function fetchData() {
    // Function body
}

// Async arrow function
const fetchData = async () => {
    // Function body
};
```

### The `async` Keyword

- Makes a function always return a Promise
- If the function returns a value, the Promise resolves with that value
- If the function throws an error, the Promise rejects with that error

```javascript
async function greet() {
    return 'Hello!';
}

greet().then(message => console.log(message)); // 'Hello!'

// Equivalent to:
function greet() {
    return Promise.resolve('Hello!');
}
```

### The `await` Keyword

- Can only be used inside an `async` function
- Pauses execution until the Promise settles (resolves or rejects)
- Returns the resolved value of the Promise
- Throws the rejected error if the Promise rejects

```javascript
async function getData() {
    console.log('Start');
    
    const result = await new Promise(resolve => {
        setTimeout(() => resolve('Done!'), 2000);
    });
    
    console.log(result); // 'Done!' (after 2 seconds)
    console.log('End');
}

getData();
// Output:
// Start
// (wait 2 seconds)
// Done!
// End
```

## Error Handling with Async/Await

### Try/Catch with Async/Await

```javascript
async function fetchUser() {
    try {
        const response = await fetch('https://api.example.com/users/1');
        const user = await response.json();
        return user;
    } catch (error) {
        console.error('Failed to fetch user:', error);
        throw error; // Re-throw if you want the caller to handle it
    }
}
```

### Handling Multiple Async Operations

```javascript
async function processOrder(orderId) {
    try {
        // Step 1: Validate order
        const order = await validateOrder(orderId);
        
        // Step 2: Process payment
        const payment = await processPayment(order.total);
        
        // Step 3: Update inventory
        await updateInventory(order.items);
        
        // Step 4: Send confirmation
        await sendConfirmation(order.email);
        
        return { success: true, orderId };
    } catch (error) {
        console.error('Order processing failed:', error);
        return { success: false, error: error.message };
    }
}
```

## The Fetch API

The Fetch API provides a modern interface for making HTTP requests in the browser.

### Basic Fetch Usage

```javascript
// Simple GET request
fetch('https://api.example.com/users')
    .then(response => {
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        return response.json();
    })
    .then(data => console.log(data))
    .catch(error => console.error('Error:', error));
```

### Fetch with Async/Await

```javascript
async function getUsers() {
    try {
        const response = await fetch('https://api.example.com/users');
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        const data = await response.json();
        return data;
    } catch (error) {
        console.error('Failed to fetch users:', error);
    }
}

const users = await getUsers();
console.log(users);
```

### Making POST Requests

```javascript
async function createUser(userData) {
    try {
        const response = await fetch('https://api.example.com/users', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify(userData)
        });
        
        if (!response.ok) {
            throw new Error(`Failed to create user: ${response.status}`);
        }
        
        const newUser = await response.json();
        return newUser;
    } catch (error) {
        console.error('Error creating user:', error);
        throw error;
    }
}

// Usage
const newUser = await createUser({
    name: 'Alice',
    email: 'alice@example.com'
});
console.log(newUser);
```

### Fetch Options

```javascript
const options = {
    method: 'GET', // GET, POST, PUT, DELETE, PATCH
    headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer token123'
    },
    body: JSON.stringify({ key: 'value' }), // For POST/PUT/PATCH
    mode: 'cors', // cors, no-cors, same-origin
    credentials: 'include', // include, omit, same-origin
    cache: 'no-cache', // default, no-cache, reload, force-cache
    redirect: 'follow', // follow, error, manual
    referrerPolicy: 'no-referrer' // no-referrer, no-referrer-when-downgrade, etc.
};

const response = await fetch('https://api.example.com/data', options);
```

## Complete Examples

### Example 1: Fetching Data from JSONPlaceholder

```javascript
async function fetchPosts() {
    try {
        const response = await fetch('https://jsonplaceholder.typicode.com/posts');
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        const posts = await response.json();
        return posts.slice(0, 5); // Get first 5 posts
    } catch (error) {
        console.error('Failed to fetch posts:', error);
        return [];
    }
}

// Usage
const posts = await fetchPosts();
posts.forEach(post => {
    console.log(`${post.id}. ${post.title}`);
});
```

### Example 2: Sequential vs Parallel Fetching

```javascript
// Sequential (slower) - waits for each request
async function fetchSequentially() {
    const usersResponse = await fetch('https://jsonplaceholder.typicode.com/users');
    const users = await usersResponse.json();
    
    const postsResponse = await fetch('https://jsonplaceholder.typicode.com/posts');
    const posts = await postsResponse.json();
    
    const commentsResponse = await fetch('https://jsonplaceholder.typicode.com/comments');
    const comments = await commentsResponse.json();
    
    return { users, posts, comments };
}

// Parallel (faster) - all requests start at once
async function fetchInParallel() {
    const [usersResponse, postsResponse, commentsResponse] = await Promise.all([
        fetch('https://jsonplaceholder.typicode.com/users'),
        fetch('https://jsonplaceholder.typicode.com/posts'),
        fetch('https://jsonplaceholder.typicode.com/comments')
    ]);
    
    const [users, posts, comments] = await Promise.all([
        usersResponse.json(),
        postsResponse.json(),
        commentsResponse.json()
    ]);
    
    return { users, posts, comments };
}
```

### Example 3: API Service Class

```javascript
class APIService {
    constructor(baseURL) {
        this.baseURL = baseURL;
    }

    async request(endpoint, options = {}) {
        const url = `${this.baseURL}${endpoint}`;
        const config = {
            headers: {
                'Content-Type': 'application/json',
                ...options.headers
            },
            ...options
        };

        try {
            const response = await fetch(url, config);
            
            if (!response.ok) {
                const errorData = await response.json().catch(() => ({}));
                throw new Error(errorData.message || `HTTP ${response.status}`);
            }

            // Handle no content responses
            const text = await response.text();
            return text ? JSON.parse(text) : null;
        } catch (error) {
            console.error(`API Error (${endpoint}):`, error);
            throw error;
        }
    }

    // Convenience methods
    get(endpoint) {
        return this.request(endpoint, { method: 'GET' });
    }

    post(endpoint, data) {
        return this.request(endpoint, {
            method: 'POST',
            body: JSON.stringify(data)
        });
    }

    put(endpoint, data) {
        return this.request(endpoint, {
            method: 'PUT',
            body: JSON.stringify(data)
        });
    }

    delete(endpoint) {
        return this.request(endpoint, { method: 'DELETE' });
    }
}

// Usage
const api = new APIService('https://jsonplaceholder.typicode.com');

const posts = await api.get('/posts');
const newPost = await api.post('/posts', {
    title: 'My Post',
    body: 'Post content',
    userId: 1
});
```

### Example 4: Real-World Data Fetching Pattern

```javascript
async function fetchUserData(userId) {
    try {
        // Fetch user, posts, and comments in parallel
        const [userResponse, postsResponse] = await Promise.all([
            fetch(`https://jsonplaceholder.typicode.com/users/${userId}`),
            fetch(`https://jsonplaceholder.typicode.com/posts?userId=${userId}`)
        ]);

        if (!userResponse.ok) {
            throw new Error('User not found');
        }

        const user = await userResponse.json();
        const posts = await postsResponse.json();

        // Fetch comments for each post in parallel
        const commentsPromises = posts.slice(0, 3).map(post =>
            fetch(`https://jsonplaceholder.typicode.com/posts/${post.id}/comments`)
                .then(res => res.json())
        );

        const commentsArray = await Promise.all(commentsPromises);
        
        // Add comments to posts
        const postsWithComments = posts.slice(0, 3).map((post, index) => ({
            ...post,
            comments: commentsArray[index]
        }));

        return {
            ...user,
            posts: postsWithComments
        };
    } catch (error) {
        console.error('Failed to fetch user data:', error);
        throw error;
    }
}

// Usage
const userData = await fetchUserData(1);
console.log(userData);
```

## Key Takeaways

- **`async`** makes a function return a Promise
- **`await`** pauses execution until a Promise settles
- Async/await makes asynchronous code look synchronous and easier to read
- Use **try/catch** for error handling with async/await
- **Fetch API** is the modern way to make HTTP requests
- Always check `response.ok` to handle HTTP errors
- Use **Promise.all()** for parallel requests to improve performance
- Consider creating an API service class for reusable fetch logic
- Fetch doesn't reject on HTTP errors (4xx, 5xx) - you must check manually
- Use `.json()`, `.text()`, `.blob()` to parse response body