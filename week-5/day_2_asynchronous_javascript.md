# Day 2: Asynchronous JavaScript

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Understand what asynchronous programming is and why it's important
- Work with callbacks and recognize callback hell
- Create and handle Promises for better async flow control
- Use async/await syntax for cleaner asynchronous code
- Make HTTP requests using the Fetch API
- Handle errors effectively in asynchronous operations

---

## 📚 Introduction to Asynchronous Programming

### What is Asynchronous Programming?

JavaScript is **single-threaded**, meaning it can only do one thing at a time. However, many operations (like fetching data from a server, reading files, or timers) take time to complete. Asynchronous programming allows JavaScript to handle these time-consuming operations without blocking the main thread.

### Synchronous vs Asynchronous

```javascript
// Synchronous code - executes line by line
console.log("Start");
console.log("Middle");
console.log("End");
// Output: Start → Middle → End

// Asynchronous code - doesn't block execution
console.log("Start");
setTimeout(() => console.log("Async operation"), 1000);
console.log("End");
// Output: Start → End → Async operation (after 1 second)
```

---

## 🔄 Callbacks

### Basic Callback Pattern

A callback is a function passed as an argument to another function, which is then invoked when the first function completes.

```javascript
// Simple callback example
function fetchData(callback) {
    setTimeout(() => {
        const data = { id: 1, name: "John Doe" };
        callback(data);
    }, 1000);
}

fetchData((user) => {
    console.log("Received user:", user);
});
```

### Callback Hell (Pyramid of Doom)

When multiple async operations depend on each other, callbacks can become nested and hard to read:

```javascript
// Callback hell example
getUser(1, (user) => {
    getPosts(user.id, (posts) => {
        getComments(posts[0].id, (comments) => {
            getAuthor(comments[0].authorId, (author) => {
                console.log("Final data:", author);
            });
        });
    });
});
```

---

## 🎁 Promises

### What is a Promise?

A Promise is an object representing the eventual completion (or failure) of an asynchronous operation. It can be in one of three states:
- **Pending**: Initial state, not yet fulfilled or rejected
- **Fulfilled**: Operation completed successfully
- **Rejected**: Operation failed

### Creating and Using Promises

```javascript
// Creating a promise
const myPromise = new Promise((resolve, reject) => {
    setTimeout(() => {
        const success = true; // Simulate success/failure
        if (success) {
            resolve("Operation successful!");
        } else {
            reject("Operation failed!");
        }
    }, 1000);
});

// Using the promise
myPromise
    .then((result) => {
        console.log("Success:", result);
    })
    .catch((error) => {
        console.log("Error:", error);
    })
    .finally(() => {
        console.log("Operation completed");
    });
```

### Promise Chaining

Promises solve callback hell by allowing chainable operations:

```javascript
// Promise chaining example
function getUser(id) {
    return new Promise((resolve) => {
        setTimeout(() => resolve({ id, name: "John Doe" }), 1000);
    });
}

function getPosts(userId) {
    return new Promise((resolve) => {
        setTimeout(() => resolve([
            { id: 1, title: "Post 1", userId },
            { id: 2, title: "Post 2", userId }
        ]), 1000);
    });
}

function getComments(postId) {
    return new Promise((resolve) => {
        setTimeout(() => resolve([
            { id: 1, text: "Great post!", postId }
        ]), 1000);
    });
}

// Clean chain instead of callback hell
getUser(1)
    .then(user => getPosts(user.id))
    .then(posts => getComments(posts[0].id))
    .then(comments => console.log("Comments:", comments))
    .catch(error => console.log("Error:", error));
```

### Promise Static Methods

```javascript
// Promise.all - waits for all promises to resolve
const promise1 = Promise.resolve(3);
const promise2 = new Promise(resolve => setTimeout(() => resolve('foo'), 1000));
const promise3 = Promise.resolve(42);

Promise.all([promise1, promise2, promise3])
    .then(values => console.log(values)); // [3, 'foo', 42]

// Promise.race - resolves when first promise resolves
const promise4 = new Promise(resolve => setTimeout(() => resolve('first'), 500));
const promise5 = new Promise(resolve => setTimeout(() => resolve('second'), 1000));

Promise.race([promise4, promise5])
    .then(value => console.log(value)); // 'first'

// Promise.allSettled - waits for all promises to settle (resolve or reject)
const promise6 = Promise.resolve(33);
const promise7 = new Promise((resolve, reject) => setTimeout(() => reject('fail'), 1000));

Promise.allSettled([promise6, promise7])
    .then(results => console.log(results));
```

---

## ⚡ Async/Await

### Introduction to Async/Await

Async/await is syntactic sugar built on top of Promises that makes asynchronous code look and behave more like synchronous code.

```javascript
// Promise approach
function fetchUser() {
    return fetch('https://api.example.com/user/1')
        .then(response => response.json())
        .then(user => console.log(user))
        .catch(error => console.log('Error:', error));
}

// Async/await approach
async function fetchUserAsync() {
    try {
        const response = await fetch('https://api.example.com/user/1');
        const user = await response.json();
        console.log(user);
    } catch (error) {
        console.log('Error:', error);
    }
}
```

### Async Function Rules

```javascript
// 1. Functions marked with 'async' always return a promise
async function getData() {
    return "Hello"; // Automatically wrapped in Promise.resolve()
}

getData().then(data => console.log(data)); // "Hello"

// 2. 'await' can only be used inside async functions
async function example() {
    const result = await somePromise(); // Waits for promise to resolve
    console.log(result);
}

// 3. Error handling with try/catch
async function withErrorHandling() {
    try {
        const data = await riskyOperation();
        return data;
    } catch (error) {
        console.log("Caught error:", error);
        throw error; // Re-throw if needed
    } finally {
        console.log("Cleanup code");
    }
}
```

### Multiple Async Operations

```javascript
// Sequential execution (one after another)
async function sequential() {
    const user = await getUser(1);
    const posts = await getPosts(user.id);
    const comments = await getComments(posts[0].id);
    return { user, posts, comments };
}

// Parallel execution (all at once)
async function parallel() {
    const [user, posts, comments] = await Promise.all([
        getUser(1),
        getPosts(1),
        getComments(1)
    ]);
    return { user, posts, comments };
}

// Mixed approach
async function mixed() {
    const user = await getUser(1);
    const [posts, comments] = await Promise.all([
        getPosts(user.id),
        getComments(user.id)
    ]);
    return { user, posts, comments };
}
```

---

## 🌐 Fetch API

### Basic Fetch Usage

The Fetch API provides a modern interface for making HTTP requests.

```javascript
// Basic GET request
async function fetchUserData(userId) {
    try {
        const response = await fetch(`https://jsonplaceholder.typicode.com/users/${userId}`);
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        const user = await response.json();
        return user;
    } catch (error) {
        console.log('Fetch error:', error);
    }
}

// POST request
async function createUserData(userData) {
    try {
        const response = await fetch('https://jsonplaceholder.typicode.com/users', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify(userData)
        });
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        const newUser = await response.json();
        return newUser;
    } catch (error) {
        console.log('POST error:', error);
    }
}
```

### Fetch with Different HTTP Methods

```javascript
// PUT request (update)
async function updateUser(userId, userData) {
    const response = await fetch(`https://jsonplaceholder.typicode.com/users/${userId}`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(userData)
    });
    return await response.json();
}

// DELETE request
async function deleteUser(userId) {
    const response = await fetch(`https://jsonplaceholder.typicode.com/users/${userId}`, {
        method: 'DELETE'
    });
    return response.status === 200 ? 'User deleted' : 'Delete failed';
}

// PATCH request (partial update)
async function patchUser(userId, partialData) {
    const response = await fetch(`https://jsonplaceholder.typicode.com/users/${userId}`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(partialData)
    });
    return await response.json();
}
```

---

## 🛠️ Error Handling in Async Code

### Promise Error Handling

```javascript
// Multiple ways to handle promise rejections
const promise = new Promise((resolve, reject) => {
    setTimeout(() => reject("Something went wrong"), 1000);
});

// Method 1: .catch()
promise.catch(error => console.log("Caught:", error));

// Method 2: .then() with rejection handler
promise.then(
    result => console.log("Success:", result),
    error => console.log("Caught:", error)
);

// Method 3: try/catch with async/await
async function handlePromise() {
    try {
        const result = await promise;
        console.log("Success:", result);
    } catch (error) {
        console.log("Caught:", error);
    }
}
```

### Error Handling Best Practices

```javascript
// 1. Always handle rejections
async function goodExample() {
    try {
        const data = await fetchData();
        return processData(data);
    } catch (error) {
        console.log("Operation failed:", error.message);
        // Return fallback value or re-throw
        return null;
    }
}

// 2. Handle specific error types
async function specificErrorHandling() {
    try {
        const response = await fetch(url);
        if (!response.ok) {
            if (response.status === 404) {
                throw new Error('Resource not found');
            } else if (response.status === 500) {
                throw new Error('Server error');
            }
        }
        return await response.json();
    } catch (error) {
        if (error instanceof TypeError) {
            console.log("Network error");
        } else {
            console.log("Other error:", error.message);
        }
    }
}

// 3. Error propagation
async function nestedExample() {
    try {
        const result = await innerFunction();
        return result;
    } catch (error) {
        // Log and re-throw for higher-level handling
        console.log("Error in nestedExample:", error);
        throw error;
    }
}
```

---

## 🎯 Practical Examples

### Example 1: Loading User Profile

```javascript
async function loadUserProfile(userId) {
    try {
        // Load user data
        const userResponse = await fetch(`/api/users/${userId}`);
        const user = await userResponse.json();
        
        // Load user's posts in parallel
        const [postsResponse, friendsResponse] = await Promise.all([
            fetch(`/api/users/${userId}/posts`),
            fetch(`/api/users/${userId}/friends`)
        ]);
        
        const posts = await postsResponse.json();
        const friends = await friendsResponse.json();
        
        return {
            user,
            posts,
            friends,
            loadedAt: new Date().toISOString()
        };
    } catch (error) {
        console.log('Failed to load profile:', error);
        throw new Error('Unable to load user profile');
    }
}
```

### Example 2: Retry Mechanism

```javascript
async function fetchWithRetry(url, maxRetries = 3, delay = 1000) {
    for (let i = 0; i < maxRetries; i++) {
        try {
            const response = await fetch(url);
            if (!response.ok) throw new Error(`HTTP ${response.status}`);
            return await response.json();
        } catch (error) {
            console.log(`Attempt ${i + 1} failed:`, error.message);
            
            if (i === maxRetries - 1) {
                throw new Error(`Failed after ${maxRetries} attempts`);
            }
            
            // Wait before retrying
            await new Promise(resolve => setTimeout(resolve, delay * (i + 1)));
        }
    }
}
```

---

## 🧪 Practice Exercises

### Exercise 1: Convert Callbacks to Promises
```javascript
// Convert this callback-based function to use Promises
function downloadFile(url, callback) {
    setTimeout(() => {
        if (url.includes('valid')) {
            callback(null, 'File content');
        } else {
            callback('Invalid URL');
        }
    }, 1000);
}

// Your task: Rewrite this using Promises
```

### Exercise 2: Create an Async Data Loader
```javascript
// Create a function that loads multiple resources in parallel
// and returns an object with all the data
const resources = {
    user: 'https://jsonplaceholder.typicode.com/users/1',
    posts: 'https://jsonplaceholder.typicode.com/posts?userId=1',
    comments: 'https://jsonplaceholder.typicode.com/comments?postId=1'
};

// Your task: Write an async function that loads all resources
```

### Exercise 3: Error Handling Practice
```javascript
// Write a function that fetches data and handles different types of errors:
// - Network errors
// - 404 Not Found
// - 500 Server Error
// - Invalid JSON response

async function robustFetch(url) {
    // Your implementation here
}
```

---

## ✅ Daily Checklist

- [ ] **Understand async concepts**: Can explain why asynchronous programming is necessary in JavaScript
- [ ] **Work with callbacks**: Can write and use callback functions, and identify callback hell
- [ ] **Create and use Promises**: Can write promise-based code and handle chaining
- [ ] **Master async/await**: Can convert promise chains to clean async/await syntax
- [ ] **Use Fetch API**: Can make GET, POST, PUT, DELETE requests with proper error handling
- [ ] **Handle async errors**: Can implement proper error handling for all async operations
- [ ] **Complete practice exercises**: Successfully converted callbacks to promises and implemented robust data loading
- [ ] **Understand parallel vs sequential**: Can decide when to use Promise.all vs sequential awaits

---

## 🚀 Next Steps

Tomorrow we'll explore **Advanced DOM Manipulation**, where you'll learn to create dynamic web pages by manipulating HTML elements, handling events efficiently, and implementing event delegation. These async skills will be crucial for building interactive applications that respond to user actions and fetch data from servers.

## 💡 Pro Tip

Always handle your promises! Unhandled promise rejections can cause memory leaks and unexpected behavior. Use `.catch()` with promise chains or `try/catch` with async/await to ensure your async code is robust and predictable.
