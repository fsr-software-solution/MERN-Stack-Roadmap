# Asynchronous JavaScript: Callbacks & Promises

## What is Asynchronous Programming?

JavaScript is single-threaded, meaning it can only execute one task at a time. However, many operations (like fetching data from a server, reading files, or timers) take time to complete. Asynchronous programming allows JavaScript to handle these long-running operations without blocking the execution of other code.

### Synchronous vs Asynchronous

```javascript
// Synchronous - blocks execution
console.log('First');
console.log('Second'); // Waits for first to complete
console.log('Third');

// Asynchronous - doesn't block
console.log('First');
setTimeout(() => {
    console.log('Second (after 2 seconds)');
}, 2000);
console.log('Third'); // Executes immediately, doesn't wait

// Output order: First, Third, Second (after 2 seconds)
```

## Callbacks

A callback is a function passed as an argument to another function, which is executed after some operation completes.

### Basic Callback Example

```javascript
function fetchData(callback) {
    setTimeout(() => {
        const data = { id: 1, name: 'John' };
        callback(data);
    }, 1000);
}

function handleData(data) {
    console.log('Received:', data);
}

fetchData(handleData);
console.log('Fetching data...');

// Output:
// Fetching data...
// Received: { id: 1, name: 'John' }
```

### Callback with Error Handling

```javascript
function getUser(userId, callback) {
    setTimeout(() => {
        // Simulate random success/failure
        const success = Math.random() > 0.3;
        
        if (success) {
            callback(null, { id: userId, name: 'Alice' });
        } else {
            callback(new Error('User not found'));
        }
    }, 1000);
}

getUser(1, (error, user) => {
    if (error) {
        console.error('Error:', error.message);
    } else {
        console.log('User:', user);
    }
});
```

### Callback Hell (Pyramid of Doom)

When multiple asynchronous operations depend on each other, callbacks can become deeply nested and hard to read:

```javascript
// Callback Hell - hard to read and maintain
getUser(1, (error, user) => {
    if (error) {
        console.error(error);
    } else {
        getPosts(user.id, (error, posts) => {
            if (error) {
                console.error(error);
            } else {
                getComments(posts[0].id, (error, comments) => {
                    if (error) {
                        console.error(error);
                    } else {
                        console.log('Comments:', comments);
                    }
                });
            }
        });
    }
});
```

## Promises

A Promise is an object representing the eventual completion (or failure) of an asynchronous operation and its resulting value. Promises provide a cleaner alternative to callbacks.

### Promise States

- **Pending**: Initial state, neither fulfilled nor rejected
- **Fulfilled**: Operation completed successfully
- **Rejected**: Operation failed

### Creating a Promise

```javascript
const myPromise = new Promise((resolve, reject) => {
    setTimeout(() => {
        const success = true;
        
        if (success) {
            resolve('Operation completed successfully!');
        } else {
            reject('Operation failed!');
        }
    }, 1000);
});
```

### Using Promises with .then() and .catch()

```javascript
myPromise
    .then((result) => {
        console.log(result); // 'Operation completed successfully!'
    })
    .catch((error) => {
        console.error(error);
    })
    .finally(() => {
        console.log('Promise settled');
    });
```

### Promise Example: Fetching User Data

```javascript
function getUserPromise(userId) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            const success = Math.random() > 0.3;
            
            if (success) {
                resolve({ id: userId, name: 'Alice', email: 'alice@example.com' });
            } else {
                reject(new Error('User not found'));
            }
        }, 1000);
    });
}

// Using the promise
getUserPromise(1)
    .then(user => {
        console.log('User:', user);
        return user.email; // Can chain values
    })
    .then(email => {
        console.log('Email:', email);
    })
    .catch(error => {
        console.error('Error:', error.message);
    });
```

### Chaining Promises

```javascript
function getPosts(userId) {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve([
                { id: 1, title: 'First Post', userId },
                { id: 2, title: 'Second Post', userId }
            ]);
        }, 500);
    });
}

function getComments(postId) {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve([
                { id: 1, text: 'Great post!', postId },
                { id: 2, text: 'Thanks for sharing', postId }
            ]);
        }, 500);
    });
}

// Chaining promises - much cleaner than callbacks!
getUserPromise(1)
    .then(user => {
        console.log('User:', user.name);
        return getPosts(user.id);
    })
    .then(posts => {
        console.log('Posts:', posts.length);
        return getComments(posts[0].id);
    })
    .then(comments => {
        console.log('Comments:', comments.length);
    })
    .catch(error => {
        console.error('Error:', error.message);
    });
```

## Promise.all() - Running Promises in Parallel

```javascript
const promise1 = Promise.resolve(1);
const promise2 = Promise.resolve(2);
const promise3 = Promise.resolve(3);

Promise.all([promise1, promise2, promise3])
    .then(values => {
        console.log(values); // [1, 2, 3]
    })
    .catch(error => {
        console.error(error);
    });

// Real-world example: Fetch multiple resources
Promise.all([
    fetch('/api/users'),
    fetch('/api/posts'),
    fetch('/api/comments')
])
    .then(responses => Promise.all(responses.map(r => r.json())))
    .then(data => {
        const [users, posts, comments] = data;
        console.log('All data loaded:', { users, posts, comments });
    })
    .catch(error => {
        console.error('Failed to load data:', error);
    });
```

## Promise.race() - First to Complete Wins

```javascript
const fastPromise = new Promise(resolve => {
    setTimeout(() => resolve('Fast!'), 500);
});

const slowPromise = new Promise(resolve => {
    setTimeout(() => resolve('Slow!'), 2000);
});

Promise.race([fastPromise, slowPromise])
    .then(result => {
        console.log(result); // 'Fast!'
    });
```

## Complete Example: Refactoring Callbacks to Promises

```javascript
// Before: Callback Hell
function getUser(userId, callback) {
    setTimeout(() => {
        callback(null, { id: userId, name: 'Alice' });
    }, 1000);
}

function getPosts(userId, callback) {
    setTimeout(() => {
        callback(null, [{ id: 1, title: 'Hello World' }]);
    }, 500);
}

getUser(1, (err, user) => {
    if (err) return console.error(err);
    getPosts(user.id, (err, posts) => {
        if (err) return console.error(err);
        console.log(posts);
    });
});

// After: Promises
function getUserPromise(userId) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve({ id: userId, name: 'Alice' });
        }, 1000);
    });
}

function getPostsPromise(userId) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve([{ id: 1, title: 'Hello World' }]);
        }, 500);
    });
}

getUserPromise(1)
    .then(user => getPostsPromise(user.id))
    .then(posts => console.log(posts))
    .catch(err => console.error(err));
```

## Key Takeaways

- **Asynchronous programming** allows non-blocking operations in JavaScript
- **Callbacks** are functions passed to handle async results, but can lead to "callback hell"
- **Promises** provide a cleaner, more readable way to handle async operations
- A Promise can be: pending, fulfilled, or rejected
- Use `.then()` to handle success and `.catch()` to handle errors
- **Promise chaining** avoids nested callbacks
- **Promise.all()** waits for all promises to complete
- **Promise.race()** resolves when the first promise completes
- Promises are the foundation for async/await (covered in the next lesson)