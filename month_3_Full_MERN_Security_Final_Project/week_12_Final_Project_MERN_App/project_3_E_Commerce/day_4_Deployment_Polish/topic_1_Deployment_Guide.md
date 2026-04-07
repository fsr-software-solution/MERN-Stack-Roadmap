# E-Commerce App: Deployment + Polish

## Overview

This guide covers deploying your E-Commerce application to production, including payment integration considerations, security best practices, and performance optimization.

## Pre-Deployment Checklist

### Backend
- [ ] Use MongoDB Atlas for production database
- [ ] Set `NODE_ENV=production`
- [ ] Configure CORS for production frontend URL
- [ ] Use strong JWT secret
- [ ] Implement rate limiting on auth endpoints
- [ ] Add input validation for all endpoints
- [ ] Test payment flow (if using Stripe)
- [ ] Set up proper error logging

### Frontend
- [ ] Update API URL to production backend URL
- [ ] Build for production
- [ ] Test checkout flow thoroughly
- [ ] Ensure HTTPS is enabled

## Backend Deployment (Render)

### Step 1: Environment Variables

```env
NODE_ENV=production
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/ecommerce
JWT_SECRET=your_very_strong_secret_key_here
JWT_EXPIRES_IN=30d
ALLOWED_ORIGINS=https://your-ecommerce.vercel.app
STRIPE_SECRET_KEY=sk_live_your_stripe_secret_key
```

### Step 2: Deploy to Render

1. Create new Web Service
2. Connect your backend repository
3. Configure:
   - Build Command: `npm install`
   - Start Command: `node server.js`
4. Add environment variables
5. Deploy

## Frontend Deployment (Vercel)

### Step 1: Update Environment

```env
VITE_API_URL=https://your-ecommerce-api.onrender.com/api
VITE_STRIPE_PUBLIC_KEY=pk_live_your_stripe_public_key
```

### Step 2: Deploy

```bash
npm run build
vercel --prod
```

## Stripe Payment Integration

### Backend Payment Intent

```javascript
const stripe = require('stripe')(process.env.STRIPE_SECRET_KEY);

// Create payment intent
exports.createPaymentIntent = async (req, res) => {
    const { amount } = req.body;
    
    const paymentIntent = await stripe.paymentIntents.create({
        amount: amount * 100, // Amount in cents
        currency: 'usd',
        automatic_payment_methods: { enabled: true }
    });
    
    res.send({ clientSecret: paymentIntent.client_secret });
};
```

### Frontend Stripe Integration

```bash
npm install @stripe/stripe-js @stripe/react-stripe-js
```

```javascript
import { loadStripe } from '@stripe/stripe-js';
import { Elements, CardElement, useStripe, useElements } from '@stripe/react-stripe-js';

const stripePromise = loadStripe(import.meta.env.VITE_STRIPE_PUBLIC_KEY);

const CheckoutForm = () => {
    const stripe = useStripe();
    const elements = useElements();

    const handleSubmit = async (event) => {
        event.preventDefault();
        
        const { error, paymentIntent } = await stripe.confirmCardPayment(
            clientSecret,
            {
                payment_method: {
                    card: elements.getElement(CardElement)
                }
            }
        );
        
        if (error) {
            console.error(error);
        } else {
            // Payment successful
        }
    };
};
```

## Security Best Practices

### 1. Input Validation

```javascript
const { body, validationResult } = require('express-validator');

router.post('/products',
    body('name').notEmpty().trim(),
    body('price').isFloat({ min: 0 }),
    body('description').notEmpty().trim(),
    (req, res, next) => {
        const errors = validationResult(req);
        if (!errors.isEmpty()) {
            return res.status(400).json({ errors: errors.array() });
        }
        next();
    },
    createProduct
);
```

### 2. Rate Limiting

```javascript
const rateLimit = require('express-rate-limit');

// Strict rate limiting for auth
const authLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    max: 5,
    message: 'Too many attempts, please try again later'
});

router.post('/login', authLimiter, login);
router.post('/register', authLimiter, register);
```

### 3. XSS Protection

```javascript
const helmet = require('helmet');
const xss = require('xss-clean');

app.use(helmet());
app.use(xss());
```

### 4. SQL/NoSQL Injection Protection

```javascript
const mongoSanitize = require('express-mongo-sanitize');

app.use(mongoSanitize());
```

## Performance Optimization

### 1. Image Optimization

```bash
npm install sharp
```

```javascript
const sharp = require('sharp');

// Resize and compress images
const processImage = async (imagePath) => {
    await sharp(imagePath)
        .resize(800, 800, { fit: 'inside' })
        .jpeg({ quality: 80 })
        .toFile(`processed/${imagePath}`);
};
```

### 2. Caching

```javascript
const redis = require('redis');
const client = redis.createClient();

// Cache product listings
const getCachedProducts = async (key) => {
    const cached = await client.get(key);
    if (cached) return JSON.parse(cached);
    return null;
};

const setCachedProducts = async (key, data) => {
    await client.setex(key, 3600, JSON.stringify(data)); // 1 hour cache
};
```

### 3. Database Indexing

```javascript
// Add indexes for better query performance
ProductSchema.index({ category: 1, price: 1 });
ProductSchema.index({ name: 'text', description: 'text' });
OrderSchema.index({ user: 1, createdAt: -1 });
```

### 4. CDN for Static Assets

Configure CloudFront or Cloudinary for product images:

```javascript
// Using Cloudinary
const cloudinary = require('cloudinary').v2;

cloudinary.config({
    cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
    api_key: process.env.CLOUDINARY_API_KEY,
    api_secret: process.env.CLOUDINARY_API_SECRET
});

// Upload image
const uploadToCloudinary = async (filePath) => {
    const result = await cloudinary.uploader.upload(filePath);
    return result.secure_url;
};
```

## Monitoring and Analytics

### 1. Error Tracking with Sentry

```bash
npm install @sentry/node @sentry/react
```

```javascript
// Backend
const Sentry = require('@sentry/node');

Sentry.init({
    dsn: process.env.SENTRY_DSN,
    environment: process.env.NODE_ENV,
    tracesSampleRate: 0.1
});
```

### 2. Analytics

Add Google Analytics or similar to frontend:

```javascript
// In index.html
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_TRACKING_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_TRACKING_ID');
</script>
```

## Final Polish

### 1. SEO Optimization

```javascript
// In each page component
import { Helmet } from 'react-helmet-async';

const ProductDetail = ({ product }) => (
    <>
        <Helmet>
            <title>{product.name} - E-Shop</title>
            <meta name="description" content={product.description} />
            <meta property="og:title" content={product.name} />
            <meta property="og:image" content={product.images[0]} />
        </Helmet>
        {/* Page content */}
    </>
);
```

### 2. Structured Data

```javascript
const productSchema = {
    "@context": "https://schema.org",
    "@type": "Product",
    "name": product.name,
    "image": product.images,
    "description": product.description,
    "price": product.price,
    "priceCurrency": "USD"
};
```

### 3. Email Notifications

```javascript
const nodemailer = require('nodemailer');

const sendOrderConfirmation = async (order, user) => {
    const transporter = nodemailer.createTransport({
        service: 'gmail',
        auth: {
            user: process.env.EMAIL_USER,
            pass: process.env.EMAIL_PASS
        }
    });

    await transporter.sendMail({
        from: 'orders@eshop.com',
        to: user.email,
        subject: 'Order Confirmation',
        html: `<h1>Thank you for your order!</h1>
               <p>Order #${order._id}</p>
               <p>Total: $${order.totalAmount}</p>`
    });
};
```

## Testing Checklist

### Functional Testing
- [ ] User registration and login
- [ ] Product browsing and search
- [ ] Add to cart functionality
- [ ] Cart updates (quantity, remove)
- [ ] Checkout process
- [ ] Payment processing (test mode)
- [ ] Order confirmation
- [ ] Order history

### Cross-Browser Testing
- [ ] Chrome
- [ ] Firefox
- [ ] Safari
- [ ] Edge
- [ ] Mobile browsers

### Performance Testing
- [ ] Page load times
- [ ] Image loading
- [ ] API response times
- [ ] Cart sync

## Post-Launch Tasks

1. **Monitor orders** - Watch for any failed transactions
2. **Customer feedback** - Set up feedback collection
3. **Inventory management** - Monitor stock levels
4. **Analytics review** - Track user behavior
5. **Security updates** - Keep dependencies updated

## Key Takeaways

- Always test payment flows thoroughly before going live
- Use HTTPS for all production traffic
- Implement proper error handling and logging
- Optimize images for faster loading
- Set up monitoring for orders and errors
- Keep security as a top priority
- Provide clear order confirmations to customers