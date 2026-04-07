# E-Commerce App: Backend Implementation

## Overview

This guide walks you through building a complete backend API for the E-Commerce application, including authentication, product management, shopping cart, and order processing.

## Project Structure

```
ecommerce-backend/
├── src/
│   ├── config/
│   │   └── database.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── productController.js
│   │   ├── categoryController.js
│   │   ├── cartController.js
│   │   └── orderController.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Product.js
│   │   ├── Category.js
│   │   ├── Cart.js
│   │   └── Order.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── productRoutes.js
│   │   ├── categoryRoutes.js
│   │   ├── cartRoutes.js
│   │   └── orderRoutes.js
│   ├── middleware/
│   │   ├── auth.js
│   │   ├── error.js
│   │   └── admin.js
│   └── app.js
├── .env
├── package.json
└── server.js
```

## Package.json

```json
{
    "name": "ecommerce-api",
    "version": "1.0.0",
    "main": "server.js",
    "scripts": {
        "start": "node server.js",
        "dev": "nodemon server.js"
    },
    "dependencies": {
        "express": "^4.18.0",
        "mongoose": "^7.0.0",
        "dotenv": "^16.0.0",
        "bcryptjs": "^2.4.3",
        "jsonwebtoken": "^9.0.0",
        "cors": "^2.8.5",
        "helmet": "^7.0.0",
        "express-rate-limit": "^6.0.0",
        "express-validator": "^7.0.0",
        "multer": "^1.4.5-lts.1",
        "stripe": "^12.0.0"
    },
    "devDependencies": {
        "nodemon": "^3.0.0"
    }
}
```

## Environment Variables

```env
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/ecommerce-app
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRES_IN=30d
ALLOWED_ORIGINS=http://localhost:3000
STRIPE_SECRET_KEY=your_stripe_secret_key
```

## Models

### User Model (src/models/User.js)

```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');

const UserSchema = new mongoose.Schema({
    name: {
        type: String,
        required: [true, 'Please add a name'],
        trim: true
    },
    email: {
        type: String,
        required: [true, 'Please add an email'],
        unique: true,
        lowercase: true
    },
    password: {
        type: String,
        required: [true, 'Please add a password'],
        minlength: 6,
        select: false
    },
    address: {
        street: String,
        city: String,
        state: String,
        zipCode: String,
        country: String
    },
    phone: String,
    role: {
        type: String,
        enum: ['customer', 'admin'],
        default: 'customer'
    },
    createdAt: {
        type: Date,
        default: Date.now
    }
});

// Hash password
UserSchema.pre('save', async function(next) {
    if (!this.isModified('password')) return next();
    const salt = await bcrypt.genSalt(10);
    this.password = await bcrypt.hash(this.password, salt);
});

// Match password
UserSchema.methods.matchPassword = async function(enteredPassword) {
    return await bcrypt.compare(enteredPassword, this.password);
};

// Generate JWT
UserSchema.methods.getSignedJwtToken = function() {
    return jwt.sign({ id: this._id }, process.env.JWT_SECRET, {
        expiresIn: process.env.JWT_EXPIRES_IN
    });
};

module.exports = mongoose.model('User', UserSchema);
```

### Category Model (src/models/Category.js)

```javascript
const mongoose = require('mongoose');

const CategorySchema = new mongoose.Schema({
    name: {
        type: String,
        required: [true, 'Please add a category name'],
        unique: true,
        trim: true
    },
    description: String,
    parentCategory: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'Category',
        default: null
    },
    createdAt: {
        type: Date,
        default: Date.now
    }
});

module.exports = mongoose.model('Category', CategorySchema);
```

### Product Model (src/models/Product.js)

```javascript
const mongoose = require('mongoose');

const ProductSchema = new mongoose.Schema({
    name: {
        type: String,
        required: [true, 'Please add a product name'],
        trim: true
    },
    description: {
        type: String,
        required: [true, 'Please add a description']
    },
    price: {
        type: Number,
        required: [true, 'Please add a price'],
        min: 0
    },
    category: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'Category',
        required: true
    },
    images: [{
        type: String
    }],
    stock: {
        type: Number,
        required: true,
        default: 0,
        min: 0
    },
    rating: {
        type: Number,
        default: 0,
        min: 0,
        max: 5
    },
    numReviews: {
        type: Number,
        default: 0
    },
    brand: String,
    createdAt: {
        type: Date,
        default: Date.now
    }
});

module.exports = mongoose.model('Product', ProductSchema);
```

### Cart Model (src/models/Cart.js)

```javascript
const mongoose = require('mongoose');

const CartSchema = new mongoose.Schema({
    user: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User',
        required: true,
        unique: true
    },
    items: [{
        product: {
            type: mongoose.Schema.Types.ObjectId,
            ref: 'Product',
            required: true
        },
        quantity: {
            type: Number,
            required: true,
            min: 1
        },
        price: {
            type: Number,
            required: true
        }
    }],
    updatedAt: {
        type: Date,
        default: Date.now
    }
});

// Calculate cart total
CartSchema.virtual('total').get(function() {
    return this.items.reduce((total, item) => total + (item.price * item.quantity), 0);
});

CartSchema.pre('save', function(next) {
    this.updatedAt = Date.now();
    next();
});

module.exports = mongoose.model('Cart', CartSchema);
```

### Order Model (src/models/Order.js)

```javascript
const mongoose = require('mongoose');

const OrderSchema = new mongoose.Schema({
    user: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User',
        required: true
    },
    items: [{
        product: {
            type: mongoose.Schema.Types.ObjectId,
            ref: 'Product',
            required: true
        },
        quantity: {
            type: Number,
            required: true
        },
        price: {
            type: Number,
            required: true
        }
    }],
    totalAmount: {
        type: Number,
        required: true
    },
    shippingAddress: {
        street: String,
        city: String,
        state: String,
        zipCode: String,
        country: String
    },
    paymentMethod: {
        type: String,
        default: 'card'
    },
    paymentStatus: {
        type: String,
        enum: ['pending', 'completed', 'failed'],
        default: 'pending'
    },
    orderStatus: {
        type: String,
        enum: ['pending', 'processing', 'shipped', 'delivered', 'cancelled'],
        default: 'pending'
    },
    createdAt: {
        type: Date,
        default: Date.now
    }
});

module.exports = mongoose.model('Order', OrderSchema);
```

## Controllers

### Auth Controller (src/controllers/authController.js)

```javascript
const User = require('../models/User');
const ErrorResponse = require('../middleware/error');

// @desc    Register a new user
// @route   POST /api/auth/register
// @access  Public
exports.register = async (req, res, next) => {
    const { name, email, password } = req.body;
    
    try {
        const user = await User.create({ name, email, password });
        sendTokenResponse(user, 201, res);
    } catch (err) {
        next(err);
    }
};

// @desc    Login user
// @route   POST /api/auth/login
// @access  Public
exports.login = async (req, res, next) => {
    const { email, password } = req.body;
    
    if (!email || !password) {
        return next(new ErrorResponse('Please provide email and password', 400));
    }
    
    try {
        const user = await User.findOne({ email }).select('+password');
        
        if (!user) {
            return next(new ErrorResponse('Invalid credentials', 401));
        }
        
        const isMatch = await user.matchPassword(password);
        
        if (!isMatch) {
            return next(new ErrorResponse('Invalid credentials', 401));
        }
        
        sendTokenResponse(user, 200, res);
    } catch (err) {
        next(err);
    }
};

// @desc    Get current logged in user
// @route   GET /api/auth/me
// @access  Private
exports.getMe = async (req, res, next) => {
    try {
        const user = await User.findById(req.user.id);
        res.status(200).json({ success: true, data: user });
    } catch (err) {
        next(err);
    }
};

const sendTokenResponse = (user, statusCode, res) => {
    const token = user.getSignedJwtToken();
    res.status(statusCode).json({ success: true, token, user });
};
```

### Product Controller (src/controllers/productController.js)

```javascript
const Product = require('../models/Product');
const ErrorResponse = require('../middleware/error');

// @desc    Get all products with filtering, sorting, and pagination
// @route   GET /api/products
// @access  Public
exports.getProducts = async (req, res, next) => {
    try {
        const page = parseInt(req.query.page, 10) || 1;
        const limit = parseInt(req.query.limit, 10) || 12;
        const skip = (page - 1) * limit;

        // Build query
        let query = {};

        if (req.query.category) {
            query.category = req.query.category;
        }
        if (req.query.search) {
            query.$text = { $search: req.query.search };
        }
        if (req.query.minPrice || req.query.maxPrice) {
            query.price = {};
            if (req.query.minPrice) query.price.$gte = req.query.minPrice;
            if (req.query.maxPrice) query.price.$lte = req.query.maxPrice;
        }

        // Sort
        let sort = { createdAt: -1 };
        if (req.query.sort) {
            const sortBy = req.query.sort.split(':');
            sort = { [sortBy[0]]: sortBy[1] };
        }

        const products = await Product.find(query)
            .populate('category', 'name')
            .sort(sort)
            .skip(skip)
            .limit(limit);

        const total = await Product.countDocuments(query);

        res.status(200).json({
            success: true,
            count: products.length,
            total,
            page,
            pages: Math.ceil(total / limit),
            data: products
        });
    } catch (err) {
        next(err);
    }
};

// @desc    Get single product
// @route   GET /api/products/:id
// @access  Public
exports.getProduct = async (req, res, next) => {
    try {
        const product = await Product.findById(req.params.id)
            .populate('category', 'name');
        
        if (!product) {
            return next(new ErrorResponse('Product not found', 404));
        }
        
        res.status(200).json({ success: true, data: product });
    } catch (err) {
        next(err);
    }
};

// @desc    Create new product
// @route   POST /api/products
// @access  Private/Admin
exports.createProduct = async (req, res, next) => {
    try {
        const product = await Product.create(req.body);
        res.status(201).json({ success: true, data: product });
    } catch (err) {
        next(err);
    }
};

// @desc    Update product
// @route   PUT /api/products/:id
// @access  Private/Admin
exports.updateProduct = async (req, res, next) => {
    try {
        const product = await Product.findByIdAndUpdate(
            req.params.id,
            req.body,
            { new: true, runValidators: true }
        );
        
        if (!product) {
            return next(new ErrorResponse('Product not found', 404));
        }
        
        res.status(200).json({ success: true, data: product });
    } catch (err) {
        next(err);
    }
};

// @desc    Delete product
// @route   DELETE /api/products/:id
// @access  Private/Admin
exports.deleteProduct = async (req, res, next) => {
    try {
        const product = await Product.findById(req.params.id);
        
        if (!product) {
            return next(new ErrorResponse('Product not found', 404));
        }
        
        await product.deleteOne();
        res.status(200).json({ success: true, data: {} });
    } catch (err) {
        next(err);
    }
};
```

### Cart Controller (src/controllers/cartController.js)

```javascript
const Cart = require('../models/Cart');
const Product = require('../models/Product');
const ErrorResponse = require('../middleware/error');

// @desc    Get user's cart
// @route   GET /api/cart
// @access  Private
exports.getCart = async (req, res, next) => {
    try {
        let cart = await Cart.findOne({ user: req.user.id })
            .populate('items.product', 'name price images');
        
        if (!cart) {
            cart = await Cart.create({ user: req.user.id, items: [] });
        }
        
        res.status(200).json({ success: true, data: cart });
    } catch (err) {
        next(err);
    }
};

// @desc    Add item to cart
// @route   POST /api/cart/items
// @access  Private
exports.addToCart = async (req, res, next) => {
    try {
        const { productId, quantity = 1 } = req.body;
        
        const product = await Product.findById(productId);
        if (!product) {
            return next(new ErrorResponse('Product not found', 404));
        }
        
        if (product.stock < quantity) {
            return next(new ErrorResponse('Not enough stock', 400));
        }
        
        let cart = await Cart.findOne({ user: req.user.id });
        
        if (!cart) {
            cart = await Cart.create({ user: req.user.id, items: [] });
        }
        
        const existingItem = cart.items.find(
            item => item.product.toString() === productId
        );
        
        if (existingItem) {
            existingItem.quantity += quantity;
        } else {
            cart.items.push({
                product: productId,
                quantity,
                price: product.price
            });
        }
        
        await cart.save();
        
        cart = await Cart.findById(cart._id).populate('items.product', 'name price images');
        res.status(200).json({ success: true, data: cart });
    } catch (err) {
        next(err);
    }
};

// @desc    Update cart item quantity
// @route   PUT /api/cart/items/:productId
// @access  Private
exports.updateCartItem = async (req, res, next) => {
    try {
        const { quantity } = req.body;
        const { productId } = req.params;
        
        let cart = await Cart.findOne({ user: req.user.id });
        
        if (!cart) {
            return next(new ErrorResponse('Cart not found', 404));
        }
        
        const itemIndex = cart.items.findIndex(
            item => item.product.toString() === productId
        );
        
        if (itemIndex === -1) {
            return next(new ErrorResponse('Item not found in cart', 404));
        }
        
        if (quantity <= 0) {
            cart.items.splice(itemIndex, 1);
        } else {
            cart.items[itemIndex].quantity = quantity;
        }
        
        await cart.save();
        
        cart = await Cart.findById(cart._id).populate('items.product', 'name price images');
        res.status(200).json({ success: true, data: cart });
    } catch (err) {
        next(err);
    }
};

// @desc    Remove item from cart
// @route   DELETE /api/cart/items/:productId
// @access  Private
exports.removeFromCart = async (req, res, next) => {
    try {
        const { productId } = req.params;
        
        let cart = await Cart.findOne({ user: req.user.id });
        
        if (!cart) {
            return next(new ErrorResponse('Cart not found', 404));
        }
        
        cart.items = cart.items.filter(
            item => item.product.toString() !== productId
        );
        
        await cart.save();
        
        cart = await Cart.findById(cart._id).populate('items.product', 'name price images');
        res.status(200).json({ success: true, data: cart });
    } catch (err) {
        next(err);
    }
};
```

### Order Controller (src/controllers/orderController.js)

```javascript
const Order = require('../models/Order');
const Cart = require('../models/Cart');
const Product = require('../models/Product');
const ErrorResponse = require('../middleware/error');

// @desc    Get user's orders
// @route   GET /api/orders
// @access  Private
exports.getOrders = async (req, res, next) => {
    try {
        const orders = await Order.find({ user: req.user.id })
            .sort({ createdAt: -1 })
            .populate('items.product', 'name images');
        
        res.status(200).json({ success: true, count: orders.length, data: orders });
    } catch (err) {
        next(err);
    }
};

// @desc    Get single order
// @route   GET /api/orders/:id
// @access  Private
exports.getOrder = async (req, res, next) => {
    try {
        const order = await Order.findById(req.params.id)
            .populate('items.product', 'name images');
        
        if (!order) {
            return next(new ErrorResponse('Order not found', 404));
        }
        
        // Check if user owns the order
        if (order.user.toString() !== req.user.id && req.user.role !== 'admin') {
            return next(new ErrorResponse('Not authorized', 403));
        }
        
        res.status(200).json({ success: true, data: order });
    } catch (err) {
        next(err);
    }
};

// @desc    Create new order
// @route   POST /api/orders
// @access  Private
exports.createOrder = async (req, res, next) => {
    try {
        const cart = await Cart.findOne({ user: req.user.id })
            .populate('items.product');
        
        if (!cart || cart.items.length === 0) {
            return next(new ErrorResponse('Cart is empty', 400));
        }
        
        // Check stock for all items
        for (const item of cart.items) {
            if (item.product.stock < item.quantity) {
                return next(new ErrorResponse(`Not enough stock for ${item.product.name}`, 400));
            }
        }
        
        // Calculate total
        const totalAmount = cart.items.reduce(
            (total, item) => total + (item.product.price * item.quantity), 0
        );
        
        // Create order
        const order = await Order.create({
            user: req.user.id,
            items: cart.items.map(item => ({
                product: item.product._id,
                quantity: item.quantity,
                price: item.product.price
            })),
            totalAmount,
            shippingAddress: req.user.address,
            paymentStatus: 'completed', // Assuming payment is done
            orderStatus: 'processing'
        });
        
        // Update product stock
        for (const item of cart.items) {
            await Product.findByIdAndUpdate(
                item.product._id,
                { $inc: { stock: -item.quantity } }
            );
        }
        
        // Clear cart
        cart.items = [];
        await cart.save();
        
        res.status(201).json({ success: true, data: order });
    } catch (err) {
        next(err);
    }
};

// @desc    Update order status
// @route   PUT /api/orders/:id/status
// @access  Private/Admin
exports.updateOrderStatus = async (req, res, next) => {
    try {
        const { status } = req.body;
        
        const order = await Order.findByIdAndUpdate(
            req.params.id,
            { orderStatus: status },
            { new: true }
        );
        
        if (!order) {
            return next(new ErrorResponse('Order not found', 404));
        }
        
        res.status(200).json({ success: true, data: order });
    } catch (err) {
        next(err);
    }
};
```

## Middleware

### Auth Middleware (src/middleware/auth.js)

```javascript
const jwt = require('jsonwebtoken');
const User = require('../models/User');
const ErrorResponse = require('./error');

exports.protect = async (req, res, next) => {
    let token;
    
    if (req.headers.authorization && req.headers.authorization.startsWith('Bearer')) {
        token = req.headers.authorization.split(' ')[1];
    }
    
    if (!token) {
        return next(new ErrorResponse('Not authorized to access this route', 401));
    }
    
    try {
        const decoded = jwt.verify(token, process.env.JWT_SECRET);
        req.user = await User.findById(decoded.id);
        next();
    } catch (err) {
        return next(new ErrorResponse('Not authorized to access this route', 401));
    }
};
```

### Admin Middleware (src/middleware/admin.js)

```javascript
const ErrorResponse = require('./error');

exports.admin = (req, res, next) => {
    if (req.user && req.user.role === 'admin') {
        next();
    } else {
        next(new ErrorResponse('Not authorized as admin', 403));
    }
};
```

### Error Middleware (src/middleware/error.js)

```javascript
class ErrorResponse extends Error {
    constructor(message, statusCode) {
        super(message);
        this.statusCode = statusCode;
    }
}

const errorHandler = (err, req, res, next) => {
    let error = { ...err };
    error.message = err.message;
    
    console.error(err);
    
    if (err.name === 'CastError') {
        const message = 'Resource not found';
        error = new ErrorResponse(message, 404);
    }
    
    if (err.code === 11000) {
        const message = 'Duplicate field value entered';
        error = new ErrorResponse(message, 400);
    }
    
    if (err.name === 'ValidationError') {
        const message = Object.values(err.errors).map(val => val.message);
        error = new ErrorResponse(message, 400);
    }
    
    res.status(error.statusCode || 500).json({
        success: false,
        error: error.message || 'Server Error'
    });
};

module.exports = ErrorResponse;
module.exports.default = errorHandler;
```

## Routes

### Product Routes (src/routes/productRoutes.js)

```javascript
const express = require('express');
const router = express.Router();
const {
    getProducts,
    getProduct,
    createProduct,
    updateProduct,
    deleteProduct
} = require('../controllers/productController');
const { protect } = require('../middleware/auth');
const { admin } = require('../middleware/admin');

router.route('/')
    .get(getProducts)
    .post(protect, admin, createProduct);

router.route('/:id')
    .get(getProduct)
    .put(protect, admin, updateProduct)
    .delete(protect, admin, deleteProduct);

module.exports = router;
```

### Cart Routes (src/routes/cartRoutes.js)

```javascript
const express = require('express');
const router = express.Router();
const {
    getCart,
    addToCart,
    updateCartItem,
    removeFromCart
} = require('../controllers/cartController');
const { protect } = require('../middleware/auth');

router.use(protect);

router.route('/')
    .get(getCart);

router.route('/items')
    .post(addToCart);

router.route('/items/:productId')
    .put(updateCartItem)
    .delete(removeFromCart);

module.exports = router;
```

### Order Routes (src/routes/orderRoutes.js)

```javascript
const express = require('express');
const router = express.Router();
const {
    getOrders,
    getOrder,
    createOrder,
    updateOrderStatus
} = require('../controllers/orderController');
const { protect } = require('../middleware/auth');
const { admin } = require('../middleware/admin');

router.use(protect);

router.route('/')
    .get(getOrders)
    .post(createOrder);

router.route('/:id')
    .get(getOrder);

router.route('/:id/status')
    .put(admin, updateOrderStatus);

module.exports = router;
```

## App Setup (src/app.js)

```javascript
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const rateLimit = require('express-rate-limit');
const connectDB = require('./config/database');
const errorHandler = require('./middleware/error').default;

const app = express();

connectDB();

app.use(helmet());
app.use(cors({ origin: process.env.ALLOWED_ORIGINS?.split(',') || 'http://localhost:3000' }));
app.use(express.json());

const limiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    max: 100
});
app.use('/api', limiter);

app.use('/api/auth', require('./routes/authRoutes'));
app.use('/api/products', require('./routes/productRoutes'));
app.use('/api/categories', require('./routes/categoryRoutes'));
app.use('/api/cart', require('./routes/cartRoutes'));
app.use('/api/orders', require('./routes/orderRoutes'));

app.use(errorHandler);

module.exports = app;
```

## Testing with Postman

Test all endpoints:

### Authentication
1. Register: `POST /api/auth/register`
2. Login: `POST /api/auth/login`
3. Get Me: `GET /api/auth/me`

### Products
4. Get all products: `GET /api/products`
5. Get single product: `GET /api/products/:id`
6. Create product (admin): `POST /api/products`

### Cart
7. Get cart: `GET /api/cart`
8. Add to cart: `POST /api/cart/items`
9. Update cart item: `PUT /api/cart/items/:productId`
10. Remove from cart: `DELETE /api/cart/items/:productId`

### Orders
11. Create order: `POST /api/orders`
12. Get orders: `GET /api/orders`
13. Get single order: `GET /api/orders/:id`

## Key Takeaways

- Use proper data models for e-commerce
- Implement cart functionality with stock validation
- Handle order creation with inventory updates
- Use admin middleware for protected routes
- Implement pagination and filtering for products
- Test all flows thoroughly before deployment