# React Introduction

## What is React?

React is a JavaScript library for building user interfaces, developed and maintained by Meta (formerly Facebook). It allows developers to create reusable UI components and efficiently update the DOM when data changes.

## Why React?

### 1. Component-Based Architecture

React applications are built using reusable components that manage their own state and props:

```javascript
// A simple Button component
function Button({ label, onClick }) {
    return <button onClick={onClick}>{label}</button>;
}

// Reuse the component
<Button label="Submit" onClick={handleSubmit} />
<Button label="Cancel" onClick={handleCancel} />
```

### 2. Virtual DOM for Performance

React uses a Virtual DOM to optimize updates:

```
Traditional DOM:
Data Change → Direct DOM Update → Browser Repaint (slow)

React Virtual DOM:
Data Change → Virtual DOM Update → Diffing → Minimal DOM Update → Browser Repaint (fast)
```

### 3. Unidirectional Data Flow

Data flows in one direction (parent to child), making debugging easier:

```javascript
// Parent passes data to child via props
function Parent() {
    const [name, setName] = useState('Alice');
    return <Child name={name} />;
}

function Child({ name }) {
    return <p>Hello, {name}!</p>;
}
```

### 4. JSX Syntax

JSX allows writing HTML-like code directly in JavaScript:

```javascript
// JSX
const element = <h1 className="greeting">Hello, world!</h1>;

// Without JSX (what it compiles to)
const element = React.createElement('h1', { className: 'greeting' }, 'Hello, world!');
```

## Single Page Applications (SPA)

A Single Page Application loads a single HTML page and dynamically updates content as the user interacts with the app.

### Traditional Multi-Page App vs SPA

```
Traditional Multi-Page App:
User clicks link → Full page reload → New HTML from server → Browser renders

Single Page App:
User clicks link → JavaScript intercepts → Fetch data (if needed) → Update DOM
```

### Benefits of SPAs

- Faster navigation (no full page reloads)
- Smoother user experience
- Reduced server load
- Can work offline with proper caching

### Challenges of SPAs

- Initial load can be slower
- SEO requires special handling (SSR/SSG)
- Browser history management needed

## Setting Up React

### Option 1: Create React App (CRA)

```bash
# Create a new React app
npx create-react-app my-app

# Navigate to project
cd my-app

# Start development server
npm start
```

Project structure:
```
my-app/
├── public/
│   ├── index.html
│   └── favicon.ico
├── src/
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── package.json
└── README.md
```

### Option 2: Vite (Faster Alternative)

```bash
# Create a new React app with Vite
npm create vite@latest my-app -- --template react

# Navigate to project
cd my-app

# Install dependencies
npm install

# Start development server
npm run dev
```

## Your First React App

### index.js (Entry Point)

```javascript
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import './index.css';

// Find the root element in HTML
const root = ReactDOM.createRoot(document.getElementById('root'));

// Render the App component
root.render(
    <React.StrictMode>
        <App />
    </React.StrictMode>
);
```

### App.js (Main Component)

```javascript
import React from 'react';

function App() {
    return (
        <div className="App">
            <h1>Welcome to My React App!</h1>
            <p>This is my first React application.</p>
        </div>
    );
}

export default App;
```

### index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>My React App</title>
</head>
<body>
    <div id="root"></div>
</body>
</html>
```

## JSX Deep Dive

### JSX Rules

1. **Return a single parent element**

```javascript
// ❌ Wrong - multiple root elements
function App() {
    return (
        <h1>Hello</h1>
        <p>World</p>
    );
}

// ✅ Correct - wrapped in a div
function App() {
    return (
        <div>
            <h1>Hello</h1>
            <p>World</p>
        </div>
    );
}

// ✅ Also correct - using Fragment
function App() {
    return (
        <>
            <h1>Hello</h1>
            <p>World</p>
        </>
    );
}
```

2. **Close all tags**

```javascript
// ❌ Wrong - unclosed tags
<img src="logo.png">
<input type="text">

// ✅ Correct - self-closing tags
<img src="logo.png" />
<input type="text" />
```

3. **Use className instead of class**

```javascript
// ❌ Wrong
<div class="container">Hello</div>

// ✅ Correct
<div className="container">Hello</div>
```

4. **JavaScript expressions in curly braces**

```javascript
function App() {
    const name = 'Alice';
    const age = 25;
    const isLoggedIn = true;

    return (
        <div>
            <h1>{name}</h1>
            <p>Age: {age}</p>
            <p>Next year: {age + 1}</p>
            {isLoggedIn && <p>Welcome back!</p>}
        </div>
    );
}
```

### JSX vs HTML Differences

| HTML | JSX |
|------|-----|
| `class` | `className` |
| `for` | `htmlFor` |
| `tabindex` | `tabIndex` |
| `onclick` | `onClick` |
| `onchange` | `onChange` |
| `style="color: red"` | `style={{ color: 'red' }}` |
| `<!-- comment -->` | `{/* comment */}` |

## Components

### Functional Components (Modern Approach)

```javascript
// Simple functional component
function Welcome(props) {
    return <h1>Hello, {props.name}!</h1>;
}

// Arrow function syntax
const Welcome = (props) => {
    return <h1>Hello, {props.name}!</h1>;
};

// Implicit return (concise)
const Welcome = (props) => <h1>Hello, {props.name}!</h1>;
```

### Component Composition

```javascript
function App() {
    return (
        <div>
            <Header />
            <MainContent />
            <Footer />
        </div>
    );
}

function Header() {
    return <header><h1>My Website</h1></header>;
}

function MainContent() {
    return <main><p>Welcome to my site!</p></main>;
}

function Footer() {
    return <footer><p>© 2024 My Website</p></footer>;
}
```

## Props (Properties)

Props are how components pass data to each other:

```javascript
// Parent component
function App() {
    return (
        <div>
            <User name="Alice" age={25} />
            <User name="Bob" age={30} />
        </div>
    );
}

// Child component receiving props
function User({ name, age }) {
    return (
        <div>
            <h2>{name}</h2>
            <p>Age: {age}</p>
        </div>
    );
}
```

### Props are Read-Only

```javascript
function User(props) {
    // ❌ Never modify props
    // props.name = 'Bob'; // This will cause an error!

    // ✅ Use props to render
    return <h1>{props.name}</h1>;
}
```

## Complete Example: Profile Card

```javascript
import React from 'react';

// ProfileCard component
function ProfileCard({ name, role, avatar, bio }) {
    return (
        <div className="profile-card">
            <img src={avatar} alt={name} className="avatar" />
            <h2>{name}</h2>
            <p className="role">{role}</p>
            <p className="bio">{bio}</p>
        </div>
    );
}

// Main App component
function App() {
    return (
        <div className="app">
            <h1>Team Members</h1>
            <div className="cards-container">
                <ProfileCard
                    name="Alice Johnson"
                    role="Frontend Developer"
                    avatar="https://example.com/alice.jpg"
                    bio="Passionate about React and UI design."
                />
                <ProfileCard
                    name="Bob Smith"
                    role="Backend Developer"
                    avatar="https://example.com/bob.jpg"
                    bio="Loves building APIs and databases."
                />
                <ProfileCard
                    name="Carol White"
                    role="Full Stack Developer"
                    avatar="https://example.com/carol.jpg"
                    bio="Enjoys working with the entire stack."
                />
            </div>
        </div>
    );
}

export default App;
```

## Key Takeaways

- **React** is a JavaScript library for building UIs with components
- **Components** are reusable, self-contained pieces of UI
- **JSX** is a syntax extension that looks like HTML but works with JavaScript
- **Props** are used to pass data from parent to child components
- **Virtual DOM** makes React efficient by minimizing DOM updates
- **SPA** (Single Page Application) loads once and updates dynamically
- **Create React App** or **Vite** are popular ways to set up React projects
- Components should be pure functions that don't modify their props
- Always return a single parent element (or Fragment) from components
- Use `className` instead of `class` in JSX
- JavaScript expressions go inside curly braces `{}` in JSX