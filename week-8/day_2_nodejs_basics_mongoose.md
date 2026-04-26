# Day 2: Node.js Basics and Mongoose

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Understand what Node.js is and its role in the MERN stack
- Work with Node.js modules and npm packages
- Set up a Node.js project with proper structure
- Install and configure Mongoose for MongoDB connections
- Create schemas and models using Mongoose
- Perform database operations using Mongoose in Node.js

---

## 📚 What is Node.js?

### Introduction

Node.js is a **JavaScript runtime environment** that allows you to run JavaScript outside of a web browser. It's built on Chrome's V8 JavaScript engine and enables JavaScript to be used for:

- **Backend development** (server-side applications)
- **API development**
- **Database operations**
- **File system operations**
- **Network programming**

### Why Node.js in MERN?

1. **Unified Language**: Use JavaScript for both frontend and backend
2. **Non-blocking I/O**: Excellent for handling many concurrent connections
3. **NPM Ecosystem**: Largest package registry in the world
4. **Fast Performance**: V8 engine provides excellent speed
5. **Perfect for APIs**: RESTful APIs and real-time applications

---

## 🏗️ Node.js Fundamentals

### Modules in Node.js

Node.js uses a **module system** to organize code. There are three types of modules:

#### 1. Core Modules (Built-in)

```javascript
// File system module
const fs = require('fs');

// Path module for file paths
const path = require('path');

// HTTP module for web servers
const http = require('http');

// Events module
const events = require('events');
```

#### 2. Local Modules (Your own files)

```javascript
// math.js
function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

module.exports = { add, subtract };

// app.js
const math = require('./math');
console.log(math.add(5, 3)); // 8
console.log(math.subtract(10, 4)); // 6
```

#### 3. Third-party Modules (NPM packages)

```javascript
// Installed via npm
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
```

---

## 📦 NPM (Node Package Manager)

### Basic NPM Commands

```bash
# Initialize a new Node.js project
npm init

# Initialize with default settings
npm init -y

# Install a package
npm install express

# Install as development dependency
npm install --save-dev nodemon

# Install multiple packages
npm install express mongoose cors dotenv

# Install specific version
npm install express@4.18.0

# Uninstall a package
npm uninstall express

# Update packages
npm update

# List installed packages
npm list

# Run scripts defined in package.json
npm run start
npm run dev
```

### package.json Structure

```json
{
  "name": "my-mern-app",
  "version": "1.0.0",
  "description": "A MERN stack application",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^7.5.0",
    "cors": "^2.8.5"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  },
  "keywords": ["mern", "node", "express", "mongodb"],
  "author": "Your Name",
  "license": "MIT"
}
```

---

## 🐘 Introduction to Mongoose

### What is Mongoose?

Mongoose is an **Object Data Modeling (ODM)** library for MongoDB and Node.js. It provides:

- **Schema validation**: Enforce structure on your data
- **Type casting**: Convert data to correct types
- **Business logic hooks**: Pre/post save hooks
- **Helper methods**: Built-in methods for common operations
- **Query building**: Chainable query API

### Why Use Mongoose?

1. **Schema Enforcement**: Ensures data consistency
2. **Validation**: Built-in data validation
3. **Middleware**: Pre/post hooks for operations
4. **Type Safety**: TypeScript-like experience
5. **Relationships**: Define relationships between data
6. **Query API**: Powerful and intuitive query methods

---

## 🛠️ Setting Up Your First Node.js + Mongoose Project

### Step 1: Project Setup

```bash
# Create project directory
mkdir my-node-app
cd my-node-app

# Initialize npm project
npm init -y

# Install required packages
npm install mongoose

# Install development dependencies
npm install --save-dev nodemon
```

### Step 2: Basic Project Structure

```
my-node-app/
├── node_modules/
├── models/
│   └── User.js
├── config/
│   └── db.js
├── package.json
├── package-lock.json
└── server.js
```

### Step 3: Database Connection

```javascript
// config/db.js
const mongoose = require('mongoose');

const connectDB = async () => {
  try {
    const conn = await mongoose.connect('mongodb://localhost:27017/myapp', {
      useNewUrlParser: true,
      useUnifiedTopology: true,
    });

    console.log(`MongoDB Connected: ${conn.connection.host}`);
  } catch (error) {
    console.error('Database connection error:', error);
    process.exit(1);
  }
};

module.exports = connectDB;
```

---

## 📋 Mongoose Schemas and Models

### Creating a Schema

```javascript
// models/User.js
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  username: {
    type: String,
    required: [true, 'Username is required'],
    unique: true,
    trim: true,
    minlength: [3, 'Username must be at least 3 characters'],
    maxlength: [30, 'Username cannot exceed 30 characters']
  },
  email: {
    type: String,
    required: [true, 'Email is required'],
    unique: true,
    lowercase: true,
    match: [/\S+@\S+\.\S+/, 'Please enter a valid email']
  },
  age: {
    type: Number,
    min: [0, 'Age cannot be negative'],
    max: [120, 'Age cannot exceed 120']
  },
  skills: [{
    type: String,
    enum: ['JavaScript', 'React', 'Node.js', 'MongoDB', 'CSS', 'HTML']
  }],
  isActive: {
    type: Boolean,
    default: true
  },
  profile: {
    firstName: String,
    lastName: String,
    bio: {
      type: String,
      maxlength: [500, 'Bio cannot exceed 500 characters']
    }
  }
}, {
  timestamps: true // Adds createdAt and updatedAt automatically
});

// Add instance method
userSchema.methods.getFullName = function() {
  return `${this.profile.firstName} ${this.profile.lastName}`;
};

// Add static method
userSchema.statics.findByEmail = function(email) {
  return this.findOne({ email: email.toLowerCase() });
};

// Add pre-save hook
userSchema.pre('save', function(next) {
  console.log('About to save user:', this.username);
  next();
});

// Add post-save hook
userSchema.post('save', function(doc) {
  console.log('User saved:', doc.username);
});

const User = mongoose.model('User', userSchema);

module.exports = User;
```

### Schema Types

```javascript
const exampleSchema = new mongoose.Schema({
  // String
  name: String,
  
  // Number
  age: Number,
  
  // Date
  birthDate: Date,
  
  // Buffer (for binary data)
  data: Buffer,
  
  // Boolean
  isActive: Boolean,
  
  // Mixed (any type)
  metadata: mongoose.Schema.Types.Mixed,
  
  // ObjectId (for references)
  author: mongoose.Schema.Types.ObjectId,
  
  // Array
  tags: [String],
  
  // Array of objects
  comments: [{
    text: String,
    author: String,
    createdAt: { type: Date, default: Date.now }
  }],
  
  // Nested object
  address: {
    street: String,
    city: String,
    zipCode: String
  }
});
```

---

## 💾 CRUD Operations with Mongoose

### Create Operations

```javascript
// server.js
const mongoose = require('mongoose');
const User = require('./models/User');
const connectDB = require('./config/db');

// Connect to database
connectDB();

// Create single user
const createUser = async () => {
  try {
    const user = new User({
      username: 'johndoe',
      email: 'john@example.com',
      age: 28,
      skills: ['JavaScript', 'React', 'Node.js'],
      profile: {
        firstName: 'John',
        lastName: 'Doe',
        bio: 'Full-stack developer passionate about web technologies'
      }
    });

    const savedUser = await user.save();
    console.log('User created:', savedUser);
  } catch (error) {
    console.error('Error creating user:', error.message);
  }
};

// Create multiple users
const createMultipleUsers = async () => {
  try {
    const users = await User.insertMany([
      {
        username: 'janedoe',
        email: 'jane@example.com',
        age: 26,
        skills: ['React', 'CSS', 'UI/UX'],
        profile: {
          firstName: 'Jane',
          lastName: 'Doe',
          bio: 'UI/UX designer with React expertise'
        }
      },
      {
        username: 'bobsmith',
        email: 'bob@example.com',
        age: 32,
        skills: ['Node.js', 'MongoDB', 'Express'],
        profile: {
          firstName: 'Bob',
          lastName: 'Smith',
          bio: 'Backend developer specializing in Node.js'
        }
      }
    ]);

    console.log('Users created:', users);
  } catch (error) {
    console.error('Error creating users:', error.message);
  }
};
```

### Read Operations

```javascript
// Find all users
const getAllUsers = async () => {
  try {
    const users = await User.find();
    console.log('All users:', users);
  } catch (error) {
    console.error('Error fetching users:', error.message);
  }
};

// Find user by ID
const getUserById = async (userId) => {
  try {
    const user = await User.findById(userId);
    console.log('User by ID:', user);
  } catch (error) {
    console.error('Error fetching user:', error.message);
  }
};

// Find user by specific field
const getUserByEmail = async (email) => {
  try {
    const user = await User.findOne({ email });
    console.log('User by email:', user);
  } catch (error) {
    console.error('Error fetching user:', error.message);
  }
};

// Find users with conditions
const getUsersByAge = async (minAge) => {
  try {
    const users = await User.find({ age: { $gte: minAge } });
    console.log(`Users ${minAge} and older:`, users);
  } catch (error) {
    console.error('Error fetching users:', error.message);
  }
};

// Find users with specific skills
const getUsersBySkill = async (skill) => {
  try {
    const users = await User.find({ skills: skill });
    console.log(`Users with ${skill} skill:`, users);
  } catch (error) {
    console.error('Error fetching users:', error.message);
  }
};

// Select specific fields
const getUserNames = async () => {
  try {
    const users = await User.find({}, 'username email age');
    console.log('User names:', users);
  } catch (error) {
    console.error('Error fetching users:', error.message);
  }
};

// Limit and sort results
const getTopUsers = async () => {
  try {
    const users = await User.find()
      .sort({ age: -1 }) // Sort by age descending
      .limit(5) // Limit to 5 results
      .select('username age skills'); // Select specific fields
    
    console.log('Top users by age:', users);
  } catch (error) {
    console.error('Error fetching users:', error.message);
  }
};
```

### Update Operations

```javascript
// Update user by ID
const updateUser = async (userId, updateData) => {
  try {
    const user = await User.findByIdAndUpdate(
      userId,
      updateData,
      { new: true, runValidators: true } // Return updated document
    );
    console.log('Updated user:', user);
  } catch (error) {
    console.error('Error updating user:', error.message);
  }
};

// Update user by condition
const updateUserByEmail = async (email, updateData) => {
  try {
    const user = await User.findOneAndUpdate(
      { email },
      updateData,
      { new: true }
    );
    console.log('Updated user:', user);
  } catch (error) {
    console.error('Error updating user:', error.message);
  }
};

// Add skill to user
const addSkill = async (userId, skill) => {
  try {
    const user = await User.findByIdAndUpdate(
      userId,
      { $addToSet: { skills: skill } }, // $addToSet prevents duplicates
      { new: true }
    );
    console.log('Skill added:', user);
  } catch (error) {
    console.error('Error adding skill:', error.message);
  }
};

// Remove skill from user
const removeSkill = async (userId, skill) => {
  try {
    const user = await User.findByIdAndUpdate(
      userId,
      { $pull: { skills: skill } },
      { new: true }
    );
    console.log('Skill removed:', user);
  } catch (error) {
    console.error('Error removing skill:', error.message);
  }
};

// Update multiple users
const updateMultipleUsers = async () => {
  try {
    const result = await User.updateMany(
      { age: { $lt: 25 } },
      { $set: { status: 'junior' } }
    );
    console.log('Update result:', result);
  } catch (error) {
    console.error('Error updating users:', error.message);
  }
};
```

### Delete Operations

```javascript
// Delete user by ID
const deleteUser = async (userId) => {
  try {
    const user = await User.findByIdAndDelete(userId);
    console.log('Deleted user:', user);
  } catch (error) {
    console.error('Error deleting user:', error.message);
  }
};

// Delete user by condition
const deleteUserByEmail = async (email) => {
  try {
    const user = await User.findOneAndDelete({ email });
    console.log('Deleted user:', user);
  } catch (error) {
    console.error('Error deleting user:', error.message);
  }
};

// Delete multiple users
const deleteUsersByAge = async (maxAge) => {
  try {
    const result = await User.deleteMany({ age: { $lt: maxAge } });
    console.log('Delete result:', result);
  } catch (error) {
    console.error('Error deleting users:', error.message);
  }
};
```

---

## 🔍 Advanced Mongoose Features

### Population (References)

```javascript
// Post model with reference to User
const postSchema = new mongoose.Schema({
  title: String,
  content: String,
  author: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User' // Reference to User model
  },
  tags: [String],
  createdAt: { type: Date, default: Date.now }
});

const Post = mongoose.model('Post', postSchema);

// Create post with user reference
const createPost = async () => {
  const user = await User.findOne({ username: 'johndoe' });
  
  const post = new Post({
    title: 'Getting Started with Node.js',
    content: 'Node.js is a powerful JavaScript runtime...',
    author: user._id,
    tags: ['nodejs', 'javascript', 'backend']
  });

  await post.save();
  console.log('Post created:', post);
};

// Get post with populated author
const getPostWithAuthor = async () => {
  const post = await Post.findById(postId).populate('author', 'username email');
  console.log('Post with author:', post);
};
```

### Virtual Fields

```javascript
// Add virtual to user schema
userSchema.virtual('fullName').get(function() {
  return `${this.profile.firstName} ${this.profile.lastName}`;
});

userSchema.virtual('ageInMonths').get(function() {
  return this.age * 12;
});

// Virtuals are not included in JSON output by default
userSchema.set('toJSON', { virtuals: true });
userSchema.set('toObject', { virtuals: true });
```

---

## 🛠️ Complete Example

```javascript
// server.js - Complete working example
const mongoose = require('mongoose');
const User = require('./models/User');
const connectDB = require('./config/db');

// Connect to database
connectDB();

// Main function to demonstrate all operations
const main = async () => {
  try {
    console.log('=== Creating Users ===');
    await createMultipleUsers();
    
    console.log('\n=== Finding Users ===');
    await getAllUsers();
    await getUsersBySkill('React');
    
    console.log('\n=== Updating Users ===');
    const user = await User.findOne({ username: 'johndoe' });
    await addSkill(user._id, 'MongoDB');
    
    console.log('\n=== Using Instance Methods ===');
    const updatedUser = await User.findById(user._id);
    console.log('Full name:', updatedUser.getFullName());
    
    console.log('\n=== Using Static Methods ===');
    const foundUser = await User.findByEmail('john@example.com');
    console.log('Found by email:', foundUser);
    
  } catch (error) {
    console.error('Error:', error.message);
  } finally {
    // Close connection
    mongoose.connection.close();
  }
};

// Run the main function
main();
```

---

## 🎯 Key Takeaways

1. **Node.js enables JavaScript on the server**, completing the full-stack JavaScript experience
2. **NPM provides access to thousands of packages** for extending functionality
3. **Mongoose provides schema-based modeling** for MongoDB with validation and helper methods
4. **Schemas define data structure**, while Models provide the interface to interact with the database
5. **CRUD operations in Mongoose** are promise-based and async/await friendly
6. **Mongoose features like population, virtuals, and middleware** provide powerful data modeling capabilities

---

## ✅ Checklists

- [ ] **Install Node.js** on your local machine
- [ ] **Create a new Node.js project** with `npm init`
- [ ] **Install Mongoose** and other necessary packages
- [ ] **Set up project structure** with models and config folders
- [ ] **Create database connection** using Mongoose
- [ ] **Define a User schema** with various field types and validation
- [ ] **Implement all CRUD operations** (Create, Read, Update, Delete)
- [ ] **Use schema validation** to ensure data integrity
- [ ] **Experiment with advanced features** like population and virtuals
- [ ] **Build a complete working example** that demonstrates all concepts
- [ ] **Understand the difference** between schemas and models
- [ ] **Practice error handling** in async/await operations

---

## 🚀 Next Steps

Tomorrow we'll learn about **Express.js**, which will allow us to create a web server and build RESTful APIs that can communicate with our MongoDB database through Mongoose!

---

## 💡 Additional Resources

- [Node.js Official Documentation](https://nodejs.org/docs/)
- [NPM Documentation](https://docs.npmjs.com/)
- [Mongoose Official Documentation](https://mongoosejs.com/docs/)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)
- [Mongoose Schema Types](https://mongoosejs.com/docs/schematypes.html)
