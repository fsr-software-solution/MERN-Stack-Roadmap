# How the Internet Works

## Overview

Understanding how the internet works is fundamental to web development. The internet is a global network of computers that communicate with each other using standardized protocols.

## Key Concepts

### HTTP (Hypertext Transfer Protocol)

HTTP is the foundation of data communication on the web. It defines how messages are formatted and transmitted.

- **Stateless Protocol** - Each request is independent
- **Client-Server Model** - Browser (client) requests, server responds
- **Methods** - GET, POST, PUT, DELETE, etc.

### Request/Response Cycle

```
1. Client sends HTTP Request
   ├── Request Line (method, URL, protocol)
   ├── Headers (metadata)
   └── Body (data for POST/PUT)

2. Server processes request

3. Server sends HTTP Response
   ├── Status Line (protocol, status code)
   ├── Headers (metadata)
   └── Body (HTML, JSON, etc.)
```

### Common HTTP Methods

| Method | Purpose | Example |
|--------|---------|---------|
| GET | Retrieve data | Fetch a web page |
| POST | Submit data | Submit a form |
| PUT | Update data | Update user profile |
| DELETE | Remove data | Delete a post |

### HTTP Status Codes

| Code | Meaning | Description |
|------|---------|-------------|
| 200 | OK | Request successful |
| 201 | Created | Resource created |
| 301 | Moved Permanently | URL redirected |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Authentication required |
| 404 | Not Found | Resource not found |
| 500 | Internal Server Error | Server error |

### URLs (Uniform Resource Locators)

A URL is the address of a resource on the internet.

```
https://www.example.com:8080/path/page?query=value#section
│      │                │     │           │           │
│      │                │     │           │           └─ Fragment
│      │                │     │           └─ Query String
│      │                │     └─ Path
│      │                └─ Port
│      └─ Domain Name
└─ Protocol
```

### DNS (Domain Name System)

DNS translates human-readable domain names to IP addresses.

```
User types: www.example.com
    ↓
DNS Lookup
    ↓
IP Address: 192.0.2.1
    ↓
Browser connects to server
```

## How MERN Apps Use HTTP

```
React Frontend (Browser)
    │
    │ Makes HTTP Requests (using fetch or axios)
    ↓
Express.js Backend (Node.js Server)
    │
    │ Processes requests, interacts with database
    ↓
MongoDB Database
    │
    │ Returns data
    ↓
Express.js sends HTTP Response (JSON)
    │
    ↓
React updates the UI
```

## Key Takeaways

- HTTP is the protocol for web communication
- Request/Response cycle is fundamental to web apps
- Status codes indicate request outcomes
- URLs identify resources on the internet
- MERN apps communicate via HTTP/REST APIs