# REST API Design & CRUD Operations

## What is REST?

REST (Representational State Transfer) is an architectural style for designing networked applications. It relies on a stateless, client-server communication protocol, typically HTTP.

### REST Principles

- **Stateless**: Each request contains all information needed
- **Client-Server**: Separation of concerns
- **Cacheable**: Responses can be cached
- **Uniform Interface**: Consistent way to interact with resources
- **Layered System**: Client doesn't need to know if connected directly to server

## HTTP Methods

| Method | Purpose | Idempotent |
|--------|---------|------------|
| GET | Retrieve resources | Yes |
| POST | Create new resource | No |
| PUT | Update entire resource | Yes |
| PATCH | Partial update | No |
| DELETE | Delete resource | Yes |

## RESTful Route Design

### Resource Naming Conventions

```
# Use nouns, not verbs
✅ /api/users
❌ /api/getUsers

# Use plural for collections
✅ /api/products
❌ /api/product

# Use lowercase
✅ /api/users
❌ /api/Users

# Use hyphens for multi-word resources
✅ /api/blog-posts
❌ /api/blogPosts
```

### Nested Resources

```
# Get all posts for a user
GET /api/users/:userId/posts

# Get a specific post for a user
GET /api/users/:userId/posts/:postId

# Get comments for a post
GET /api/posts/:postId/comments
```

## HTTP Status Codes

### Success Codes (2xx)

```javascript
// 200 OK - Successful GET, PUT, PATCH
res.status(200).json({ success: true, data: result });

// 201 Created - Successful POST
res.status(201).json({ success: true, data: createdResource });

// 204 No Content - Successful DELETE
res.status(204).send();
```

### Client Error Codes (4xx)

```javascript
// 400 Bad Request - Invalid input
res.status(400).json({ success: false, message: 'Invalid input' });

// 401 Unauthorized - Not authenticated
res.status(401).json({ success: false, message: 'Not authorized' });

// 403 Forbidden - Not permitted
res.status(403).json({ success: false, message: 'Forbidden' });

// 404 Not Found - Resource doesn't exist
res.status(404).json({ success: false, message: 'Resource not found' });

// 409 Conflict - Resource conflict (duplicate)
res.status(409).json({ success: false, message: 'Resource already exists' });
```

### Server Error Codes (5xx)

```javascript
// 500 Internal Server Error
res.status(500).json({ success: false, message: 'Server error' });

// 503 Service Unavailable
res.status(503).json({ success: false, message: 'Service unavailable' });
```

## Complete CRUD API Example

### Product Model

```javascript
// models/Product.js
const mongoose = require('mongoose');

const productSchema = new mongoose.Schema({
    name: {
        type: String,
        required: [true, 'Please add a product name'],
        trim: true,
        maxlength: [100, 'Name cannot exceed 100 characters']
    },
    description: {
        type: String,
        required: [true, 'Please add a description'],
        maxlength: [1000, 'Description cannot exceed 1000 characters']
    },
    price: {
        type: Number,
        required: [true, 'Please add a price'],
        min: [0, 'Price cannot be negative']
    },
    category: {
        type: String,
        required: [true, 'Please add a category'],
        enum: ['electronics', 'clothing', 'books', 'home', 'other']
    },
    stock: {
        type: Number,
        required: [true, 'Please add stock quantity'],
        min: [0, 'Stock cannot be negative'],
        default: 0
    },
    imageUrl: {
        type: String,
        default: ''
    },
    isActive: {
        type: Boolean,
        default: true
    }
}, {
    timestamps: true,
    toJSON: { virtuals: true },
    toObject: { virtuals: true }
});

// Index for text search
productSchema.index({ name: 'text', description: 'text' });

module.exports = mongoose.model('Product', productSchema);
```

### Product Controller

```javascript
// controllers/productController.js
const Product = require('../models/Product');

// @desc    Get all products
// @route   GET /api/products
// @access  Public
const getProducts = async (req, res, next) => {
    try {
        const { search, category, minPrice, maxPrice, sort, page = 1, limit = 10 } = req.query;
        
        // Build query
        let query = { isActive: true };
        
        if (search) {
            query.$text = { $search: search };
        }
        
        if (category) {
            query.category = category;
        }
        
        if (minPrice || maxPrice) {
            query.price = {};
            if (minPrice) query.price.$gte = Number(minPrice);
            if (maxPrice) query.price.$lte = Number(maxPrice);
        }
        
        // Count total
        const total = await Product.countDocuments(query);
        
        // Execute query with pagination and sorting
        let productsQuery = Product.find(query);
        
        if (sort) {
            productsQuery = productsQuery.sort(sort);
        }
        
        if (page && limit) {
            const skip = (page - 1) * limit;
            productsQuery = productsQuery.skip(skip).limit(Number(limit));
        }
        
        const products = await productsQuery;
        
        res.status(200).json({
            success: true,
            count: products.length,
            total,
            page: Number(page),
            pages: Math.ceil(total / limit),
            data: products
        });
    } catch (error) {
        next(error);
    }
};

// @desc    Get single product
// @route   GET /api/products/:id
// @access  Public
const getProduct = async (req, res, next) => {
    try {
        const product = await Product.findById(req.params.id);
        
        if (!product) {
            return res.status(404).json({
                success: false,
                message: 'Product not found'
            });
        }
        
        res.status(200).json({
            success: true,
            data: product
        });
    } catch (error) {
        next(error);
    }
};

// @desc    Create product
// @route   POST /api/products
// @access  Private/Admin
const createProduct = async (req, res, next) => {
    try {
        const product = await Product.create(req.body);
        
        res.status(201).json({
            success: true,
            data: product
        });
    } catch (error) {
        next(error);
    }
};

// @desc    Update product
// @route   PUT /api/products/:id
// @access  Private/Admin
const updateProduct = async (req, res, next) => {
    try {
        const product = await Product.findByIdAndUpdate(
            req.params.id,
            req.body,
            {
                new: true,
                runValidators: true
            }
        );
        
        if (!product) {
            return res.status(404).json({
                success: false,
                message: 'Product not found'
            });
        }
        
        res.status(200).json({
            success: true,
            data: product
        });
    } catch (error) {
        next(error);
    }
};

// @desc    Partial update product
// @route   PATCH /api/products/:id
// @access  Private/Admin
const patchProduct = async (req, res, next) => {
    try {
        const product = await Product.findByIdAndUpdate(
            req.params.id,
            { $set: req.body },
            {
                new: true,
                runValidators: true
            }
        );
        
        if (!product) {
            return res.status(404).json({
                success: false,
                message: 'Product not found'
            });
        }
        
        res.status(200).json({
            success: true,
            data: product
        });
    } catch (error) {
        next(error);
    }
};

// @desc    Delete product
// @route   DELETE /api/products/:id
// @access  Private/Admin
const deleteProduct = async (req, res, next) => {
    try {
        // Soft delete - just mark as inactive
        const product = await Product.findByIdAndUpdate(
            req.params.id,
            { isActive: false },
            { new: true }
        );
        
        // Or hard delete:
        // const product = await Product.findByIdAndDelete(req.params.id);
        
        if (!product) {
            return res.status(404).json({
                success: false,
                message: 'Product not found'
            });
        }
        
        res.status(200).json({
            success: true,
            message: 'Product deleted successfully'
        });
    } catch (error) {
        next(error);
    }
};

module.exports = {
    getProducts,
    getProduct,
    createProduct,
    updateProduct,
    patchProduct,
    deleteProduct
};
```

### Product Routes

```javascript
// routes/productRoutes.js
const express = require('express');
const router = express.Router();
const {
    getProducts,
    getProduct,
    createProduct,
    updateProduct,
    deleteProduct
} = require('../controllers/productController');

// Middleware (to be implemented)
// const { protect, authorize } = require('../middleware/auth');

router.route('/')
    .get(getProducts)
    .post(createProduct); // protect, authorize('admin')

router.route('/:id')
    .get(getProduct)
    .put(updateProduct) // protect, authorize('admin')
    .delete(deleteProduct); // protect, authorize('admin')

module.exports = router;
```

## Response Format Standards

### Success Response

```javascript
{
    "success": true,
    "data": { /* resource data */ },
    "message": "Operation completed successfully" // optional
}
```

### Error Response

```javascript
{
    "success": false,
    "error": "Error message",
    "code": "ERROR_CODE" // optional
}
```

### Paginated Response

```javascript
{
    "success": true,
    "data": [ /* array of resources */ ],
    "count": 10,
    "total": 100,
    "page": 1,
    "pages": 10
}
```

## Key Takeaways

- Use RESTful conventions for route naming
- Use appropriate HTTP methods for operations
- Return proper HTTP status codes
- Use consistent response formats
- Implement pagination for large collections
- Use query parameters for filtering, sorting, and searching
- Prefer soft deletes over hard deletes for data recovery
- Validate input data before processing
- Use plural nouns for resource names
- Keep URLs lowercase and use hyphens for multi-word resources