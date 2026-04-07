# Environment Variables & Configuration

## What are Environment Variables?

Environment variables are dynamic values that can affect the behavior of running processes on a computer. In Node.js applications, they are commonly used to store configuration settings and sensitive data that should not be hardcoded in the source code.

## Why Use Environment Variables?

- **Security**: Keep sensitive data (API keys, database passwords) out of source code
- **Flexibility**: Change configuration without modifying code
- **Environment-specific**: Different settings for development, testing, and production
- **Compliance**: Follow security best practices and regulations

## Using dotenv

### Installation

```bash
npm install dotenv
```

### Basic Usage

```javascript
// .env file
PORT=5000
MONGODB_URI=mongodb://localhost:27017/myapp
JWT_SECRET=my_super_secret_key
NODE_ENV=development
```

```javascript
// server.js
require('dotenv').config();

const PORT = process.env.PORT;
const MONGODB_URI = process.env.MONGODB_URI;
const JWT_SECRET = process.env.JWT_SECRET;

console.log(`Server running on port ${PORT}`);
```

## Environment Variable Best Practices

### 1. Never Commit .env Files

```gitignore
# .gitignore
.env
.env.local
.env.*.local
```

### 2. Use .env.example

Create a template file with placeholder values:

```env
# .env.example
PORT=3000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
EMAIL_HOST=smtp.example.com
EMAIL_PORT=587
EMAIL_USER=your_email
EMAIL_PASSWORD=your_email_password
```

### 3. Validate Environment Variables

```javascript
// config/env.js
require('dotenv').config();

const requiredEnvVars = [
    'PORT',
    'MONGODB_URI',
    'JWT_SECRET',
    'NODE_ENV'
];

for (const envVar of requiredEnvVars) {
    if (!process.env[envVar]) {
        throw new Error(`Missing required environment variable: ${envVar}`);
    }
}

module.exports = {
    port: process.env.PORT,
    mongoUri: process.env.MONGODB_URI,
    jwtSecret: process.env.JWT_SECRET,
    nodeEnv: process.env.NODE_ENV,
    // Add more as needed
};
```

## Configuration Management

### Centralized Config

```javascript
// config/index.js
require('dotenv').config();

const config = {
    // Server
    port: process.env.PORT || 5000,
    nodeEnv: process.env.NODE_ENV || 'development',

    // Database
    mongo: {
        uri: process.env.MONGODB_URI || 'mongodb://localhost:27017/mern-app',
        options: {
            useNewUrlParser: true,
            useUnifiedTopology: true
        }
    },

    // JWT
    jwt: {
        secret: process.env.JWT_SECRET || 'default_secret_change_in_production',
        expiresIn: process.env.JWT_EXPIRES_IN || '30d'
    },

    // CORS
    cors: {
        origin: process.env.ALLOWED_ORIGINS?.split(',') || '*',
        credentials: process.env.CORS_CREDENTIALS === 'true'
    },

    // Email (for future use)
    email: {
        host: process.env.EMAIL_HOST,
        port: process.env.EMAIL_PORT,
        user: process.env.EMAIL_USER,
        password: process.env.EMAIL_PASSWORD
    }
};

// Validate in production
if (config.nodeEnv === 'production') {
    if (config.jwt.secret === 'default_secret_change_in_production') {
        throw new Error('JWT_SECRET must be set in production');
    }
}

module.exports = config;
```

### Using the Config

```javascript
// app.js
const config = require('./config');
const express = require('express');
const cors = require('cors');

const app = express();

// Use config values
app.use(cors(config.cors));
app.listen(config.port, () => {
    console.log(`Server running in ${config.nodeEnv} mode on port ${config.port}`);
});
```

## Environment-Specific Configuration

### Different .env Files

```bash
# .env.development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/dev-app
NODE_ENV=development
```

```bash
# .env.production
PORT=8080
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/prod-app
NODE_ENV=production
```

### Loading Environment-Specific Files

```javascript
// server.js
const dotenv = require('dotenv');
const path = require('path');

// Load base .env
dotenv.config({ path: '.env' });

// Load environment-specific .env (overrides base)
const envPath = path.resolve(__dirname, `.env.${process.env.NODE_ENV}`);
dotenv.config({ path: envPath, override: true });
```

## Security Best Practices

### 1. Use Strong Secrets

```javascript
// Generate a strong secret
const crypto = require('crypto');
const secret = crypto.randomBytes(32).toString('hex');
console.log(secret); // Use this in your .env
```

### 2. Limit Access

```bash
# Set restrictive permissions on .env file
chmod 600 .env
```

### 3. Use Secret Management Services

For production, consider using:
- AWS Secrets Manager
- Azure Key Vault
- Google Cloud Secret Manager
- HashiCorp Vault

### 4. Encrypt Sensitive Data

```javascript
const crypto = require('crypto');

const algorithm = 'aes-256-cbc';
const key = crypto.scryptSync(process.env.ENCRYPTION_KEY, 'salt', 32);

function encrypt(text) {
    const iv = crypto.randomBytes(16);
    const cipher = crypto.createCipheriv(algorithm, key, iv);
    let encrypted = cipher.update(text, 'utf8', 'hex');
    encrypted += cipher.final('hex');
    return iv.toString('hex') + ':' + encrypted;
}

function decrypt(text) {
    const parts = text.split(':');
    const iv = Buffer.from(parts.shift(), 'hex');
    const encrypted = parts.join(':');
    const decipher = crypto.createDecipheriv(algorithm, key, iv);
    let decrypted = decipher.update(encrypted, 'hex', 'utf8');
    decrypted += decipher.final('utf8');
    return decrypted;
}
```

## Complete Example

### .env File

```env
# Server
PORT=5000
NODE_ENV=development
HOST=localhost

# Database
MONGODB_URI=mongodb://localhost:27017/mern-app
MONGODB_TEST_URI=mongodb://localhost:27017/mern-app-test

# JWT
JWT_SECRET=your_super_secret_jwt_key_change_this
JWT_EXPIRES_IN=30d

# CORS
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:3001

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Email (optional)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password
```

### config/index.js

```javascript
require('dotenv').config();

module.exports = {
    server: {
        port: parseInt(process.env.PORT) || 5000,
        host: process.env.HOST || 'localhost',
        env: process.env.NODE_ENV || 'development'
    },

    database: {
        uri: process.env.MONGODB_URI,
        testUri: process.env.MONGODB_TEST_URI,
        options: {
            useNewUrlParser: true,
            useUnifiedTopology: true
        }
    },

    jwt: {
        secret: process.env.JWT_SECRET,
        expiresIn: process.env.JWT_EXPIRES_IN || '30d'
    },

    cors: {
        origin: process.env.ALLOWED_ORIGINS?.split(',') || '*',
        credentials: true
    },

    rateLimit: {
        windowMs: parseInt(process.env.RATE_LIMIT_WINDOW_MS) || 15 * 60 * 1000,
        max: parseInt(process.env.RATE_LIMIT_MAX_REQUESTS) || 100
    },

    email: {
        host: process.env.EMAIL_HOST,
        port: parseInt(process.env.EMAIL_PORT),
        user: process.env.EMAIL_USER,
        password: process.env.EMAIL_PASSWORD
    }
};
```

## Key Takeaways

- Use environment variables for sensitive data and configuration
- Never commit .env files to version control
- Create .env.example as a template
- Validate required environment variables on startup
- Use different .env files for different environments
- Use strong, randomly generated secrets
- Consider using secret management services in production
- Centralize configuration in a config module
- Set restrictive file permissions on .env files
- Use dotenv package to load environment variables