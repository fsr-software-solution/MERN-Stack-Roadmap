# Day 1: MongoDB Basics

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Understand what MongoDB is and why it's used in the MERN stack
- Differentiate between SQL and NoSQL databases
- Work with MongoDB collections and documents
- Create and manage databases using mongosh
- Perform basic CRUD operations in MongoDB

---

## 📚 What is MongoDB?

### Introduction to NoSQL Databases

MongoDB is a **NoSQL** (Not Only SQL) database that stores data in a flexible, JSON-like format called **BSON** (Binary JSON). Unlike traditional SQL databases that use tables with fixed schemas, MongoDB uses:

- **Collections** (similar to tables in SQL)
- **Documents** (similar to rows in SQL, but much more flexible)

### Why MongoDB in MERN?

1. **JavaScript Native**: Uses JSON/BSON format, perfect for JavaScript applications
2. **Flexible Schema**: No rigid table structure - easy to evolve your data
3. **Scalable**: Handles large amounts of data efficiently
4. **Fast Performance**: Optimized for read-heavy operations
5. **Easy Integration**: Works seamlessly with Node.js

---

## 🏗️ MongoDB Structure

### Hierarchy

```
Database
├── Collection 1
│   ├── Document 1
│   ├── Document 2
│   └── Document 3
├── Collection 2
│   ├── Document 1
│   └── Document 2
└── Collection 3
    └── Document 1
```

### Document Example

```json
{
  "_id": "507f1f77bcf86cd799439011",
  "name": "John Doe",
  "email": "john@example.com",
  "age": 30,
  "skills": ["JavaScript", "React", "Node.js"],
  "address": {
    "street": "123 Main St",
    "city": "New York",
    "zipCode": "10001"
  },
  "createdAt": "2024-01-15T10:30:00Z"
}
```

---

## 💻 Getting Started with MongoDB

### Installation

1. **Install MongoDB Community Server**
   ```bash
   # For Ubuntu/Debian
   wget -qO - https://www.mongodb.org/static/pgp/server-7.0.asc | sudo apt-key add -
   sudo apt-get install -y mongodb-org
   
   # For macOS (using Homebrew)
   brew tap mongodb/brew
   brew install mongodb-community
   
   # For Windows
   # Download from https://www.mongodb.com/try/download/community
   ```

2. **Start MongoDB Service**
   ```bash
   # For Linux/macOS
   sudo systemctl start mongod
   
   # For macOS (if using Homebrew)
   brew services start mongodb-community
   ```

### Using mongosh (MongoDB Shell)

Open your terminal and type:
```bash
mongosh
```

You should see something like:
```
Current Mongosh Log ID: 65a1b2c3d4e5f6789012345
Connecting to:          mongodb://127.0.0.1:27017/?directConnection=true&serverSelectionTimeoutMS=2000
Using MongoDB:          7.0.0
Using Mongosh:          2.0.0
```

---

## 🗃️ Database and Collection Operations

### Basic Commands

```javascript
// Show all databases
show dbs

// Switch to or create a database
use myapp

// Show current database
db

// Show all collections in current database
show collections

// Drop current database
db.dropDatabase()
```

### Creating Collections

```javascript
// Create collection explicitly
db.createCollection("users")

// Insert document - collection created automatically
db.users.insertOne({ name: "Alice", age: 25 })
```

---

## 📝 CRUD Operations

### Create (Insert)

```javascript
// Insert single document
db.users.insertOne({
  name: "Bob Smith",
  email: "bob@example.com",
  age: 28,
  skills: ["HTML", "CSS", "JavaScript"]
})

// Insert multiple documents
db.users.insertMany([
  {
    name: "Carol Johnson",
    email: "carol@example.com",
    age: 32,
    skills: ["React", "Node.js", "MongoDB"]
  },
  {
    name: "David Wilson",
    email: "david@example.com",
    age: 26,
    skills: ["Vue.js", "Python", "PostgreSQL"]
  }
])
```

### Read (Find)

```javascript
// Find all documents
db.users.find()

// Find with pretty formatting
db.users.find().pretty()

// Find one document
db.users.findOne()

// Find with conditions
db.users.find({ age: 28 })

// Find with multiple conditions
db.users.find({ age: { $gte: 25 }, skills: "JavaScript" })

// Find specific fields
db.users.find({}, { name: 1, email: 1, _id: 0 })

// Count documents
db.users.countDocuments()
db.users.countDocuments({ age: { $gte: 25 } })
```

### Update

```javascript
// Update single document
db.users.updateOne(
  { name: "Bob Smith" },
  { $set: { age: 29 } }
)

// Update multiple documents
db.users.updateMany(
  { age: { $lt: 30 } },
  { $set: { status: "junior" } }
)

// Add to array
db.users.updateOne(
  { name: "Bob Smith" },
  { $push: { skills: "TypeScript" } }
)

// Remove from array
db.users.updateOne(
  { name: "Carol Johnson" },
  { $pull: { skills: "HTML" } }
)
```

### Delete

```javascript
// Delete single document
db.users.deleteOne({ name: "David Wilson" })

// Delete multiple documents
db.users.deleteMany({ age: { $lt: 25 } })

// Delete all documents (collection remains)
db.users.deleteMany({})
```

---

## 🔍 Query Operators

### Comparison Operators

```javascript
// Greater than
db.users.find({ age: { $gt: 25 } })

// Greater than or equal
db.users.find({ age: { $gte: 25 } })

// Less than
db.users.find({ age: { $lt: 30 } })

// Less than or equal
db.users.find({ age: { $lte: 30 } })

// Not equal
db.users.find({ age: { $ne: 25 } })

// In array
db.users.find({ age: { $in: [25, 28, 32] } })

// Not in array
db.users.find({ age: { $nin: [25, 28, 32] } })
```

### Logical Operators

```javascript
// AND (implicit)
db.users.find({ age: 25, skills: "JavaScript" })

// OR
db.users.find({
  $or: [
    { age: 25 },
    { skills: "React" }
  ]
})

// NOR
db.users.find({
  $nor: [
    { age: { $lt: 25 } },
    { skills: "Python" }
  ]
})
```

### Array Operators

```javascript
// Document has specific value in array
db.users.find({ skills: "JavaScript" })

// Document has all values in array
db.users.find({ skills: { $all: ["HTML", "CSS"] } })

// Array size
db.users.find({ skills: { $size: 3 } })
```

---

## 🛠️ Practice Exercise

### Create a Blog Database

Let's create a simple blog database to practice what we've learned:

```javascript
// Create and switch to blog database
use blogdb

// Create users collection
db.users.insertMany([
  {
    username: "johndoe",
    email: "john@example.com",
    profile: {
      firstName: "John",
      lastName: "Doe",
      bio: "Full-stack developer"
    },
    createdAt: new Date()
  },
  {
    username: "janedoe",
    email: "jane@example.com",
    profile: {
      firstName: "Jane",
      lastName: "Doe",
      bio: "UI/UX designer"
    },
    createdAt: new Date()
  }
])

// Create posts collection
db.posts.insertMany([
  {
    title: "Getting Started with MongoDB",
    content: "MongoDB is a powerful NoSQL database...",
    author: "johndoe",
    tags: ["mongodb", "database", "nosql"],
    published: true,
    createdAt: new Date()
  },
  {
    title: "React Best Practices",
    content: "When building React applications...",
    author: "janedoe",
    tags: ["react", "javascript", "frontend"],
    published: true,
    createdAt: new Date()
  }
])

// Create comments collection
db.comments.insertMany([
  {
    postId: ObjectId(), // This would reference actual post ID
    author: "janedoe",
    content: "Great article! Very helpful.",
    createdAt: new Date()
  }
])
```

### Practice Queries

```javascript
// Find all users
db.users.find().pretty()

// Find all published posts
db.posts.find({ published: true }).pretty()

// Find posts by johndoe
db.posts.find({ author: "johndoe" }).pretty()

// Find posts with 'react' tag
db.posts.find({ tags: "react" }).pretty()

// Update user bio
db.users.updateOne(
  { username: "johndoe" },
  { $set: { "profile.bio": "Senior full-stack developer" } }
)

// Add new tag to post
db.posts.updateOne(
  { title: "Getting Started with MongoDB" },
  { $push: { tags: "tutorial" } }
)
```

---

## 🎯 Key Takeaways

1. **MongoDB is a NoSQL database** that stores data in flexible JSON-like documents
2. **Collections contain documents**, similar to how tables contain rows in SQL
3. **No fixed schema** - documents in the same collection can have different structures
4. **CRUD operations** are straightforward with insert, find, update, and delete methods
5. **Query operators** provide powerful filtering capabilities
6. **mongosh** is the command-line interface for interacting with MongoDB

---

## ✅ Checklists

- [ ] **Install MongoDB** on your local machine
- [ ] **Start MongoDB service** and verify it's running
- [ ] **Open mongosh** and connect to your local MongoDB instance
- [ ] **Create a new database** using the `use` command
- [ ] **Create collections** and insert sample documents
- [ ] **Practice all CRUD operations** (Create, Read, Update, Delete)
- [ ] **Use different query operators** to filter data
- [ ] **Build the practice blog database** with users, posts, and comments
- [ ] **Experiment with nested documents** and arrays
- [ ] **Understand the difference** between SQL and NoSQL databases

---

## 🚀 Next Steps

Tomorrow we'll learn about **Node.js and Mongoose**, which will allow us to connect our JavaScript applications to MongoDB and work with data programmatically!

---

## 💡 Additional Resources

- [Official MongoDB Documentation](https://docs.mongodb.com/)
- [MongoDB University](https://university.mongodb.com/) - Free courses
- [MongoDB Cheat Sheet](https://mongodb.github.io/node-mongodb-native/4.1/)
- [mongosh Quick Reference](https://www.mongodb.com/docs/mongodb-shell/)
