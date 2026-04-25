# Full MERN Stack Roadmap

---

# Month 1: Foundations (Weeks 1–4)

## Week 1: Introduction + Setup + Git

### **Day 1: Web Basics + MERN Overview**

- What is web development (frontend vs backend)

- What is the MERN stack:
  
  - Node.js
  
  - React.js
  
  - Express.js
  
  - MongoDB

- How the internet works (HTTP, request/response)

---

### **Day 2: Environment Setup**

- Install:
  
  - Node.js
  
  - Visual Studio Code
  
  - Git

  - MongoDB

- Learn:
  
  - Terminal basics (cd, mkdir, ls)
  
  - VS Code extensions (e.g., Prettier, Live Server)

---

### **Day 3: Git Basics**

- What is version control

- Create GitHub account:
  
  - GitHub

- Git commands:
  
  - init, add, commit, status, log

---

### **Day 4: GitHub + Practice**

- Push code to GitHub

- Learn:
  
  - clone
  
  - pull
  
  - push

- Understand README.md

---

## Week 2: HTML

### **Day 1: HTML Basics**

- Structure of HTML page

- Tags: html, head, body

- Headings, paragraphs

- Text formatting: **bold**, *italic*, <u>underline</u>

- Line breaks and horizontal rules

---

### **Day 2: Links, Images, Lists**

- `<a>`, `<img>`

- Ordered & unordered lists

- `<span>`, `<div>`

- Tables: `<table>`, `<tr>`, `<td>`, `<th>`

---

### **Day 3: Forms**

- Inputs (text, email, password)

- Textarea

- Checkbox

- Radio buttons

- Select dropdown

- Buttons

- Form submission basics

---

### **Day 4: Semantic HTML**

- header, footer, section

#### **Project:**
- **Complete User Authentication Flow**: Build a multi-page user authentication system including:
  - Landing page with semantic header, main content sections, and footer
  - Signup page with registration form using semantic HTML5 elements
  - Login page with proper semantic structure and accessibility
  - Welcome dashboard page after successful authentication


---

## Week 3: CSS + Bootstrap

### **Day 1: CSS Fundamentals**

- CSS syntax and rule structure
- Selectors (element, class, ID, attribute, pseudo-classes)
- Colors, fonts, and text properties
- Inline, internal, and external CSS
- Basic styling (backgrounds, borders, shadows)


---

### **Day 2: CSS Layout & Positioning**

- Box model (margin, padding, border, content)
- Display properties (block, inline, inline-block, none)
- Positioning (static, relative, absolute, fixed, sticky)
- Flexbox fundamentals (container, items, direction, wrap)
- CSS Grid basics
- Media queries and responsive design
- Z-index and stacking context


---

### **Day 3: Bootstrap Introduction & Grid**

- Bootstrap installation (CDN)
- Bootstrap utility classes
- Responsive breakpoints and containers
- Grid system (rows, columns, offsets)
- Flexbox utilities
- Responsive design with Bootstrap classes
- Basic Bootstrap components overview


---

### **Day 4: Bootstrap Project**

**Project: Responsive Portfolio Website**

Build a complete responsive portfolio website using Bootstrap that showcases your HTML, CSS, and Bootstrap skills learned throughout the week.

**Project Requirements:**
- Create a responsive navigation bar with mobile menu toggle
- Design a hero section with call-to-action buttons
- Build an "About Me" section with cards and badges
- Create a "Skills" section using progress bars and badges
- Design a "Projects" gallery using cards and modals
- Add a "Contact" section with a functional form
- Implement smooth scrolling navigation
- Add tooltips and popovers for enhanced UX
- Ensure full responsiveness across all device sizes
- Include custom CSS overrides for personal branding

**Deliverables:**
- Fully functional portfolio website
- Clean, semantic HTML5 structure
- Responsive Bootstrap grid layout
- Interactive components (modals, tooltips, etc.)
- Custom CSS styling for unique design
- Mobile-first responsive design


---

## Week 4: JavaScript (Part 1)

### **Day 1: JavaScript Basics**

- Variables (let, const)

- Data types

- Operators: `+`, `-`, `*`, `/`, `%`, `==`, `===`, `!=`, `!==`, `>`, `<`, `>=`, `<=`, `&&`, `||`, `!`, `++`, `--`, `?:`

---

### **Day 2: Functions + Conditions**

- Functions

- if/else

- switch


---

### **Day 3: Arrays + Objects**

- Arrays methods (map, push, slice, splice, etc.)

- Objects & JSON


---

### **Day 4: DOM Basics**

- What is DOM

- Selecting elements

- Events (click, input)


---

# Month 2: JavaScript → React → Backend Basics

---

## Week 5: Advanced JavaScript + ES6

### **Day 1: ES6 Fundamentals**

- let vs const vs var (deep understanding)

- Arrow functions

- Template literals

- Destructuring (arrays & objects)

- Spread & rest operators

- Default parameters


---

### **Day 2: Asynchronous JavaScript**

- What is async programming

- Callbacks

- Promises

- async/await

- Fetch API basics


---

### **Day 3: Advanced DOM Manipulation**

- Create elements dynamically

- Event listeners

- Event delegation


---

### **Day 4: Mini Project (Vanilla JS)**

👉 Build:

- To-Do List App (no frameworks)

Features:

- Add task

- Delete task

- Mark complete

---

## Week 6: React Fundamentals

### **Day 1: React Introduction**

- What is React

- SPA (Single Page Application)

- Virtual DOM concept

- Install React using:
  
  - Vite or Create React App

- Run your first React app


---

### **Day 2: JSX + Components**

- JSX syntax

- Functional components

- Props

- Create:
  
  - Header component
  
  - Footer component


---

### **Day 3: State + Events**

- useState hook

- Handling events

- useEffect hook (for side effects)

- zustand (for state management)

- useRef hook (for DOM references)

- Custom hooks basics


---

### **Day 4: Lists + Conditional Rendering**

- Rendering lists with `.map()`

- Conditional UI

- Mock data concept


---

## Week 7: React Core + API Integration

### **Day 1: React Router**

- Install react-router-dom

- Basic routing (Route, Link, Navigate)

- Create multiple pages

- Protected routes basics


---

### **Day 2: Forms + Controlled Components**

- Form handling in React

- Controlled vs uncontrolled components

- Form validation


---

### **Day 3: useEffect + API Calls**

- useEffect hook

- Fetching APIs in React

- axios


---

### **Day 4: Mini Project (React App)**

Build:

- Portfolio Website

Features:

- Personal introduction

- Projects showcase

- Skills section

- Contact form

- Multiple pages with routing

---

## Week 8: Backend + Database (MongoDB)

---

### **Day 1: MongoDB Basics**

- What is MongoDB

- Collections & documents

- Create a database and collection (using mongosh)

### **Day 2: Node.js Basics and Mongoose**

- What is Node.js

- Modules

- npm basics

- mongoose


---

### **Day 3: Express.js**

- What is Express.js

- server creation

- Routing (GET, POST, PUT, DELETE)

- Create a basic server

- Build 2 routes:
  
  - `/`
  
  - `/api/users`

---

### **Day 4: Connect Backend to Database**

- Install mongoose

- Connect Node + MongoDB

- Create schema & model

- Build simple API:
  
- CRUD operation

---

# Month 3: Full MERN + Security + Final Project

---

## Week 9: Advanced Backend (Node + Express)

### **Day 1: Project Setup (Backend Structure)**

- Organize backend:
  
  - routes/
  
  - controllers/
  
  - models/

  - utils/

  - config/

  - middleware/

- MVC pattern basics

- Create a clean backend folder structure using:
  
  - Node.js
  
  - Express.js

---

### **Day 2: REST API Design**

- RESTful routes:
  
- GET, POST, PUT, DELETE

- Status codes (200, 404, 500, etc.)


- Build CRUD API:
  
- Create item
  
  - Get items
  
  - Update item
  
  - Delete item

---

### **Day 3: Middleware**

- What is middleware

- Types:
  
  - Logger
  
  - Error handler


- Create:
  
  - Custom logger middleware
  
  - Error handling middleware

---

### **Day 4: Environment + Config**

- Use `.env` file

- Install dotenv

- Secure sensitive data


- Store DB URI & PORT in env variables

---

## Week 10: Authentication + Full Integration

### **Day 1: Authentication Basics**

- What is authentication vs authorization

- Password hashing


- bcryptjs



- Hash user password before saving

---

### **Day 2: JWT Authentication**

- What is JWT

- Token-based authentication


- jsonwebtoken




- Generate token on login

- Protect routes

---

### **Day 3: Connect Frontend + Backend**

- Connect React to API

- Use fetch/axios


- Login/register UI connected to backend

---

### **Day 4: Full Auth Flow**

- Signup → Login → Dashboard

- Store token (localStorage)


- Build protected dashboard page

---

## Week 11: Web Security + Best Practices

### **Day 1: Common Attacks**

- XSS (Cross-Site Scripting)

- Injection attacks


- Learn how unsafe input affects apps

---

### **Day 2: Security Middleware**

- Use:
  
  - helmet
  
  - cors


- Secure your Express app

---

### **Day 3: Validation + Sanitization**

- Validate user input


- express-validator



- Validate signup form (email/password)

---

### **Day 4: Rate Limiting + Best Practices**

- Prevent abuse


- express-rate-limit



- Limit login attempts

---

## Week 12: Final Project (Full MERN App)

### **Day 1: Project Planning**

👉 Choose a project:

- Task Manager

- Blog App

- E-commerce (basic)

- Social app (simple)

- Job Portal

- Define:
  
  - Features
  
  - Pages
  
  - Database schema

---

### **Day 2: Backend Implementation**

- Build full API:
  
  - Auth routes
  
  - CRUD routes


- Test with Postman

---

### **Day 3: Frontend Implementation**

- Build UI using:
  
  - React


- Pages:
  
  - Login
  
  - Register
  
  - Dashboard

---

### **Day 4: Deployment + Polish 🚀**

- Deploy backend:
  
  - Render or Railway

- Deploy frontend:
  
  - Vercel


- Make your app live

- Share GitHub repo

---
