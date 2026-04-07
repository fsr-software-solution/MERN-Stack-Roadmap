# E-Commerce App: Frontend Implementation

## Overview

This guide walks you through building the React frontend for the E-Commerce application, including product browsing, shopping cart, and checkout functionality.

## Project Setup

```bash
npm create vite@latest ecommerce-frontend -- --template react
cd ecommerce-frontend
npm install
npm install react-router-dom axios react-icons
```

## Project Structure

```
ecommerce-frontend/
├── src/
│   ├── components/
│   │   ├── common/
│   │   │   ├── Navbar.jsx
│   │   │   ├── PrivateRoute.jsx
│   │   │   ├── Loading.jsx
│   │   │   └── Rating.jsx
│   │   ├── products/
│   │   │   ├── ProductCard.jsx
│   │   │   ├── ProductList.jsx
│   │   │   ├── ProductDetail.jsx
│   │   │   └── ProductFilter.jsx
│   │   ├── cart/
│   │   │   ├── CartItem.jsx
│   │   │   └── CartSummary.jsx
│   │   └── orders/
│   │       └── OrderItem.jsx
│   ├── context/
│   │   ├── AuthContext.jsx
│   │   └── CartContext.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── ProductListing.jsx
│   │   ├── ProductDetail.jsx
│   │   ├── Cart.jsx
│   │   ├── Checkout.jsx
│   │   ├── OrderConfirmation.jsx
│   │   ├── OrderHistory.jsx
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   └── AdminDashboard.jsx
│   ├── utils/
│   │   └── api.js
│   ├── App.jsx
│   └── main.jsx
├── .env
└── package.json
```

## Environment Variables

```env
VITE_API_URL=http://localhost:5000/api
```

## API Utility (src/utils/api.js)

```javascript
import axios from 'axios';

const api = axios.create({
    baseURL: import.meta.env.VITE_API_URL,
    headers: { 'Content-Type': 'application/json' }
});

// Add token to requests
api.interceptors.request.use((config) => {
    const token = localStorage.getItem('token');
    if (token) {
        config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
});

// Handle response errors
api.interceptors.response.use(
    (response) => response,
    (error) => {
        if (error.response?.status === 401) {
            localStorage.removeItem('token');
            window.location.href = '/login';
        }
        return Promise.reject(error);
    }
);

// Auth API
export const authAPI = {
    register: (data) => api.post('/auth/register', data),
    login: (data) => api.post('/auth/login', data),
    getMe: () => api.get('/auth/me')
};

// Products API
export const productsAPI = {
    getAll: (params) => api.get('/products', { params }),
    getOne: (id) => api.get(`/products/${id}`)
};

// Cart API
export const cartAPI = {
    get: () => api.get('/cart'),
    addItem: (data) => api.post('/cart/items', data),
    updateItem: (productId, data) => api.put(`/cart/items/${productId}`, data),
    removeItem: (productId) => api.delete(`/cart/items/${productId}`)
};

// Orders API
export const ordersAPI = {
    getAll: () => api.get('/orders'),
    getOne: (id) => api.get(`/orders/${id}`),
    create: (data) => api.post('/orders', data)
};

// Categories API
export const categoriesAPI = {
    getAll: () => api.get('/categories')
};

export default api;
```

## Auth Context (src/context/AuthContext.jsx)

```javascript
import { createContext, useState, useContext, useEffect } from 'react';
import { authAPI } from '../utils/api';

const AuthContext = createContext(null);

export const useAuth = () => {
    const context = useContext(AuthContext);
    if (!context) throw new Error('useAuth must be used within AuthProvider');
    return context;
};

export const AuthProvider = ({ children }) => {
    const [user, setUser] = useState(null);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        checkAuth();
    }, []);

    const checkAuth = async () => {
        const token = localStorage.getItem('token');
        if (token) {
            try {
                const response = await authAPI.getMe();
                setUser(response.data.data);
            } catch (error) {
                localStorage.removeItem('token');
            }
        }
        setLoading(false);
    };

    const login = async (credentials) => {
        const response = await authAPI.login(credentials);
        localStorage.setItem('token', response.data.token);
        setUser(response.data.user);
    };

    const register = async (userData) => {
        const response = await authAPI.register(userData);
        localStorage.setItem('token', response.data.token);
        setUser(response.data.user);
    };

    const logout = () => {
        localStorage.removeItem('token');
        setUser(null);
    };

    return (
        <AuthContext.Provider value={{ user, loading, login, register, logout, isAuthenticated: !!user }}>
            {children}
        </AuthContext.Provider>
    );
};
```

## Cart Context (src/context/CartContext.jsx)

```javascript
import { createContext, useState, useContext, useEffect } from 'react';
import { cartAPI } from '../utils/api';
import { useAuth } from './AuthContext';

const CartContext = createContext(null);

export const useCart = () => {
    const context = useContext(CartContext);
    if (!context) throw new Error('useCart must be used within CartProvider');
    return context;
};

export const CartProvider = ({ children }) => {
    const [cart, setCart] = useState(null);
    const [loading, setLoading] = useState(true);
    const { isAuthenticated } = useAuth();

    useEffect(() => {
        if (isAuthenticated) {
            fetchCart();
        } else {
            setCart(null);
            setLoading(false);
        }
    }, [isAuthenticated]);

    const fetchCart = async () => {
        try {
            const response = await cartAPI.get();
            setCart(response.data.data);
        } catch (error) {
            console.error('Error fetching cart:', error);
        } finally {
            setLoading(false);
        }
    };

    const addToCart = async (productId, quantity = 1) => {
        const response = await cartAPI.addItem({ productId, quantity });
        setCart(response.data.data);
    };

    const updateCartItem = async (productId, quantity) => {
        const response = await cartAPI.updateItem(productId, { quantity });
        setCart(response.data.data);
    };

    const removeFromCart = async (productId) => {
        await cartAPI.removeItem(productId);
        setCart(prevCart => ({
            ...prevCart,
            items: prevCart.items.filter(item => item.product._id !== productId)
        }));
    };

    const clearCart = () => {
        setCart({ items: [], total: 0 });
    };

    return (
        <CartContext.Provider value={{ 
            cart, 
            loading, 
            addToCart, 
            updateCartItem, 
            removeFromCart, 
            clearCart,
            itemCount: cart?.items?.reduce((sum, item) => sum + item.quantity, 0) || 0
        }}>
            {children}
        </CartContext.Provider>
    );
};
```

## Common Components

### Navbar (src/components/common/Navbar.jsx)

```javascript
import { Link, useNavigate } from 'react-router-dom';
import { FaShoppingCart, FaUser } from 'react-icons/fa';
import { useAuth } from '../../context/AuthContext';
import { useCart } from '../../context/CartContext';

const Navbar = () => {
    const { user, logout, isAuthenticated } = useAuth();
    const { itemCount } = useCart();
    const navigate = useNavigate();

    const handleLogout = () => {
        logout();
        navigate('/login');
    };

    return (
        <nav className="navbar">
            <div className="nav-container">
                <Link to="/" className="nav-logo">
                    E-Shop
                </Link>
                
                <div className="nav-search">
                    <input type="text" placeholder="Search products..." />
                </div>

                <div className="nav-links">
                    <Link to="/products" className="nav-link">
                        Products
                    </Link>
                    
                    {isAuthenticated ? (
                        <>
                            <Link to="/cart" className="nav-link cart-link">
                                <FaShoppingCart />
                                {itemCount > 0 && (
                                    <span className="cart-badge">{itemCount}</span>
                                )}
                            </Link>
                            <Link to="/orders" className="nav-link">
                                Orders
                            </Link>
                            <span className="nav-user">
                                <FaUser /> {user?.name}
                            </span>
                            <button onClick={handleLogout} className="btn-logout">
                                Logout
                            </button>
                        </>
                    ) : (
                        <>
                            <Link to="/login" className="nav-link">
                                Login
                            </Link>
                            <Link to="/register" className="btn-primary">
                                Register
                            </Link>
                        </>
                    )}
                </div>
            </div>
        </nav>
    );
};

export default Navbar;
```

### Product Card (src/components/products/ProductCard.jsx)

```javascript
import { Link } from 'react-router-dom';
import Rating from './Rating';

const ProductCard = ({ product }) => {
    return (
        <div className="product-card">
            <Link to={`/products/${product._id}`} className="product-link">
                <div className="product-image">
                    <img 
                        src={product.images?.[0] || '/placeholder.jpg'} 
                        alt={product.name}
                    />
                </div>
                <div className="product-info">
                    <h3 className="product-name">{product.name}</h3>
                    <Rating value={product.rating} text={`${product.numReviews} reviews`} />
                    <p className="product-price">${product.price.toFixed(2)}</p>
                </div>
            </Link>
        </div>
    );
};

export default ProductCard;
```

### Rating Component (src/components/common/Rating.jsx)

```javascript
import { FaStar, FaStarHalfAlt, FaRegStar } from 'react-icons/fa';

const Rating = ({ value, text }) => {
    const fullStars = Math.floor(value);
    const halfStar = value % 1 >= 0.5;
    const emptyStars = 5 - fullStars - (halfStar ? 1 : 0);

    return (
        <div className="rating">
            <span className="rating-stars">
                {[...Array(fullStars)].map((_, i) => (
                    <FaStar key={i} />
                ))}
                {halfStar && <FaStarHalfAlt />}
                {[...Array(emptyStars)].map((_, i) => (
                    <FaRegStar key={i} />
                ))}
            </span>
            {text && <span className="rating-text">{text}</span>}
        </div>
    );
};

export default Rating;
```

## Pages

### Home Page (src/pages/Home.jsx)

```javascript
import { useEffect, useState } from 'react';
import { Link } from 'react-router-dom';
import { productsAPI } from '../utils/api';
import ProductCard from '../components/products/ProductCard';

const Home = () => {
    const [featuredProducts, setFeaturedProducts] = useState([]);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        const fetchFeatured = async () => {
            try {
                const response = await productsAPI.getAll({ limit: 8 });
                setFeaturedProducts(response.data.data);
            } catch (error) {
                console.error('Error fetching products:', error);
            } finally {
                setLoading(false);
            }
        };
        fetchFeatured();
    }, []);

    return (
        <div className="home-page">
            <section className="hero">
                <h1>Welcome to E-Shop</h1>
                <p>Discover amazing products at great prices</p>
                <Link to="/products" className="btn-primary btn-large">
                    Shop Now
                </Link>
            </section>

            <section className="featured-products">
                <h2>Featured Products</h2>
                {loading ? (
                    <div>Loading...</div>
                ) : (
                    <div className="products-grid">
                        {featuredProducts.map(product => (
                            <ProductCard key={product._id} product={product} />
                        ))}
                    </div>
                )}
            </section>
        </div>
    );
};

export default Home;
```

### Product Listing Page (src/pages/ProductListing.jsx)

```javascript
import { useEffect, useState } from 'react';
import { useSearchParams } from 'react-router-dom';
import { productsAPI, categoriesAPI } from '../utils/api';
import ProductCard from '../components/products/ProductCard';
import ProductFilter from '../components/products/ProductFilter';

const ProductListing = () => {
    const [searchParams, setSearchParams] = useSearchParams();
    const [products, setProducts] = useState([]);
    const [categories, setCategories] = useState([]);
    const [loading, setLoading] = useState(true);
    const [totalPages, setTotalPages] = useState(1);

    const page = parseInt(searchParams.get('page')) || 1;
    const category = searchParams.get('category') || '';
    const search = searchParams.get('search') || '';
    const minPrice = searchParams.get('minPrice') || '';
    const maxPrice = searchParams.get('maxPrice') || '';
    const sort = searchParams.get('sort') || '';

    useEffect(() => {
        const fetchData = async () => {
            try {
                const params = { page, limit: 12 };
                if (category) params.category = category;
                if (search) params.search = search;
                if (minPrice) params.minPrice = minPrice;
                if (maxPrice) params.maxPrice = maxPrice;
                if (sort) params.sort = sort;

                const [productsRes, categoriesRes] = await Promise.all([
                    productsAPI.getAll(params),
                    categoriesAPI.getAll()
                ]);

                setProducts(productsRes.data.data);
                setTotalPages(productsRes.data.pages);
                setCategories(categoriesRes.data.data);
            } catch (error) {
                console.error('Error fetching data:', error);
            } finally {
                setLoading(false);
            }
        };
        fetchData();
    }, [page, category, search, minPrice, maxPrice, sort]);

    const handleFilterChange = (newFilters) => {
        const params = new URLSearchParams();
        Object.entries(newFilters).forEach(([key, value]) => {
            if (value) params.set(key, value);
        });
        setSearchParams(params);
    };

    return (
        <div className="product-listing">
            <ProductFilter
                categories={categories}
                filters={{ category, search, minPrice, maxPrice, sort }}
                onFilterChange={handleFilterChange}
            />

            <div className="products-section">
                <h2>Products</h2>
                {loading ? (
                    <div>Loading...</div>
                ) : (
                    <>
                        <div className="products-grid">
                            {products.map(product => (
                                <ProductCard key={product._id} product={product} />
                            ))}
                        </div>

                        <div className="pagination">
                            {page > 1 && (
                                <button onClick={() => handleFilterChange({ ...{ page: page - 1 }, category, search, minPrice, maxPrice, sort })}>
                                    Previous
                                </button>
                            )}
                            <span>Page {page} of {totalPages}</span>
                            {page < totalPages && (
                                <button onClick={() => handleFilterChange({ ...{ page: page + 1 }, category, search, minPrice, maxPrice, sort })}>
                                    Next
                                </button>
                            )}
                        </div>
                    </>
                )}
            </div>
        </div>
    );
};

export default ProductListing;
```

### Product Detail Page (src/pages/ProductDetail.jsx)

```javascript
import { useEffect, useState } from 'react';
import { useParams, useNavigate } from 'react-router-dom';
import { productsAPI } from '../utils/api';
import { useCart } from '../context/CartContext';
import Rating from '../components/common/Rating';

const ProductDetail = () => {
    const { id } = useParams();
    const navigate = useNavigate();
    const [product, setProduct] = useState(null);
    const [loading, setLoading] = useState(true);
    const [quantity, setQuantity] = useState(1);
    const { addToCart } = useCart();

    useEffect(() => {
        const fetchProduct = async () => {
            try {
                const response = await productsAPI.getOne(id);
                setProduct(response.data.data);
            } catch (error) {
                console.error('Error fetching product:', error);
            } finally {
                setLoading(false);
            }
        };
        fetchProduct();
    }, [id]);

    const handleAddToCart = async () => {
        await addToCart(id, quantity);
        navigate('/cart');
    };

    if (loading) return <div>Loading...</div>;
    if (!product) return <div>Product not found</div>;

    return (
        <div className="product-detail">
            <div className="product-detail-grid">
                <div className="product-images">
                    <img 
                        src={product.images?.[0] || '/placeholder.jpg'} 
                        alt={product.name}
                    />
                </div>

                <div className="product-info">
                    <h1>{product.name}</h1>
                    <Rating value={product.rating} text={`${product.numReviews} reviews`} />
                    <p className="product-price">${product.price.toFixed(2)}</p>
                    <p className="product-description">{product.description}</p>
                    
                    <div className="product-meta">
                        <span>Brand: {product.brand || 'N/A'}</span>
                        <span>Stock: {product.stock > 0 ? product.stock : 'Out of Stock'}</span>
                    </div>

                    <div className="quantity-selector">
                        <label>Quantity:</label>
                        <select 
                            value={quantity} 
                            onChange={(e) => setQuantity(parseInt(e.target.value))}
                        >
                            {[...Array(Math.min(product.stock, 10))].map((_, i) => (
                                <option key={i + 1} value={i + 1}>{i + 1}</option>
                            ))}
                        </select>
                    </div>

                    <button 
                        className="btn-primary btn-large"
                        onClick={handleAddToCart}
                        disabled={product.stock === 0}
                    >
                        Add to Cart
                    </button>
                </div>
            </div>
        </div>
    );
};

export default ProductDetail;
```

### Cart Page (src/pages/Cart.jsx)

```javascript
import { Link, useNavigate } from 'react-router-dom';
import { useCart } from '../context/CartContext';
import { useAuth } from '../context/AuthContext';

const Cart = () => {
    const { cart, updateCartItem, removeFromCart, itemCount } = useCart();
    const { isAuthenticated } = useAuth();
    const navigate = useNavigate();

    const handleCheckout = () => {
        if (!isAuthenticated) {
            navigate('/login', { state: { from: '/checkout' } });
        } else {
            navigate('/checkout');
        }
    };

    if (!cart || cart.items.length === 0) {
        return (
            <div className="cart-empty">
                <h2>Your cart is empty</h2>
                <Link to="/products" className="btn-primary">
                    Continue Shopping
                </Link>
            </div>
        );
    }

    return (
        <div className="cart-page">
            <h1>Shopping Cart ({itemCount} items)</h1>

            <div className="cart-content">
                <div className="cart-items">
                    {cart.items.map(item => (
                        <div key={item.product._id} className="cart-item">
                            <img 
                                src={item.product.images?.[0] || '/placeholder.jpg'} 
                                alt={item.product.name}
                                className="cart-item-image"
                            />
                            <div className="cart-item-details">
                                <Link to={`/products/${item.product._id}`}>
                                    <h3>{item.product.name}</h3>
                                </Link>
                                <p className="cart-item-price">${item.price.toFixed(2)}</p>
                            </div>
                            <div className="cart-item-quantity">
                                <button onClick={() => updateCartItem(item.product._id, item.quantity - 1)}>
                                    -
                                </button>
                                <span>{item.quantity}</span>
                                <button onClick={() => updateCartItem(item.product._id, item.quantity + 1)}>
                                    +
                                </button>
                            </div>
                            <div className="cart-item-total">
                                ${(item.price * item.quantity).toFixed(2)}
                            </div>
                            <button 
                                className="cart-item-remove"
                                onClick={() => removeFromCart(item.product._id)}
                            >
                                ×
                            </button>
                        </div>
                    ))}
                </div>

                <div className="cart-summary">
                    <h3>Order Summary</h3>
                    <div className="summary-row">
                        <span>Subtotal:</span>
                        <span>${cart.total?.toFixed(2)}</span>
                    </div>
                    <div className="summary-row">
                        <span>Shipping:</span>
                        <span>Free</span>
                    </div>
                    <div className="summary-row total">
                        <span>Total:</span>
                        <span>${cart.total?.toFixed(2)}</span>
                    </div>
                    <button 
                        className="btn-primary btn-large"
                        onClick={handleCheckout}
                    >
                        Proceed to Checkout
                    </button>
                </div>
            </div>
        </div>
    );
};

export default Cart;
```

### Checkout Page (src/pages/Checkout.jsx)

```javascript
import { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import { useCart } from '../context/CartContext';
import { useAuth } from '../context/AuthContext';
import { ordersAPI } from '../utils/api';

const Checkout = () => {
    const { cart, clearCart } = useCart();
    const { user } = useAuth();
    const navigate = useNavigate();
    const [loading, setLoading] = useState(false);
    const [formData, setFormData] = useState({
        street: user?.address?.street || '',
        city: user?.address?.city || '',
        state: user?.address?.state || '',
        zipCode: user?.address?.zipCode || '',
        country: user?.address?.country || ''
    });

    const handleChange = (e) => {
        setFormData({ ...formData, [e.target.name]: e.target.value });
    };

    const handleSubmit = async (e) => {
        e.preventDefault();
        setLoading(true);

        try {
            await ordersAPI.create({
                shippingAddress: formData
            });
            clearCart();
            navigate('/order-confirmation');
        } catch (error) {
            console.error('Error creating order:', error);
            alert('Failed to create order. Please try again.');
        } finally {
            setLoading(false);
        }
    };

    if (!cart || cart.items.length === 0) {
        navigate('/cart');
        return null;
    }

    return (
        <div className="checkout-page">
            <h1>Checkout</h1>

            <div className="checkout-content">
                <form className="checkout-form" onSubmit={handleSubmit}>
                    <h2>Shipping Address</h2>
                    <div className="form-row">
                        <div className="form-group">
                            <label>Street Address</label>
                            <input
                                type="text"
                                name="street"
                                value={formData.street}
                                onChange={handleChange}
                                required
                            />
                        </div>
                    </div>
                    <div className="form-row">
                        <div className="form-group">
                            <label>City</label>
                            <input
                                type="text"
                                name="city"
                                value={formData.city}
                                onChange={handleChange}
                                required
                            />
                        </div>
                        <div className="form-group">
                            <label>State</label>
                            <input
                                type="text"
                                name="state"
                                value={formData.state}
                                onChange={handleChange}
                                required
                            />
                        </div>
                    </div>
                    <div className="form-row">
                        <div className="form-group">
                            <label>ZIP Code</label>
                            <input
                                type="text"
                                name="zipCode"
                                value={formData.zipCode}
                                onChange={handleChange}
                                required
                            />
                        </div>
                        <div className="form-group">
                            <label>Country</label>
                            <input
                                type="text"
                                name="country"
                                value={formData.country}
                                onChange={handleChange}
                                required
                            />
                        </div>
                    </div>

                    <h2>Payment Method</h2>
                    <div className="payment-method">
                        <label>
                            <input type="radio" name="paymentMethod" value="card" defaultChecked />
                            Credit/Debit Card
                        </label>
                    </div>

                    <button type="submit" className="btn-primary btn-large" disabled={loading}>
                        {loading ? 'Processing...' : 'Place Order'}
                    </button>
                </form>

                <div className="checkout-summary">
                    <h3>Order Summary</h3>
                    {cart.items.map(item => (
                        <div key={item.product._id} className="summary-item">
                            <span>{item.product.name} x {item.quantity}</span>
                            <span>${(item.price * item.quantity).toFixed(2)}</span>
                        </div>
                    ))}
                    <div className="summary-row total">
                        <span>Total:</span>
                        <span>${cart.total?.toFixed(2)}</span>
                    </div>
                </div>
            </div>
        </div>
    );
};

export default Checkout;
```

### Order History Page (src/pages/OrderHistory.jsx)

```javascript
import { useEffect, useState } from 'react';
import { Link } from 'react-router-dom';
import { ordersAPI } from '../utils/api';

const OrderHistory = () => {
    const [orders, setOrders] = useState([]);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        const fetchOrders = async () => {
            try {
                const response = await ordersAPI.getAll();
                setOrders(response.data.data);
            } catch (error) {
                console.error('Error fetching orders:', error);
            } finally {
                setLoading(false);
            }
        };
        fetchOrders();
    }, []);

    if (loading) return <div>Loading...</div>;

    return (
        <div className="order-history">
            <h1>Order History</h1>

            {orders.length === 0 ? (
                <p>No orders yet.</p>
            ) : (
                <div className="orders-list">
                    {orders.map(order => (
                        <div key={order._id} className="order-card">
                            <div className="order-header">
                                <span className="order-id">Order #{order._id.slice(-8)}</span>
                                <span className={`order-status ${order.orderStatus}`}>
                                    {order.orderStatus}
                                </span>
                            </div>
                            <div className="order-date">
                                {new Date(order.createdAt).toLocaleDateString()}
                            </div>
                            <div className="order-items">
                                {order.items.slice(0, 3).map(item => (
                                    <div key={item.product._id} className="order-item">
                                        <img 
                                            src={item.product.images?.[0] || '/placeholder.jpg'} 
                                            alt={item.product.name}
                                        />
                                        <span>{item.product.name} x {item.quantity}</span>
                                    </div>
                                ))}
                            </div>
                            <div className="order-total">
                                Total: ${order.totalAmount.toFixed(2)}
                            </div>
                            <Link to={`/orders/${order._id}`} className="btn-secondary">
                                View Details
                            </Link>
                        </div>
                    ))}
                </div>
            )}
        </div>
    );
};

export default OrderHistory;
```

## App Setup (src/App.jsx)

```javascript
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { AuthProvider } from './context/AuthContext';
import { CartProvider } from './context/CartContext';
import PrivateRoute from './components/common/PrivateRoute';
import Navbar from './components/common/Navbar';
import Home from './pages/Home';
import ProductListing from './pages/ProductListing';
import ProductDetail from './pages/ProductDetail';
import Cart from './pages/Cart';
import Checkout from './pages/Checkout';
import OrderConfirmation from './pages/OrderConfirmation';
import OrderHistory from './pages/OrderHistory';
import Login from './pages/Login';
import Register from './pages/Register';
import './App.css';

function App() {
    return (
        <AuthProvider>
            <CartProvider>
                <BrowserRouter>
                    <Navbar />
                    <main className="main-content">
                        <Routes>
                            <Route path="/" element={<Home />} />
                            <Route path="/products" element={<ProductListing />} />
                            <Route path="/products/:id" element={<ProductDetail />} />
                            <Route path="/login" element={<Login />} />
                            <Route path="/register" element={<Register />} />
                            <Route path="/cart" element={<Cart />} />
                            <Route path="/checkout" element={
                                <PrivateRoute><Checkout /></PrivateRoute>
                            } />
                            <Route path="/order-confirmation" element={
                                <PrivateRoute><OrderConfirmation /></PrivateRoute>
                            } />
                            <Route path="/orders" element={
                                <PrivateRoute><OrderHistory /></PrivateRoute>
                            } />
                        </Routes>
                    </main>
                </BrowserRouter>
            </CartProvider>
        </AuthProvider>
    );
}

export default App;
```

## Basic Styling (src/App.css)

```css
/* Reset */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    background-color: #f5f5f5;
}

/* Navbar */
.navbar {
    background: #1f2937;
    padding: 1rem 2rem;
    position: sticky;
    top: 0;
    z-index: 100;
}

.nav-container {
    max-width: 1400px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.nav-logo {
    color: white;
    font-size: 1.5rem;
    font-weight: bold;
    text-decoration: none;
}

.nav-search input {
    padding: 0.5rem 1rem;
    border-radius: 0.25rem;
    border: none;
    width: 300px;
}

.nav-links {
    display: flex;
    align-items: center;
    gap: 1.5rem;
}

.nav-link {
    color: #d1d5db;
    text-decoration: none;
}

.nav-link:hover {
    color: white;
}

.cart-link {
    position: relative;
}

.cart-badge {
    position: absolute;
    top: -8px;
    right: -8px;
    background: #ef4444;
    color: white;
    font-size: 0.75rem;
    padding: 0.125rem 0.375rem;
    border-radius: 9999px;
}

/* Main Content */
.main-content {
    max-width: 1400px;
    margin: 0 auto;
    padding: 2rem;
}

/* Buttons */
.btn-primary {
    background: #3b82f6;
    color: white;
    padding: 0.75rem 1.5rem;
    border: none;
    border-radius: 0.5rem;
    cursor: pointer;
    text-decoration: none;
    display: inline-block;
}

.btn-primary:hover {
    background: #2563eb;
}

.btn-primary.btn-large {
    padding: 1rem 2rem;
    font-size: 1.125rem;
}

.btn-secondary {
    background: #6b7280;
    color: white;
    padding: 0.5rem 1rem;
    border: none;
    border-radius: 0.5rem;
    text-decoration: none;
    display: inline-block;
}

/* Product Grid */
.products-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 1.5rem;
}

/* Product Card */
.product-card {
    background: white;
    border-radius: 0.5rem;
    overflow: hidden;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.product-link {
    text-decoration: none;
    color: inherit;
}

.product-image {
    height: 200px;
    background: #f3f4f6;
    display: flex;
    align-items: center;
    justify-content: center;
}

.product-image img {
    max-width: 100%;
    max-height: 100%;
    object-fit: contain;
}

.product-info {
    padding: 1rem;
}

.product-name {
    font-size: 1rem;
    margin-bottom: 0.5rem;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}

.product-price {
    font-size: 1.25rem;
    font-weight: bold;
    color: #1f2937;
}

/* Rating */
.rating {
    display: flex;
    align-items: center;
    gap: 0.25rem;
    margin-bottom: 0.5rem;
}

.rating-stars {
    color: #fbbf24;
}

.rating-text {
    color: #6b7280;
    font-size: 0.875rem;
    margin-left: 0.5rem;
}

/* Cart */
.cart-content {
    display: grid;
    grid-template-columns: 1fr 350px;
    gap: 2rem;
}

.cart-items {
    display: flex;
    flex-direction: column;
    gap: 1rem;
}

.cart-item {
    display: grid;
    grid-template-columns: 100px 1fr auto auto auto;
    gap: 1rem;
    align-items: center;
    background: white;
    padding: 1rem;
    border-radius: 0.5rem;
}

.cart-item-image {
    width: 100px;
    height: 100px;
    object-fit: contain;
}

.cart-item-quantity {
    display: flex;
    align-items: center;
    gap: 0.5rem;
}

.cart-item-quantity button {
    width: 32px;
    height: 32px;
    border: 1px solid #d1d5db;
    background: white;
    border-radius: 0.25rem;
    cursor: pointer;
}

.cart-item-remove {
    background: none;
    border: none;
    font-size: 1.5rem;
    cursor: pointer;
    color: #ef4444;
}

.cart-summary {
    background: white;
    padding: 1.5rem;
    border-radius: 0.5rem;
    height: fit-content;
}

.summary-row {
    display: flex;
    justify-content: space-between;
    margin-bottom: 0.75rem;
}

.summary-row.total {
    font-size: 1.25rem;
    font-weight: bold;
    border-top: 1px solid #e5e7eb;
    padding-top: 0.75rem;
    margin-top: 0.75rem;
}

/* Checkout */
.checkout-content {
    display: grid;
    grid-template-columns: 1fr 400px;
    gap: 2rem;
}

.checkout-form {
    background: white;
    padding: 2rem;
    border-radius: 0.5rem;
}

.form-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
}

.form-group {
    margin-bottom: 1rem;
}

.form-group label {
    display: block;
    margin-bottom: 0.5rem;
}

.form-group input {
    width: 100%;
    padding: 0.75rem;
    border: 1px solid #d1d5db;
    border-radius: 0.25rem;
}

.checkout-summary {
    background: white;
    padding: 1.5rem;
    border-radius: 0.5rem;
    height: fit-content;
}

/* Order History */
.orders-list {
    display: flex;
    flex-direction: column;
    gap: 1rem;
}

.order-card {
    background: white;
    padding: 1.5rem;
    border-radius: 0.5rem;
}

.order-header {
    display: flex;
    justify-content: space-between;
    margin-bottom: 0.5rem;
}

.order-status {
    text-transform: capitalize;
    padding: 0.25rem 0.5rem;
    border-radius: 0.25rem;
    font-size: 0.875rem;
}

.order-status.processing { background: #dbeafe; color: #1e40af; }
.order-status.shipped { background: #fef3c7; color: #92400e; }
.order-status.delivered { background: #d1fae5; color: #065f46; }

/* Hero Section */
.hero {
    background: linear-gradient(135deg, #3b82f6, #8b5cf6);
    color: white;
    padding: 4rem 2rem;
    text-align: center;
    border-radius: 0.5rem;
    margin-bottom: 2rem;
}

.hero h1 {
    font-size: 2.5rem;
    margin-bottom: 1rem;
}

.hero .btn-primary {
    background: white;
    color: #3b82f6;
}

/* Product Filter */
.product-filter {
    background: white;
    padding: 1.5rem;
    border-radius: 0.5rem;
    margin-bottom: 2rem;
}

.filter-group {
    margin-bottom: 1rem;
}

.filter-group label {
    display: block;
    margin-bottom: 0.5rem;
    font-weight: 500;
}

.filter-group select,
.filter-group input {
    width: 100%;
    padding: 0.5rem;
    border: 1px solid #d1d5db;
    border-radius: 0.25rem;
}

/* Pagination */
.pagination {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 1rem;
    margin-top: 2rem;
}

.pagination button {
    padding: 0.5rem 1rem;
    border: 1px solid #d1d5db;
    background: white;
    border-radius: 0.25rem;
    cursor: pointer;
}
```

## Key Takeaways

- Use React Context for global state (auth, cart)
- Implement proper API utility with axios interceptors
- Create reusable components for products, ratings, etc.
- Handle cart state with proper sync to backend
- Implement product filtering and pagination
- Use proper checkout flow with form validation
- Style consistently with CSS