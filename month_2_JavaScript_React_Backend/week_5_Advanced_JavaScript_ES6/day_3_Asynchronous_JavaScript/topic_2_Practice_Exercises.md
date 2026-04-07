# Asynchronous JavaScript Practice Exercises

## Exercise 1: Understanding Async vs Sync

### Problem
Predict the output order:

```javascript
console.log('A');

setTimeout(() => {
    console.log('B');
}, 0);

console.log('C');

Promise.resolve().then(() => {
    console.log('D');
});

console.log('E');
```

### Solution
```javascript
// Output: A, C, E, D, B
```

### Explanation
- Synchronous code runs first: A, C, E
- Microtasks (Promises) run next: D
- Macrotasks (setTimeout) run last: B

## Exercise 2: Creating a Simple Promise

### Problem
Create a promise that resolves after 2 seconds with a message:

```javascript
function waitForTwoSeconds() {
    // Your code here
}

waitForTwoSeconds()
    .then(message => console.log(message));
// Should log after 2 seconds: "Done waiting!"
```

### Solution
```javascript
function waitForTwoSeconds() {
    return new Promise(resolve => {
        setTimeout(() => {
            resolve('Done waiting!');
        }, 2000);
    });
}

waitForTwoSeconds()
    .then(message => console.log(message));
```

## Exercise 3: Promise Chain

### Problem
Create a chain of promises that simulates a multi-step process:

```javascript
// Steps: Login -> Fetch User Data -> Fetch User Posts
function login() {
    // Returns promise with { token: 'abc123', userId: 1 }
}

function fetchUserData(userId) {
    // Returns promise with { id, name, email }
}

function fetchUserPosts(userId) {
    // Returns promise with array of posts
}

// Chain them together
```

### Solution
```javascript
function login() {
    return new Promise(resolve => {
        setTimeout(() => {
            resolve({ token: 'abc123', userId: 1 });
        }, 500);
    });
}

function fetchUserData(userId) {
    return new Promise(resolve => {
        setTimeout(() => {
            resolve({ id: userId, name: 'Alice', email: 'alice@example.com' });
        }, 500);
    });
}

function fetchUserPosts(userId) {
    return new Promise(resolve => {
        setTimeout(() => {
            resolve([
                { id: 1, title: 'First Post' },
                { id: 2, title: 'Second Post' }
            ]);
        }, 500);
    });
}

// Chain them
login()
    .then(credentials => {
        console.log('Logged in:', credentials.token);
        return fetchUserData(credentials.userId);
    })
    .then(user => {
        console.log('User:', user.name);
        return fetchUserPosts(user.id);
    })
    .then(posts => {
        console.log('Posts:', posts.length);
    })
    .catch(error => {
        console.error('Error:', error);
    });
```

## Exercise 4: Error Handling with Promises

### Problem
Add proper error handling to this promise chain:

```javascript
function riskyOperation() {
    return new Promise((resolve, reject) => {
        const success = Math.random() > 0.5;
        if (success) {
            resolve('Success!');
        } else {
            reject(new Error('Operation failed!'));
        }
    });
}

// Add error handling
riskyOperation()
    // Your code here
```

### Solution
```javascript
function riskyOperation() {
    return new Promise((resolve, reject) => {
        const success = Math.random() > 0.5;
        if (success) {
            resolve('Success!');
        } else {
            reject(new Error('Operation failed!'));
        }
    });
}

riskyOperation()
    .then(result => {
        console.log(result);
    })
    .catch(error => {
        console.error('Error caught:', error.message);
    })
    .finally(() => {
        console.log('Operation completed (success or failure)');
    });
```

## Exercise 5: Promise.all() for Parallel Operations

### Problem
Use Promise.all() to fetch data from multiple sources:

```javascript
function fetchUsers() {
    return new Promise(resolve => {
        setTimeout(() => resolve([{ id: 1, name: 'Alice' }]), 1000);
    });
}

function fetchPosts() {
    return new Promise(resolve => {
        setTimeout(() => resolve([{ id: 1, title: 'Hello' }]), 1500);
    });
}

function fetchComments() {
    return new Promise(resolve => {
        setTimeout(() => resolve([{ id: 1, text: 'Nice!' }]), 500);
    });
}

// Fetch all in parallel
```

### Solution
```javascript
Promise.all([fetchUsers(), fetchPosts(), fetchComments()])
    .then(([users, posts, comments]) => {
        console.log('Users:', users);
        console.log('Posts:', posts);
        console.log('Comments:', comments);
        console.log('All data loaded!');
    })
    .catch(error => {
        console.error('Failed to load data:', error);
    });
```

## Exercise 6: Refactor Callbacks to Promises

### Problem
Refactor this callback-based code to use promises:

```javascript
function getData(callback) {
    setTimeout(() => {
        callback(null, { data: 'test' });
    }, 1000);
}

getData((err, result) => {
    if (err) {
        console.error(err);
    } else {
        console.log(result);
    }
});
```

### Solution
```javascript
function getData() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve({ data: 'test' });
        }, 1000);
    });
}

getData()
    .then(result => console.log(result))
    .catch(err => console.error(err));
```

## Exercise 7: Simulating an API Call

### Problem
Create a function that simulates an API call with configurable delay and success rate:

```javascript
function simulateApiCall(options) {
    // options: { delay, successRate, responseData, errorMessage }
    // Returns a promise
}

// Test it
simulateApiCall({
    delay: 2000,
    successRate: 0.8,
    responseData: { id: 1, name: 'Test' },
    errorMessage: 'API Error'
}).then(console.log).catch(console.error);
```

### Solution
```javascript
function simulateApiCall({ 
    delay = 1000, 
    successRate = 0.9, 
    responseData = {}, 
    errorMessage = 'Error' 
}) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (Math.random() < successRate) {
                resolve(responseData);
            } else {
                reject(new Error(errorMessage));
            }
        }, delay);
    });
}

// Test successful call
simulateApiCall({
    delay: 2000,
    successRate: 0.8,
    responseData: { id: 1, name: 'Test' },
    errorMessage: 'API Error'
})
    .then(data => console.log('Success:', data))
    .catch(error => console.error('Failed:', error.message));
```

## Exercise 8: Retry Logic with Promises

### Problem
Create a function that retries a failed promise up to 3 times:

```javascript
function retry(promiseFn, maxRetries = 3) {
    // Your code here
}

// Test with a flaky function
function flakyOperation() {
    return new Promise((resolve, reject) => {
        if (Math.random() > 0.5) {
            resolve('Success!');
        } else {
            reject(new Error('Failed'));
        }
    });
}

retry(flakyOperation, 3)
    .then(console.log)
    .catch(console.error);
```

### Solution
```javascript
function retry(promiseFn, maxRetries = 3) {
    return promiseFn()
        .catch(error => {
            if (maxRetries <= 1) throw error;
            console.log(`Retrying... (${maxRetries - 1} attempts left)`);
            return retry(promiseFn, maxRetries - 1);
        });
}

// Test with a flaky function
function flakyOperation() {
    return new Promise((resolve, reject) => {
        if (Math.random() > 0.5) {
            resolve('Success!');
        } else {
            reject(new Error('Failed'));
        }
    });
}

retry(flakyOperation, 3)
    .then(result => console.log(result))
    .catch(error => console.error('All retries failed:', error.message));
```

## Challenge: Build a Simple Promise-Based Queue

### Problem
Create a queue system that processes tasks sequentially:

```javascript
class PromiseQueue {
    constructor() {
        this.queue = [];
        this.isRunning = false;
    }

    add(task) {
        // Add task to queue and process
    }

    processQueue() {
        // Process tasks one by one
    }
}

// Test it
const queue = new PromiseQueue();

queue.add(() => new Promise(resolve => {
    setTimeout(() => {
        console.log('Task 1 done');
        resolve();
    }, 1000);
}));

queue.add(() => new Promise(resolve => {
    setTimeout(() => {
        console.log('Task 2 done');
        resolve();
    }, 500);
}));

// Should output: Task 1 done, then Task 2 done
```

### Solution
```javascript
class PromiseQueue {
    constructor() {
        this.queue = [];
        this.isRunning = false;
    }

    add(task) {
        return new Promise((resolve, reject) => {
            this.queue.push({ task, resolve, reject });
            this.processQueue();
        });
    }

    processQueue() {
        if (this.isRunning || this.queue.length === 0) {
            return;
        }

        this.isRunning = true;
        const { task, resolve, reject } = this.queue.shift();

        task()
            .then(result => {
                resolve(result);
                this.isRunning = false;
                this.processQueue();
            })
            .catch(error => {
                reject(error);
                this.isRunning = false;
                this.processQueue();
            });
    }
}

// Test it
const queue = new PromiseQueue();

queue.add(() => new Promise(resolve => {
    setTimeout(() => {
        console.log('Task 1 done');
        resolve('Result 1');
    }, 1000);
})).then(result => console.log('Got:', result));

queue.add(() => new Promise(resolve => {
    setTimeout(() => {
        console.log('Task 2 done');
        resolve('Result 2');
    }, 500);
})).then(result => console.log('Got:', result));

// Output:
// Task 1 done
// Got: Result 1
// Task 2 done
// Got: Result 2
```

## Key Takeaways

- JavaScript is single-threaded but handles async operations via the event loop
- Callbacks can lead to "callback hell" with nested async operations
- Promises provide a cleaner way to handle async code
- Use `.then()` for success, `.catch()` for errors, `.finally()` for cleanup
- Promise chaining avoids deep nesting
- `Promise.all()` runs promises in parallel and waits for all
- `Promise.race()` returns when the first promise settles
- Always handle errors in promise chains
- Practice converting callbacks to promises for better code organization