# Day 2: JSX + Components

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Understand JSX syntax and how it differs from HTML
- Write JSX expressions and embed JavaScript
- Create functional components
- Pass and use props in components
- Build reusable components like Header and Footer
- Understand component composition

---

## 📝 What is JSX?

### Introduction to JSX

**JSX** stands for JavaScript XML. It's a syntax extension for JavaScript that allows you to write HTML-like code in your JavaScript files.

### Why JSX?

- **Familiar Syntax**: Looks like HTML, easy to learn
- **Component Structure**: Visual representation of UI structure
- **Type Safety**: Catches errors during development
- **Tooling Support**: Great IDE support with autocomplete

### JSX vs HTML

| JSX | HTML |
|-----|------|
| `className` instead of `class` | `class` |
| Self-closing tags must be closed: `<img />` | `<img>` is valid |
| All attributes in camelCase | kebab-case for some |
| JavaScript expressions in `{}` | No JavaScript support |

---

## 🔤 JSX Syntax Fundamentals

### 1. Basic JSX Elements

```jsx
// JSX element
const element = <h1>Hello, React!</h1>;

// Multiple elements need a wrapper
const elements = (
  <div>
    <h1>Title</h1>
    <p>Paragraph</p>
  </div>
);
```

### 2. JavaScript Expressions in JSX

Embed any JavaScript expression using curly braces `{}`:

```jsx
const name = "John";
const age = 25;
const isLoggedIn = true;

function App() {
  return (
    <div>
      <h1>Hello, {name}!</h1>
      <p>You are {age} years old</p>
      <p>Status: {isLoggedIn ? "Logged in" : "Logged out"}</p>
      <p>Next year: {age + 1}</p>
    </div>
  );
}
```

### 3. JSX Attributes

```jsx
const imageUrl = "https://example.com/image.jpg";
const altText = "Example image";

function App() {
  return (
    <div>
      {/* String attributes */}
      <img src="image.jpg" alt="Description" />
      
      {/* Dynamic attributes */}
      <img src={imageUrl} alt={altText} />
      
      {/* Boolean attributes */}
      <button disabled={false}>Click me</button>
      <input required={true} />
      
      {/* Special attributes */}
      <div className="container"> {/* not 'class' */}
        <label htmlFor="email">Email:</label> {/* not 'for' */}
      </div>
    </div>
  );
}
```

### 4. Conditional Rendering in JSX

```jsx
const user = { name: "Alice", age: 30 };
const isLoading = false;

function App() {
  return (
    <div>
      {/* Ternary operator */}
      {user ? <p>Welcome, {user.name}!</p> : <p>Please login</p>}
      
      {/* Logical AND for conditional rendering */}
      {isLoading && <p>Loading...</p>}
      
      {/* Multiple conditions */}
      {user.age >= 18 ? (
        <p>You can vote</p>
      ) : user.age >= 16 ? (
        <p>You can drive</p>
      ) : (
        <p>You're too young</p>
      )}
    </div>
  );
}
```

### 5. Styling in JSX

```jsx
function App() {
  // Inline styles (camelCase)
  const headerStyle = {
    color: 'white',
    backgroundColor: 'blue',
    padding: '10px',
    fontSize: '24px'
  };

  return (
    <div>
      {/* Inline styles */}
      <h1 style={headerStyle}>Styled Header</h1>
      
      {/* Direct inline style */}
      <p style={{ color: 'red', fontWeight: 'bold' }}>
        Red text
      </p>
      
      {/* CSS classes */}
      <div className="container">
        <p className="text-primary">Primary text</p>
      </div>
    </div>
  );
}
```

---

## 🧩 Functional Components

### What are Components?

Components are the building blocks of React applications. They are reusable, self-contained pieces of UI.

### Functional Component Syntax

```jsx
// Functional component (recommended)
function Welcome() {
  return <h1>Hello, World!</h1>;
}

// Arrow function component
const Welcome = () => {
  return <h1>Hello, World!</h1>;
};

// Concise arrow function (single return)
const Welcome = () => <h1>Hello, World!</h1>;
```

### Component Rules

1. **Name must start with uppercase letter**
2. **Must return JSX or `null`**
3. **Can only return one root element** (or Fragment)

```jsx
// ❌ Wrong - multiple root elements
function BadComponent() {
  return (
    <h1>Title</h1>
    <p>Content</p>
  );
}

// ✅ Correct - single root element
function GoodComponent() {
  return (
    <div>
      <h1>Title</h1>
      <p>Content</p>
    </div>
  );
}

// ✅ Correct - using Fragment
function GoodComponent() {
  return (
    <>
      <h1>Title</h1>
      <p>Content</p>
    </>
  );
}
```

### Using Components

```jsx
// Define components
function Header() {
  return <header>My Website</header>;
}

function Footer() {
  return <footer>© 2024 My Website</footer>;
}

// Use components
function App() {
  return (
    <div>
      <Header />
      <main>
        <h1>Main Content</h1>
        <p>Welcome to my website!</p>
      </main>
      <Footer />
    </div>
  );
}
```

---

## 📦 Props (Properties)

### What are Props?

**Props** are arguments passed into React components. They are used to pass data from parent to child components.

### Passing Props

```jsx
// Parent component passing props
function App() {
  return (
    <div>
      <Welcome name="Alice" age={25} />
      <Welcome name="Bob" age={30} />
      <UserCard 
        name="Charlie" 
        email="charlie@example.com" 
        isActive={true}
      />
    </div>
  );
}
```

### Receiving Props

```jsx
// Receiving props as parameters
function Welcome(props) {
  return (
    <div>
      <h1>Hello, {props.name}!</h1>
      <p>You are {props.age} years old</p>
    </div>
  );
}

// Using destructuring (recommended)
function Welcome({ name, age }) {
  return (
    <div>
      <h1>Hello, {name}!</h1>
      <p>You are {age} years old</p>
    </div>
  );
}

// With default values
function Welcome({ name = "Guest", age = 0 }) {
  return (
    <div>
      <h1>Hello, {name}!</h1>
      <p>You are {age} years old</p>
    </div>
  );
}
```

### Props are Read-Only

```jsx
// ❌ Wrong - trying to modify props
function Welcome({ name }) {
  name = name.toUpperCase(); // Error! Props are read-only
  return <h1>Hello, {name}!</h1>;
}

// ✅ Correct - create a new variable
function Welcome({ name }) {
  const displayName = name.toUpperCase();
  return <h1>Hello, {displayName}!</h1>;
}
```

---

## 🏗️ Building Reusable Components

### Header Component

```jsx
// Header.jsx
import './Header.css';

function Header({ title, subtitle, navItems = [] }) {
  return (
    <header className="header">
      <div className="header-content">
        <div className="header-text">
          <h1 className="header-title">{title}</h1>
          {subtitle && <p className="header-subtitle">{subtitle}</p>}
        </div>
        <nav className="header-nav">
          <ul className="nav-list">
            {navItems.map((item, index) => (
              <li key={index}>
                <a href={item.href} className="nav-link">
                  {item.text}
                </a>
              </li>
            ))}
          </ul>
        </nav>
      </div>
    </header>
  );
}

export default Header;
```

```css
/* Header.css */
.header {
  background-color: #2c3e50;
  color: white;
  padding: 1rem 0;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.header-title {
  margin: 0;
  font-size: 1.5rem;
}

.header-subtitle {
  margin: 0.25rem 0 0 0;
  opacity: 0.8;
  font-size: 0.9rem;
}

.nav-list {
  display: flex;
  list-style: none;
  margin: 0;
  padding: 0;
  gap: 1rem;
}

.nav-link {
  color: white;
  text-decoration: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  transition: background-color 0.3s;
}

.nav-link:hover {
  background-color: rgba(255,255,255,0.1);
}
```

### Footer Component

```jsx
// Footer.jsx
import './Footer.css';

function Footer({ 
  copyright, 
  socialLinks = [], 
  footerText = "All rights reserved" 
}) {
  const currentYear = new Date().getFullYear();
  
  return (
    <footer className="footer">
      <div className="footer-content">
        <div className="footer-section">
          <p className="footer-text">
            © {currentYear} {copyright}. {footerText}
          </p>
        </div>
        {socialLinks.length > 0 && (
          <div className="footer-section">
            <div className="social-links">
              {socialLinks.map((link, index) => (
                <a 
                  key={index}
                  href={link.url}
                  target="_blank"
                  rel="noopener noreferrer"
                  className="social-link"
                  aria-label={link.name}
                >
                  {link.icon}
                </a>
              ))}
            </div>
          </div>
        )}
      </div>
    </footer>
  );
}

export default Footer;
```

```css
/* Footer.css */
.footer {
  background-color: #34495e;
  color: white;
  padding: 2rem 0;
  margin-top: auto;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}

.footer-text {
  margin: 0;
  opacity: 0.9;
}

.social-links {
  display: flex;
  gap: 1rem;
}

.social-link {
  color: white;
  font-size: 1.2rem;
  transition: opacity 0.3s;
}

.social-link:hover {
  opacity: 0.8;
}
```

---

## 🔧 Component Composition

### Composing Components Together

```jsx
// App.jsx
import Header from './components/Header';
import Footer from './components/Footer';
import MainContent from './components/MainContent';
import Sidebar from './components/Sidebar';

function App() {
  const navItems = [
    { text: 'Home', href: '#home' },
    { text: 'About', href: '#about' },
    { text: 'Services', href: '#services' },
    { text: 'Contact', href: '#contact' }
  ];

  const socialLinks = [
    { name: 'Twitter', url: 'https://twitter.com', icon: '🐦' },
    { name: 'GitHub', url: 'https://github.com', icon: '🐙' },
    { name: 'LinkedIn', url: 'https://linkedin.com', icon: '💼' }
  ];

  return (
    <div className="app">
      <Header 
        title="My Awesome Website"
        subtitle="Building amazing things with React"
        navItems={navItems}
      />
      
      <div className="main-layout">
        <MainContent />
        <Sidebar />
      </div>
      
      <Footer 
        copyright="My Company"
        socialLinks={socialLinks}
        footerText="Built with ❤️ and React"
      />
    </div>
  );
}

export default App;
```

### Component Reusability Example

```jsx
// Card.jsx
import './Card.css';

function Card({ title, content, footer, variant = 'default' }) {
  return (
    <div className={`card card--${variant}`}>
      {title && (
        <div className="card-header">
          <h3 className="card-title">{title}</h3>
        </div>
      )}
      <div className="card-body">
        {content}
      </div>
      {footer && (
        <div className="card-footer">
          {footer}
        </div>
      )}
    </div>
  );
}

export default Card;
```

```jsx
// Using the Card component
function Dashboard() {
  return (
    <div className="dashboard">
      <Card 
        title="User Stats"
        content={
          <div>
            <p>Total Users: 1,234</p>
            <p>Active Today: 456</p>
          </div>
        }
        footer={<button>View Details</button>}
      />
      
      <Card 
        title="Recent Activity"
        content={
          <ul>
            <li>User John logged in</li>
            <li>New order #1234</li>
            <li>Server backup completed</li>
          </ul>
        }
        variant="highlight"
      />
    </div>
  );
}
```

---

## 💡 Best Practices

### 1. **Component Naming**
- Use descriptive, PascalCase names
- Name components based on what they do
- Keep names concise but meaningful

```jsx
// ✅ Good
function UserProfileCard() { ... }
function NavigationMenu() { ... }

// ❌ Avoid
function Component1() { ... }
function Stuff() { ... }
```

### 2. **Props Design**
- Use descriptive prop names
- Provide default values when appropriate
- Keep props minimal and focused

```jsx
// ✅ Good
function UserCard({ name, email, avatar, isActive }) { ... }

// ❌ Too many props
function UserCard({ 
  firstName, lastName, email, phone, address, 
  avatar, isActive, createdAt, lastLogin, role 
}) { ... }
```

### 3. **File Organization**
```
src/
├── components/
│   ├── common/
│   │   ├── Button/
│   │   │   ├── Button.jsx
│   │   │   └── Button.css
│   │   └── Card/
│   │       ├── Card.jsx
│   │       └── Card.css
│   ├── layout/
│   │   ├── Header/
│   │   └── Footer/
│   └── features/
│       └── UserProfile/
├── pages/
└── App.jsx
```

### 4. **JSX Guidelines**
- Keep JSX readable and well-formatted
- Use parentheses for multi-line JSX
- Extract complex logic into variables

```jsx
// ✅ Good
function UserList({ users }) {
  const userListItems = users.map(user => (
    <li key={user.id}>
      {user.name} - {user.email}
    </li>
  ));

  return (
    <div>
      <h2>Users</h2>
      <ul>
        {userListItems}
      </ul>
    </div>
  );
}
```

---

## 🎯 Summary

Today you learned:
- **JSX Syntax**: How to write HTML-like code in JavaScript
- **JavaScript Expressions**: Embedding dynamic content with `{}`  
- **Functional Components**: Creating reusable UI components
- **Props**: Passing data between components
- **Component Composition**: Building complex UIs from simple components
- **Reusable Components**: Creating Header and Footer components

---

## ✅ Checklists

- [ ] I understand JSX syntax and how it differs from HTML
- [ ] I can embed JavaScript expressions in JSX using curly braces
- [ ] I know the difference between `className` and `class` in JSX
- [ ] I can create functional components with proper syntax
- [ ] I understand that components must start with uppercase letters
- [ ] I can pass props from parent to child components
- [ ] I can receive and use props in components (including destructuring)
- [ ] I understand that props are read-only
- [ ] I created a reusable Header component with props
- [ ] I created a reusable Footer component with props
- [ ] I can compose multiple components together
- [ ] I understand component best practices and file organization
- [ ] I'm ready to learn about state and events tomorrow

---

## 🚀 Next Up

Tomorrow we'll dive into **State and Events** - making components interactive! You'll learn:
- The `useState` hook for managing component state
- Handling user events (clicks, inputs, etc.)
- The `useEffect` hook for side effects
- State management with Zustand
- The `useRef` hook for DOM references
- Creating custom hooks

Get ready to make your components come alive! 🎉
