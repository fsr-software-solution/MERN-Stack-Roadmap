# Day 1: Project Setup (Backend Structure)

## Learning Objectives

By the end of this lesson, you will be able to:
- Organize a backend project using proper folder structure
- Understand the MVC (Model-View-Controller) pattern
- Set up environment variables using `.env` files
- Configure a professional Node.js/Express project structure

---

## Introduction

As your backend applications grow in complexity, organizing your code becomes crucial for maintainability, scalability, and collaboration. Today, we'll learn how to structure a professional backend project using industry best practices.

---

## 1. Backend Project Structure

### Why Project Structure Matters

- **Maintainability**: Easy to find and modify code
- **Scalability**: Add new features without breaking existing code
- **Collaboration**: Team members can work on different parts simultaneously
- **Debugging**: Isolate issues to specific modules

### Standard Backend Folder Structure

```
project-name/
├── src/
│   ├── controllers/     # Handle request logic
│   ├── models/         # Database schemas/models
│   ├── routes/         # API route definitions
│   ├── middleware/     # Custom middleware functions
│   ├── utils/          # Helper functions
│   ├── config/         # Configuration files
│   └── app.js          # Main application file
├── .env                # Environment variables
├── .gitignore          # Git ignore file
├── package.json        # Dependencies and scripts
└── server.js           # Server entry point
```

---

## 2. Understanding MVC Pattern

### What is MVC?

MVC (Model-View-Controller) is a design pattern that separates an application into three main logical components:

#### **Models**
- Represent data and business logic
- Handle database operations
- Define data structure and validation

#### **Views**
- Handle the presentation layer
- Render data to the user
- In APIs, views are often JSON responses

#### **Controllers**
- Handle user input and interactions
- Process requests and responses
- Connect models and views

### MVC in Backend APIs

```javascript
// Model: Defines data structure
const User = require('../models/User');

// Controller: Handles request logic
const getUser = async (req, res) => {
  try {
    const users = await User.find();
    res.json(users);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
};

// Route: Defines endpoint
app.get('/api/users', getUser);
```

---

## 3. Environment Variables

### What are Environment Variables?

Environment variables are dynamic values that affect the behavior of running processes on a computer. They're used to:

- Store sensitive information (API keys, database URLs)
- Configure different environments (development, production)
- Keep configuration separate from code

### Setting Up `.env` File

1. **Install dotenv package**
```bash
npm install dotenv
```

2. **Create `.env` file** in project root
```env
# Server Configuration
PORT=5000
NODE_ENV=development

# Database
MONGODB_URI=mongodb://localhost:27017/myapp
DB_NAME=myapp

# JWT Secret
JWT_SECRET=your_super_secret_key_here

# API Keys
API_KEY=your_api_key_here
```

3. **Create `.env.example` file** (for version control)
```env
# Server Configuration
PORT=5000
NODE_ENV=development

# Database
MONGODB_URI=
DB_NAME=

# JWT Secret
JWT_SECRET=

# API Keys
API_KEY=
```

4. **Load environment variables in your app**
```javascript
// At the top of your main file
require('dotenv').config();

// Use environment variables
const PORT = process.env.PORT || 5000;
const MONGODB_URI = process.env.MONGODB_URI;
```

### Security Best Practices

- **Never commit `.env` files** to version control
- Add `.env` to your `.gitignore` file
- Use different `.env` files for different environments
- Keep secrets truly secret (don't hardcode them)

---

## 4. Setting Up the Project Structure

### Step-by-Step Setup

1. **Initialize project**
```bash
mkdir my-backend-app
cd my-backend-app
npm init -y
```

2. **Install dependencies**
```bash
npm install express mongoose dotenv cors helmet
npm install -D nodemon
```

3. **Create folder structure**
```bash
mkdir -p src/{controllers,models,routes,middleware,utils,config}
```

4. **Create basic files**
```bash
touch src/app.js server.js .env .gitignore
```

### Basic File Contents

#### **server.js** (Entry Point)
```javascript
const app = require('./src/app');
const PORT = process.env.PORT || 5000;

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

#### **src/app.js** (Main App File)
```javascript
require('dotenv').config();
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');

const app = express();

// Middleware
app.use(helmet());
app.use(cors());
app.use(express.json());

// Routes will be added here
// app.use('/api/users', userRoutes);

module.exports = app;
```

#### **.gitignore**
```
node_modules
.env
.env.local
.env.production
.DS_Store
logs
*.log
```

---

## 5. Package.json Scripts

### Useful Scripts for Development

Add these scripts to your `package.json`:

```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  }
}
```

### Running Your Application

- **Development**: `npm run dev` (uses nodemon for auto-restart)
- **Production**: `npm start` (runs with node)

---

## 6. Best Practices

### Code Organization Tips

1. **Keep related files together**
2. **Use descriptive names**
3. **Separate concerns**
4. **Keep configuration separate**
5. **Use absolute imports when possible**

### File Naming Conventions

- **Controllers**: `userController.js`, `postController.js`
- **Models**: `User.js`, `Post.js` (PascalCase for models)
- **Routes**: `userRoutes.js`, `postRoutes.js`
- **Middleware**: `auth.js`, `validation.js`

### Import/Export Patterns

```javascript
// Default export (one per file)
const express = require('express');
module.exports = express;

// Named exports (multiple per file)
const { validateUser, validatePost } = require('./middleware/validation');
```

---

## 7. Common Pitfalls to Avoid

### ❌ Don't Do This

- Put everything in one file
- Hardcode configuration values
- Commit sensitive data
- Use inconsistent naming
- Skip error handling

### ✅ Do This Instead

- Organize code into logical modules
- Use environment variables
- Keep secrets secure
- Follow naming conventions
- Handle errors properly

---

## 📝 Checklists

- [ ] **Project Structure Created**: Organized folders for controllers, models, routes, middleware, utils, and config
- [ ] **Environment Variables Set Up**: `.env` file created with necessary variables and `.env.example` for version control
- [ ] **Dependencies Installed**: Express, Mongoose, dotenv, cors, helmet, and nodemon installed
- [ ] **Basic App Structure**: `server.js` and `src/app.js` files created with proper configuration
- [ ] **Git Configuration**: `.gitignore` file created to exclude sensitive files and node_modules
- [ ] **Package Scripts**: Development and production scripts added to package.json
- [ ] **MVC Pattern Understanding**: Can explain how Models, Views, and Controllers work together
- [ ] **Security Best Practices**: Environment variables secured and not committed to version control

---

## 🎯 Summary

Today you learned how to structure a professional backend application using industry best practices. You now have the foundation to build scalable, maintainable Node.js applications that can grow with your needs.

**Next Up**: Tomorrow we'll dive into REST API design principles and build CRUD operations using our new project structure!
