# MongoDB Basics

## What is MongoDB?

MongoDB is a NoSQL database that stores data in flexible, JSON-like documents called BSON (Binary JSON). Unlike relational databases that use tables and rows, MongoDB uses collections and documents.

### Key Concepts

- **Document**: A set of key-value pairs (similar to JSON objects)
- **Collection**: A group of documents (similar to a table in SQL)
- **Database**: A container for collections
- **_id**: A unique identifier for each document

### SQL vs MongoDB

| SQL | MongoDB |
|-----|---------|
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |
| Primary Key | _id (auto-generated) |
| JOIN | $lookup (or embed documents) |

## MongoDB Data Structure

### Document Example

```json
{
    "_id": ObjectId("507f1f77bcf86cd799439011"),
    "name": "John Doe",
    "email": "john@example.com",
    "age": 30,
    "address": {
        "street": "123 Main St",
        "city": "New York",
        "state": "NY",
        "zip": "10001"
    },
    "hobbies": ["reading", "coding", "gaming"],
    "createdAt": ISODate("2024-01-15T10:30:00Z")
}
```

### Collection Example

```
users (collection)
├── { _id: 1, name: "Alice", email: "alice@example.com" }
├── { _id: 2, name: "Bob", email: "bob@example.com" }
└── { _id: 3, name: "Charlie", email: "charlie@example.com" }
```

## Setting Up MongoDB

### Option 1: MongoDB Atlas (Cloud - Recommended)

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a free account
3. Create a new cluster (free tier available)
4. Get your connection string

### Option 2: Local Installation

```bash
# macOS (using Homebrew)
brew install mongodb-community

# Ubuntu
sudo apt-get install mongodb

# Windows
# Download from mongodb.com and run installer
```

### Starting MongoDB Locally

```bash
# Start MongoDB service
sudo systemctl start mongod

# Or run directly
mongod --dbpath /data/db
```

## MongoDB Shell (mongosh)

The MongoDB shell is an interactive JavaScript interface to MongoDB.

### Connecting to MongoDB

```bash
# Local connection
mongosh

# Remote connection (Atlas)
mongosh "mongodb+srv://username:password@cluster.mongodb.net/mydb"
```

### Basic Commands

```javascript
// Show all databases
show dbs

// Use a database
use mydb

// Show collections in current database
show collections

// Create/switch to a collection
db.users

// Insert a document
db.users.insertOne({
    name: "Alice",
    email: "alice@example.com",
    age: 25
});

// Insert multiple documents
db.users.insertMany([
    { name: "Bob", email: "bob@example.com", age: 30 },
    { name: "Charlie", email: "charlie@example.com", age: 35 }
]);

// Find all documents
db.users.find()

// Find with filter
db.users.find({ age: { $gt: 25 } })

// Find one document
db.users.findOne({ name: "Alice" })

// Update a document
db.users.updateOne(
    { name: "Alice" },
    { $set: { age: 26 } }
)

// Delete a document
db.users.deleteOne({ name: "Bob" })

// Count documents
db.users.countDocuments()

// Drop a collection
db.users.drop()

// Drop a database
db.dropDatabase()
```

## CRUD Operations

### Create (Insert)

```javascript
// Insert one document
db.products.insertOne({
    name: "Laptop",
    price: 999.99,
    category: "electronics",
    inStock: true,
    tags: ["computer", "portable"]
});

// Insert many documents
db.products.insertMany([
    { name: "Phone", price: 699.99, category: "electronics" },
    { name: "Headphones", price: 199.99, category: "electronics" },
    { name: "Book", price: 29.99, category: "education" }
]);
```

### Read (Find)

```javascript
// Find all documents
db.products.find()

// Find with equality
db.products.find({ category: "electronics" })

// Find with comparison operators
db.products.find({ price: { $gt: 100 } })  // Greater than
db.products.find({ price: { $lt: 500 } })  // Less than
db.products.find({ price: { $gte: 100 } }) // Greater than or equal
db.products.find({ price: { $lte: 500 } }) // Less than or equal

// Find with $in operator
db.products.find({ category: { $in: ["electronics", "education"] } })

// Find with $and operator
db.products.find({
    $and: [
        { price: { $gt: 50 } },
        { price: { $lt: 1000 } }
    ]
})

// Find with $or operator
db.products.find({
    $or: [
        { category: "electronics" },
        { price: { $lt: 50 } }
    ]
})

// Projection (select specific fields)
db.products.find(
    { category: "electronics" },
    { name: 1, price: 1, _id: 0 }  // Include name and price, exclude _id
)

// Sort results
db.products.find().sort({ price: -1 })  // -1 = descending, 1 = ascending

// Limit results
db.products.find().limit(5)

// Skip results (for pagination)
db.products.find().skip(10).limit(5)
```

### Update

```javascript
// Update one document
db.products.updateOne(
    { name: "Laptop" },
    { $set: { price: 899.99 } }
);

// Update many documents
db.products.updateMany(
    { category: "electronics" },
    { $set: { inStock: true } }
);

// Update operators
// $set - Set field value
db.products.updateOne({ name: "Laptop" }, { $set: { price: 899.99 } });

// $unset - Remove field
db.products.updateOne({ name: "Laptop" }, { $unset: { inStock: "" } });

// $inc - Increment numeric field
db.products.updateOne({ name: "Laptop" }, { $inc: { price: 100 } });

// $push - Add to array
db.products.updateOne({ name: "Laptop" }, { $push: { tags: "gaming" } });

// $pull - Remove from array
db.products.updateOne({ name: "Laptop" }, { $pull: { tags: "gaming" } });

// $addToSet - Add to array (no duplicates)
db.products.updateOne({ name: "Laptop" }, { $addToSet: { tags: "portable" } });

// Replace entire document
db.products.replaceOne(
    { name: "Laptop" },
    { name: "Gaming Laptop", price: 1299.99, category: "electronics" }
);
```

### Delete

```javascript
// Delete one document
db.products.deleteOne({ name: "Laptop" });

// Delete many documents
db.products.deleteMany({ category: "electronics" });

// Delete all documents in a collection
db.products.deleteMany({});
```

## Indexes

Indexes support the efficient execution of queries in MongoDB.

```javascript
// Create an index
db.products.createIndex({ name: 1 })

// Create compound index
db.products.createIndex({ category: 1, price: -1 })

// Create unique index
db.users.createIndex({ email: 1 }, { unique: true })

// List indexes
db.products.getIndexes()

// Drop an index
db.products.dropIndex("name_1")
```

## Aggregation Pipeline

The aggregation pipeline processes documents and returns computed results.

```javascript
db.orders.aggregate([
    // Stage 1: Match
    { $match: { status: "completed" } },
    
    // Stage 2: Group
    {
        $group: {
            _id: "$customerId",
            totalOrders: { $sum: 1 },
            totalAmount: { $sum: "$amount" }
        }
    },
    
    // Stage 3: Sort
    { $sort: { totalAmount: -1 } },
    
    // Stage 4: Limit
    { $limit: 10 }
]);
```

### Common Aggregation Stages

```javascript
// $match - Filter documents
{ $match: { field: value } }

// $group - Group documents
{ $group: { _id: "$field", count: { $sum: 1 } } }

// $sort - Sort documents
{ $sort: { field: 1 } }

// $project - Reshape documents
{ $project: { field1: 1, field2: 0 } }

// $limit - Limit documents
{ $limit: 10 }

// $skip - Skip documents
{ $skip: 10 }

// $unwind - Deconstruct array
{ $unwind: "$arrayField" }

// $lookup - Join collections
{ $lookup: { from: "otherCollection", localField: "field", foreignField: "field", as: "joined" } }
```

## Key Takeaways

- MongoDB is a NoSQL document database
- Data is stored in BSON (binary JSON) format
- Collections contain documents (like tables contain rows)
- Each document has a unique `_id` field
- Use `mongosh` for interactive database operations
- CRUD operations: insert, find, update, delete
- Query operators: `$gt`, `$lt`, `$in`, `$or`, `$and`
- Update operators: `$set`, `$unset`, `$inc`, `$push`, `$pull`
- Indexes improve query performance
- Aggregation pipeline for complex data processing
- MongoDB Atlas provides free cloud hosting