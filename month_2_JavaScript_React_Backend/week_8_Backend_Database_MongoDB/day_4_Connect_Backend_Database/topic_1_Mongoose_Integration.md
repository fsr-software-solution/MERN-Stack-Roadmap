# Mongoose Integration: Connecting Node.js to MongoDB

## What is Mongoose?

Mongoose is an Object Data Modeling (ODM) library for MongoDB and Node.js. It provides a schema-based solution to model your application data and includes built-in type casting, validation, query building, and business logic hooks.

### Why Use Mongoose?

- **Schema validation**: Define and enforce data structure
- **Type casting**: Automatic conversion of data types
- **Query building**: Chainable query syntax
- **Middleware**: Pre/post hooks for operations
- **Relationships**: Easy population of related documents

## Installation

```bash
# Install Mongoose
npm install mongoose

# Also install dotenv for environment variables
npm install dotenv
```

## Basic Connection

```javascript
// server.js
const express = require('express');
const mongoose = require('mongoose');
require('dotenv').config();

const app = express();
const PORT = process.env.PORT || 3000;

// Middleware
app.use(express.json());

// Connect to MongoDB
mongoose.connect(process.env.MONGODB_URI || 'mongodb://localhost:27017/myapp', {
    useNewUrlParser: true,
    useUnifiedTopology: true
})
.then(() => console.log('MongoDB connected'))
.catch(err => console.error('MongoDB connection error:', err));

// Basic route
app.get('/', (req, res) => {
    res.send('API is running!');
});

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

### Environment Variables (.env)

```env
# .env file
MONGODB_URI=mongodb://localhost:27017/myapp
# Or for MongoDB Atlas:
# MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/myapp?retryWrites=true&w=majority

PORT=3000
NODE_ENV=development
```

## Creating Schemas and Models

### Basic Schema

```javascript
// models/User.js
const mongoose = require('mongoose');

// Define schema
const userSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true,
        trim: true
    },
    email: {
        type: String,
        required: true,
        unique: true,
        lowercase: true,
        trim: true
    },
    age: {
        type: Number,
        min: 0,
        max: 120
    },
    password: {
        type: String,
        required: true,
        minlength: 6
    },
    isActive: {
        type: Boolean,
        default: true
    },
    createdAt: {
        type: Date,
        default: Date.now
    }
}, {
    timestamps: true // Adds createdAt and updatedAt automatically
});

// Create and export model
const User = mongoose.model('User', userSchema);

module.exports = User;
```

### Using the Model

```javascript
// In your routes or controllers
const User = require('./models/User');

// Create a new user
const newUser = new User({
    name: 'John Doe',
    email: 'john@example.com',
    age: 30,
    password: 'password123'
});

await newUser.save();
console.log(newUser);

// Find all users
const users = await User.find();

// Find by ID
const user = await User.findById('507f1f77bcf86cd799439011');

// Find by email
const userByEmail = await User.findOne({ email: 'john@example.com' });

// Update user
user.age = 31;
await user.save();

// Delete user
await User.findByIdAndDelete(user._id);
```

## CRUD Operations with Mongoose

### Create

```javascript
// Create one document
const user = await User.create({
    name: 'Jane Doe',
    email: 'jane@example.com',
    password: 'securepass'
});

// Create multiple documents
const users = await User.insertMany([
    { name: 'Alice', email: 'alice@example.com', password: 'pass1' },
    { name: 'Bob', email: 'bob@example.com', password: 'pass2' }
]);
```

### Read

```javascript
// Find all documents
const users = await User.find();

// Find with filter
const activeUsers = await User.find({ isActive: true });

// Find one document
const user = await User.findOne({ email: 'test@example.com' });

// Find by ID
const user = await User.findById(userId);

// Select specific fields
const users = await User.find().select('name email -_id');

// Sort results
const users = await User.find().sort({ name: 1 }); // 1 = ascending, -1 = descending

// Limit and skip (pagination)
const users = await User.find().skip(0).limit(10);

// Count documents
const count = await User.countDocuments({ isActive: true });
```

### Update

```javascript
// Find and update
const user = await User.findByIdAndUpdate(
    userId,
    { name: 'New Name', age: 25 },
    { new: true, runValidators: true }
);

// Update one document
const result = await User.updateOne(
    { email: 'old@example.com' },
    { $set: { email: 'new@example.com' } }
);

// Update many documents
const result = await User.updateMany(
    { isActive: false },
    { $set: { isActive: true } }
);

// Find one and update
const user = await User.findOneAndUpdate(
    { email: 'test@example.com' },
    { $set: { age: 30 } },
    { new: true }
);
```

### Delete

```javascript
// Find and delete
const user = await User.findByIdAndDelete(userId);

// Delete one document
const result = await User.deleteOne({ email: 'test@example.com' });

// Delete many documents
const result = await User.deleteMany({ isActive: false });
```

## Validation

Mongoose provides built-in and custom validation:

```javascript
const userSchema = new mongoose.Schema({
    name: {
        type: String,
        required: [true, 'Name is required'],
        minlength: [2, 'Name must be at least 2 characters'],
        maxlength: [50, 'Name cannot exceed 50 characters'],
        trim: true
    },
    email: {
        type: String,
        required: [true, 'Email is required'],
        unique: true,
        lowercase: true,
        trim: true,
        match: [/^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,3})+$/, 'Please enter a valid email']
    },
    password: {
        type: String,
        required: [true, 'Password is required'],
        minlength: [6, 'Password must be at least 6 characters']
    },
    age: {
        type: Number,
        min: [0, 'Age cannot be negative'],
        max: [120, 'Age cannot exceed 120']
    },
    phone: {
        type: String,
        validate: {
            validator: function(v) {
                return /^\d{10}$/.test(v);
            },
            message: props => `${props.value} is not a valid phone number!`
        }
    }
});
```

## Middleware (Hooks)

```javascript
// Pre-save hook (runs before saving)
userSchema.pre('save', function(next) {
    console.log('About to save user:', this.name);
    
    // Hash password before saving
    if (this.isModified('password')) {
        this.password = bcrypt.hashSync(this.password, 10);
    }
    
    next();
});

// Post-save hook (runs after saving)
userSchema.post('save', function(doc) {
    console.log('User saved successfully:', doc.name);
});

// Pre-remove hook
userSchema.pre('remove', function(next) {
    console.log('About to remove user:', this.name);
    next();
});
```

## Complete Example: User API with Mongoose

```javascript
// server.js
const express = require('express');
const mongoose = require('mongoose');
require('dotenv').config();

const app = express();
const PORT = process.env.PORT || 3000;

// Middleware
app.use(express.json());

// Connect to MongoDB
mongoose.connect(process.env.MONGODB_URI, {
    useNewUrlParser: true,
    useUnifiedTopology: true
})
.then(() => console.log('MongoDB connected'))
.catch(err => console.error('MongoDB connection error:', err));

// User Schema
const userSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true,
        trim: true
    },
    email: {
        type: String,
        required: true,
        unique: true,
        lowercase: true,
        trim: true
    },
    age: {
        type: Number,
        min: 0,
        max: 120
    },
    isActive: {
        type: Boolean,
        default: true
    }
}, {
    timestamps: true
});

const User = mongoose.model('User', userSchema);

// Routes

// GET all users
app.get('/api/users', async (req, res) => {
    try {
        const users = await User.find();
        res.json(users);
    } catch (error) {
        res.status(500).json({ error: error.message });
    }
});

// GET single user
app.get('/api/users/:id', async (req, res) => {
    try {
        const user = await User.findById(req.params.id);
        if (!user) {
            return res.status(404).json({ error: 'User not found' });
        }
        res.json(user);
    } catch (error) {
        res.status(500).json({ error: error.message });
    }
});

// POST create user
app.post('/api/users', async (req, res) => {
    try {
        const { name, email, age } = req.body;
        
        const user = new User({ name, email, age });
        await user.save();
        
        res.status(201).json(user);
    } catch (error) {
        res.status(400).json({ error: error.message });
    }
});

// PUT update user
app.put('/api/users/:id', async (req, res) => {
    try {
        const { name, email, age, isActive } = req.body;
        
        const user = await User.findByIdAndUpdate(
            req.params.id,
            { name, email, age, isActive },
            { new: true, runValidators: true }
        );
        
        if (!user) {
            return res.status(404).json({ error: 'User not found' });
        }
        
        res.json(user);
    } catch (error) {
        res.status(400).json({ error: error.message });
    }
});

// DELETE user
app.delete('/api/users/:id', async (req, res) => {
    try {
        const user = await User.findByIdAndDelete(req.params.id);
        
        if (!user) {
            return res.status(404).json({ error: 'User not found' });
        }
        
        res.json({ message: 'User deleted successfully' });
    } catch (error) {
        res.status(500).json({ error: error.message });
    }
});

// Error handling middleware
app.use((err, req, res, next) => {
    console.error(err.stack);
    res.status(500).json({ error: 'Something went wrong!' });
});

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

## Key Takeaways

- Mongoose is an ODM for MongoDB and Node.js
- Schemas define the structure of your documents
- Models are created from schemas and used for CRUD operations
- Always use environment variables for sensitive data
- Validation ensures data integrity
- Middleware (hooks) allows you to execute code before/after operations
- Use `async/await` for cleaner asynchronous code
- Always handle errors properly
- Use `new: true` in update operations to return the updated document
- Use `runValidators: true` to validate on updates