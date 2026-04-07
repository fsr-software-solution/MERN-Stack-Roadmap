# Node.js Basics

## What is Node.js?

Node.js is a JavaScript runtime built on Chrome's V8 JavaScript engine. It allows you to run JavaScript on the server-side, outside of the browser.

### Key Features

- **Event-driven**: Uses events for communication between components
- **Non-blocking I/O**: Operations don't block the execution of other code
- **Asynchronous**: Perfect for I/O-heavy operations
- **Single-threaded**: Uses a single thread with an event loop

### Node.js vs Browser JavaScript

| Browser JavaScript | Node.js |
|-------------------|---------|
| DOM manipulation | No DOM access |
| Window object | Global object |
| Fetch API | Built-in HTTP module |
| LocalStorage | File system access |
| Runs in browser | Runs on server |

## Modules in Node.js

Node.js uses the CommonJS module system. Every file is a module, and you can export and import modules.

### Creating a Module

```javascript
// math.js
const add = (a, b) => a + b;
const subtract = (a, b) => a - b;
const multiply = (a, b) => a * b;
const divide = (a, b) => a / b;

module.exports = {
    add,
    subtract,
    multiply,
    divide
};

// Or export individually
module.exports.add = add;
module.exports.subtract = subtract;
```

### Using a Module

```javascript
// app.js
const math = require('./math');

console.log(math.add(5, 3)); // 8
console.log(math.subtract(10, 4)); // 6
console.log(math.multiply(2, 6)); // 12
console.log(math.divide(20, 4)); // 5
```

### Built-in Modules

Node.js comes with many built-in modules:

```javascript
// File system module
const fs = require('fs');

// Path module
const path = require('path');

// HTTP module
const http = require('http');

// OS module
const os = require('os');

// Events module
const events = require('events');
```

## npm Basics

npm (Node Package Manager) is the default package manager for Node.js.

### Common npm Commands

```bash
# Initialize a new project
npm init

# Initialize with defaults
npm init -y

# Install a package
npm install package-name

# Install and save as dependency
npm install package-name --save

# Install as dev dependency
npm install package-name --save-dev

# Install all dependencies from package.json
npm install

# Update a package
npm update package-name

# Uninstall a package
npm uninstall package-name

# List installed packages
npm list

# Run a script from package.json
npm run script-name
```

### package.json Structure

```json
{
    "name": "my-app",
    "version": "1.0.0",
    "description": "My Node.js application",
    "main": "index.js",
    "scripts": {
        "start": "node index.js",
        "dev": "nodemon index.js",
        "test": "jest"
    },
    "dependencies": {
        "express": "^4.18.0"
    },
    "devDependencies": {
        "nodemon": "^2.0.0"
    },
    "author": "Your Name",
    "license": "MIT"
}
```

## Working with the File System

```javascript
const fs = require('fs');
const path = require('path');

// Read a file (synchronous)
const data = fs.readFileSync('file.txt', 'utf8');
console.log(data);

// Read a file (asynchronous)
fs.readFile('file.txt', 'utf8', (err, data) => {
    if (err) {
        console.error(err);
        return;
    }
    console.log(data);
});

// Write to a file
fs.writeFileSync('output.txt', 'Hello, World!');

// Write to a file (asynchronous)
fs.writeFile('output.txt', 'Hello, World!', (err) => {
    if (err) {
        console.error(err);
        return;
    }
    console.log('File written successfully');
});

// Check if file exists
if (fs.existsSync('file.txt')) {
    console.log('File exists');
}

// Get file info
const stats = fs.statSync('file.txt');
console.log('Size:', stats.size);
console.log('Created:', stats.birthtime);

// List directory contents
const files = fs.readdirSync('./src');
console.log(files);

// Create directory
fs.mkdirSync('new-folder', { recursive: true });

// Delete file
fs.unlinkSync('file.txt');

// Path utilities
const fullPath = path.join('folder', 'subfolder', 'file.txt');
console.log(fullPath); // folder/subfolder/file.txt

const ext = path.extname('file.txt');
console.log(ext); // .txt

const base = path.basename('/path/to/file.txt');
console.log(base); // file.txt
```

## Creating a Simple Server

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
    // Set response header
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    
    // Send response
    res.end('Hello, World!');
});

const PORT = 3000;
server.listen(PORT, () => {
    console.log(`Server running at http://localhost:${PORT}`);
});
```

### Handling Different Routes

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
    const url = req.url;
    const method = req.method;

    if (url === '/' && method === 'GET') {
        res.writeHead(200, { 'Content-Type': 'text/html' });
        res.end('<h1>Home Page</h1>');
    } else if (url === '/about' && method === 'GET') {
        res.writeHead(200, { 'Content-Type': 'text/html' });
        res.end('<h1>About Page</h1>');
    } else if (url === '/api/data' && method === 'GET') {
        res.writeHead(200, { 'Content-Type': 'application/json' });
        res.end(JSON.stringify({ message: 'Hello from API' }));
    } else {
        res.writeHead(404, { 'Content-Type': 'text/html' });
        res.end('<h1>404 - Not Found</h1>');
    }
});

server.listen(3000, () => {
    console.log('Server running at http://localhost:3000');
});
```

## Complete Example: Simple File Server

```javascript
const http = require('http');
const fs = require('fs');
const path = require('path');

const PORT = 3000;
const PUBLIC_DIR = path.join(__dirname, 'public');

const server = http.createServer((req, res) => {
    const url = req.url === '/' ? '/index.html' : req.url;
    const filePath = path.join(PUBLIC_DIR, url);

    // Get file extension for content type
    const ext = path.extname(filePath);
    const contentTypes = {
        '.html': 'text/html',
        '.css': 'text/css',
        '.js': 'application/javascript',
        '.json': 'application/json',
        '.png': 'image/png',
        '.jpg': 'image/jpeg',
        '.gif': 'image/gif'
    };

    const contentType = contentTypes[ext] || 'text/plain';

    // Read and serve the file
    fs.readFile(filePath, (err, content) => {
        if (err) {
            if (err.code === 'ENOENT') {
                res.writeHead(404);
                res.end('File not found');
            } else {
                res.writeHead(500);
                res.end('Server error');
            }
        } else {
            res.writeHead(200, { 'Content-Type': contentType });
            res.end(content);
        }
    });
});

server.listen(PORT, () => {
    console.log(`Server running at http://localhost:${PORT}`);
});
```

## Key Takeaways

- Node.js runs JavaScript on the server
- Use `module.exports` to export and `require()` to import modules
- npm is the package manager for Node.js
- Use `fs` module for file system operations
- Use `path` module for path manipulation
- Use `http` module to create servers
- Always handle errors in file operations
- Use asynchronous methods for better performance
- `package.json` stores project metadata and dependencies
- Use `nodemon` for auto-reloading during development