# Async/Await & Fetch API Practice Exercises

## Exercise 1: Basic Async/Await

### Problem
Convert this Promise chain to async/await:

```javascript
function getData() {
    return fetch('https://api.example.com/data')
        .then(response => response.json())
        .then(data => console.log(data))
        .catch(error => console.error(error));
}
```

### Solution
```javascript
async function getData() {
    try {
        const response = await fetch('https://api.example.com/data');
        const data = await response.json();
        console.log(data);
    } catch (error) {
        console.error(error);
    }
}
```

## Exercise 2: Fetch User Data from JSONPlaceholder

### Problem
Fetch and display users from JSONPlaceholder API:

```javascript
async function fetchUsers() {
    // Your code here
    // 1. Fetch from https://jsonplaceholder.typicode.com/users
    // 2. Parse JSON response
    // 3. Return array of users
    // 4. Handle errors
}

const users = await fetchUsers();
users.forEach(user => {
    console.log(`${user.name} (${user.email})`);
});
```

### Solution
```javascript
async function fetchUsers() {
    try {
        const response = await fetch('https://jsonplaceholder.typicode.com/users');
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        const users = await response.json();
        return users;
    } catch (error) {
        console.error('Failed to fetch users:', error);
        return [];
    }
}

const users = await fetchUsers();
users.forEach(user => {
    console.log(`${user.name} (${user.email})`);
});
```

## Exercise 3: Fetch with Parameters

### Problem
Create a function that fetches posts by user ID:

```javascript
async function getPostsByUserId(userId) {
    // Fetch posts filtered by userId
    // Return the posts array
}

const userPosts = await getPostsByUserId(1);
console.log(`User 1 has ${userPosts.length} posts`);
```

### Solution
```javascript
async function getPostsByUserId(userId) {
    try {
        const response = await fetch(
            `https://jsonplaceholder.typicode.com/posts?userId=${userId}`
        );
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        const posts = await response.json();
        return posts;
    } catch (error) {
        console.error('Failed to fetch posts:', error);
        return [];
    }
}

const userPosts = await getPostsByUserId(1);
console.log(`User 1 has ${userPosts.length} posts`);
```

## Exercise 4: Multiple Parallel Requests

### Problem
Fetch users and posts in parallel using Promise.all():

```javascript
async function fetchMultipleData() {
    // Fetch both users and posts in parallel
    // Return an object with both arrays
}

const { users, posts } = await fetchMultipleData();
console.log(`Loaded ${users.length} users and ${posts.length} posts`);
```

### Solution
```javascript
async function fetchMultipleData() {
    try {
        const [usersResponse, postsResponse] = await Promise.all([
            fetch('https://jsonplaceholder.typicode.com/users'),
            fetch('https://jsonplaceholder.typicode.com/posts')
        ]);
        
        const [users, posts] = await Promise.all([
            usersResponse.json(),
            postsResponse.json()
        ]);
        
        return { users, posts };
    } catch (error) {
        console.error('Failed to fetch data:', error);
        return { users: [], posts: [] };
    }
}

const { users, posts } = await fetchMultipleData();
console.log(`Loaded ${users.length} users and ${posts.length} posts`);
```

## Exercise 5: POST Request

### Problem
Create a function to add a new post:

```javascript
async function createPost(title, body, userId) {
    // POST to https://jsonplaceholder.typicode.com/posts
    // Send JSON data
    // Return the created post
}

const newPost = await createPost('My Title', 'My content', 1);
console.log(newPost);
```

### Solution
```javascript
async function createPost(title, body, userId) {
    try {
        const response = await fetch('https://jsonplaceholder.typicode.com/posts', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({ title, body, userId })
        });
        
        if (!response.ok) {
            throw new Error(`Failed to create post: ${response.status}`);
        }
        
        const post = await response.json();
        return post;
    } catch (error) {
        console.error('Error creating post:', error);
        throw error;
    }
}

const newPost = await createPost('My Title', 'My content', 1);
console.log(newPost);
// { id: 101, title: 'My Title', body: 'My content', userId: 1 }
```

## Exercise 6: Chained Async Operations

### Problem
Fetch a user, then fetch their posts, then fetch comments for the first post:

```javascript
async function getUserWithPostsAndComments(userId) {
    // 1. Fetch user
    // 2. Fetch user's posts
    // 3. Fetch comments for first post
    // 4. Return combined data
}

const data = await getUserWithPostsAndComments(1);
console.log(data);
```

### Solution
```javascript
async function getUserWithPostsAndComments(userId) {
    try {
        // Step 1: Fetch user
        const userResponse = await fetch(
            `https://jsonplaceholder.typicode.com/users/${userId}`
        );
        
        if (!userResponse.ok) {
            throw new Error('User not found');
        }
        
        const user = await userResponse.json();
        
        // Step 2: Fetch user's posts
        const postsResponse = await fetch(
            `https://jsonplaceholder.typicode.com/posts?userId=${userId}`
        );
        
        const posts = await postsResponse.json();
        
        // Step 3: Fetch comments for first post
        if (posts.length > 0) {
            const commentsResponse = await fetch(
                `https://jsonplaceholder.typicode.com/posts/${posts[0].id}/comments`
            );
            
            const comments = await commentsResponse.json();
            
            return {
                user,
                posts,
                firstPostComments: comments
            };
        }
        
        return { user, posts, firstPostComments: [] };
    } catch (error) {
        console.error('Error:', error);
        throw error;
    }
}

const data = await getUserWithPostsAndComments(1);
console.log(data);
```

## Exercise 7: Retry Logic with Async/Await

### Problem
Create a fetch function with automatic retry:

```javascript
async function fetchWithRetry(url, maxRetries = 3) {
    // Try to fetch, retry on failure up to maxRetries times
    // Add a small delay between retries
}

const data = await fetchWithRetry('https://api.example.com/data');
```

### Solution
```javascript
async function fetchWithRetry(url, maxRetries = 3, delay = 1000) {
    for (let attempt = 1; attempt <= maxRetries; attempt++) {
        try {
            const response = await fetch(url);
            
            if (response.ok) {
                return await response.json();
            }
            
            throw new Error(`HTTP ${response.status}`);
        } catch (error) {
            if (attempt === maxRetries) {
                console.error(`Failed after ${maxRetries} attempts:`, error);
                throw error;
            }
            
            console.log(`Attempt ${attempt} failed, retrying...`);
            await new Promise(resolve => setTimeout(resolve, delay));
        }
    }
}

// Usage
try {
    const data = await fetchWithRetry('https://jsonplaceholder.typicode.com/posts/1');
    console.log(data);
} catch (error) {
    console.error('All retries failed');
}
```

## Exercise 8: API Service with Async/Await

### Problem
Create a reusable API service class using async/await:

```javascript
class API {
    constructor(baseURL) {
        this.baseURL = baseURL;
    }
    
    async get(endpoint) { /* Your code */ }
    async post(endpoint, data) { /* Your code */ }
    async put(endpoint, data) { /* Your code */ }
    async delete(endpoint) { /* Your code */ }
}

// Usage
const api = new API('https://jsonplaceholder.typicode.com');
const posts = await api.get('/posts');
const newPost = await api.post('/posts', { title: 'Test', body: 'Content', userId: 1 });
```

### Solution
```javascript
class API {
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

        const response = await fetch(url, config);
        
        if (!response.ok) {
            const errorData = await response.json().catch(() => ({}));
            throw new Error(errorData.message || `HTTP ${response.status}`);
        }

        const text = await response.text();
        return text ? JSON.parse(text) : null;
    }

    async get(endpoint) {
        return this.request(endpoint, { method: 'GET' });
    }

    async post(endpoint, data) {
        return this.request(endpoint, {
            method: 'POST',
            body: JSON.stringify(data)
        });
    }

    async put(endpoint, data) {
        return this.request(endpoint, {
            method: 'PUT',
            body: JSON.stringify(data)
        });
    }

    async delete(endpoint) {
        return this.request(endpoint, { method: 'DELETE' });
    }
}

// Usage
const api = new API('https://jsonplaceholder.typicode.com');

const posts = await api.get('/posts');
console.log(`Fetched ${posts.length} posts`);

const newPost = await api.post('/posts', {
    title: 'Test',
    body: 'Content',
    userId: 1
});
console.log('Created post:', newPost);
```

## Challenge: Build a Complete CRUD Application

### Problem
Create a complete set of functions to manage posts:

```javascript
// Implement these functions:
async function getAllPosts() { }
async function getPostById(id) { }
async function createPost(postData) { }
async function updatePost(id, updates) { }
async function deletePost(id) { }

// Test your implementation
const allPosts = await getAllPosts();
console.log(`Total posts: ${allPosts.length}`);

const firstPost = await getPostById(1);
console.log('First post:', firstPost.title);

const newPost = await createPost({
    title: 'New Post',
    body: 'Post content',
    userId: 1
});
console.log('Created:', newPost);

const updated = await updatePost(newPost.id, { title: 'Updated Title' });
console.log('Updated:', updated);

await deletePost(newPost.id);
console.log('Deleted successfully');
```

### Solution
```javascript
const API_URL = 'https://jsonplaceholder.typicode.com';

async function getAllPosts() {
    const response = await fetch(`${API_URL}/posts`);
    if (!response.ok) throw new Error('Failed to fetch posts');
    return await response.json();
}

async function getPostById(id) {
    const response = await fetch(`${API_URL}/posts/${id}`);
    if (!response.ok) throw new Error('Post not found');
    return await response.json();
}

async function createPost(postData) {
    const response = await fetch(`${API_URL}/posts`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(postData)
    });
    if (!response.ok) throw new Error('Failed to create post');
    return await response.json();
}

async function updatePost(id, updates) {
    const response = await fetch(`${API_URL}/posts/${id}`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(updates)
    });
    if (!response.ok) throw new Error('Failed to update post');
    return await response.json();
}

async function deletePost(id) {
    const response = await fetch(`${API_URL}/posts/${id}`, {
        method: 'DELETE'
    });
    if (!response.ok) throw new Error('Failed to delete post');
    return await response.json();
}

// Test
const allPosts = await getAllPosts();
console.log(`Total posts: ${allPosts.length}`);

const firstPost = await getPostById(1);
console.log('First post:', firstPost.title);

const newPost = await createPost({
    title: 'New Post',
    body: 'Post content',
    userId: 1
});
console.log('Created:', newPost);

const updated = await updatePost(newPost.id, { title: 'Updated Title' });
console.log('Updated:', updated);

await deletePost(newPost.id);
console.log('Deleted successfully');
```

## Key Takeaways

- **async/await** makes asynchronous code easier to read and write
- Always use **try/catch** for error handling with async/await
- Use **Promise.all()** for parallel async operations
- The **Fetch API** is the modern way to make HTTP requests
- Always check **response.ok** to handle HTTP errors
- Use appropriate HTTP methods: GET, POST, PUT, DELETE
- Set **Content-Type: application/json** header for JSON data
- Create reusable API service classes for cleaner code
- Implement retry logic for unreliable network operations
- Practice converting Promise chains to async/await for better code organization