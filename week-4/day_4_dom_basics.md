# Day 4: DOM Basics

## Introduction to the DOM

The Document Object Model (DOM) is a programming interface for web documents. It represents the structure of an HTML document as a tree of objects that can be manipulated with JavaScript. Think of the DOM as a bridge between your HTML and JavaScript - it allows your scripts to access and modify the content, structure, and style of your web pages.

### What is the DOM?

- **Tree Structure**: HTML elements are organized in a hierarchical tree
- **Object Representation**: Each HTML element becomes a JavaScript object
- **Dynamic Interface**: Allows real-time modification of web pages
- **Cross-browser Standard**: Works consistently across modern browsers

### Why Learn DOM Manipulation?

- **Create Interactive Websites**: Respond to user actions
- **Dynamic Content**: Update pages without reloading
- **Form Validation**: Check user input in real-time
- **Animations**: Create smooth visual effects
- **Single Page Applications**: Build modern web applications

---

## DOM Tree Structure

The DOM represents HTML as a tree of nodes:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My Page</title>
  </head>
  <body>
    <div id="container">
      <h1>Hello World</h1>
      <p class="intro">Welcome to JavaScript</p>
      <button id="btn">Click Me</button>
    </div>
  </body>
</html>
```

This creates a tree structure:
```
Document
├── html
    ├── head
    │   └── title
    │       └── "My Page"
    └── body
        └── div#container
            ├── h1
            │   └── "Hello World"
            ├── p.intro
            │   └── "Welcome to JavaScript"
            └── button#btn
                └── "Click Me"
```

### Node Types
- **Element Nodes**: HTML tags (`<div>`, `<p>`, etc.)
- **Text Nodes**: Text content inside elements
- **Attribute Nodes**: HTML attributes (`id`, `class`, etc.)
- **Document Node**: The root of the DOM tree

---

## Selecting DOM Elements

Before you can manipulate elements, you need to select them. JavaScript provides several methods for this.

### getElementById()
Selects a single element by its unique ID:

```html
<div id="main-content">This is the main content</div>
<button id="submit-btn">Submit</button>
```

```javascript
// Select elements by ID
const mainContent = document.getElementById('main-content');
const submitBtn = document.getElementById('submit-btn');

console.log(mainContent); // <div id="main-content">...</div>
console.log(mainContent.textContent); // "This is the main content"
```

### getElementsByClassName()
Selects all elements with a specific class name:

```html
<p class="highlight">First paragraph</p>
<p class="highlight">Second paragraph</p>
<div class="highlight">Highlighted div</div>
```

```javascript
// Returns HTMLCollection (array-like)
const highlighted = document.getElementsByClassName('highlight');
console.log(highlighted); // HTMLCollection with 3 elements
console.log(highlighted[0]); // First <p> element

// Convert to array for array methods
const highlightedArray = Array.from(highlighted);
highlightedArray.forEach(element => {
    console.log(element.textContent);
});
```

### getElementsByTagName()
Selects all elements with a specific tag name:

```html
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ul>
```

```javascript
const listItems = document.getElementsByTagName('li');
console.log(listItems.length); // 3
```

### querySelector() - Modern Approach
Uses CSS selector syntax to select the first matching element:

```html
<div id="container">
  <p class="text">First paragraph</p>
  <p class="text">Second paragraph</p>
  <button class="btn primary">Primary Button</button>
</div>
```

```javascript
// Select by ID
const container = document.querySelector('#container');

// Select by class
const firstText = document.querySelector('.text');

// Select by tag
const button = document.querySelector('button');

// Complex selectors
const primaryBtn = document.querySelector('.btn.primary');
const firstPInDiv = document.querySelector('div p');

console.log(primaryBtn); // <button class="btn primary">...</button>
```

### querySelectorAll() - Select Multiple Elements
Selects all elements matching a CSS selector:

```javascript
// Select all elements with class 'text'
const allTexts = document.querySelectorAll('.text');

// Select all list items
const allListItems = document.querySelectorAll('li');

// Select all buttons with class 'btn'
const allButtons = document.querySelectorAll('button.btn');

// Returns NodeList (can use forEach directly)
allTexts.forEach((element, index) => {
    console.log(`Element ${index}: ${element.textContent}`);
});
```

---

## Modifying Element Content

Once you've selected elements, you can modify their content and properties.

### textContent
Gets or sets the text content of an element:

```html
<p id="greeting">Hello, World!</p>
```

```javascript
const greeting = document.getElementById('greeting');

// Get text content
console.log(greeting.textContent); // "Hello, World!"

// Set text content
greeting.textContent = "Hello, JavaScript!";
```

### innerHTML
Gets or sets the HTML content of an element:

```html
<div id="content">
  <p>Original content</p>
</div>
```

```javascript
const content = document.getElementById('content');

// Get HTML content
console.log(content.innerHTML); // "<p>Original content</p>"

// Set HTML content
content.innerHTML = `
  <h2>New Content</h2>
  <p>This content was added with JavaScript!</p>
  <ul>
    <li>Item 1</li>
    <li>Item 2</li>
  </ul>
`;
```

⚠️ **Security Warning**: Be careful with `innerHTML` as it can lead to XSS attacks if used with user input.

### innerText vs textContent
```javascript
const element = document.querySelector('p');

// innerText is aware of CSS styling
// textContent gets all text including hidden

console.log(element.innerText); // "Visible text only"
console.log(element.textContent); // "All text including hidden"
```

---

## Modifying Element Attributes

### Getting and Setting Attributes
```html
<img id="profile-pic" src="default.jpg" alt="Profile Picture">
<a id="link" href="https://example.com">Visit Site</a>
```

```javascript
const img = document.getElementById('profile-pic');
const link = document.getElementById('link');

// Get attributes
console.log(img.src); // Full URL of image
console.log(img.alt); // "Profile Picture"
console.log(link.href); // Full URL

// Set attributes
img.src = 'new-profile.jpg';
img.alt = 'New Profile Picture';
link.href = 'https://newsite.com';

// Using getAttribute and setAttribute
const currentSrc = img.getAttribute('src');
img.setAttribute('src', 'another-image.jpg');
```

### Working with Classes
```html
<div id="box" class="container large">Content here</div>
```

```javascript
const box = document.getElementById('box');

// Get all classes
console.log(box.className); // "container large"

// Add class
box.classList.add('active');
// Now: "container large active"

// Remove class
box.classList.remove('large');
// Now: "container active"

// Toggle class (adds if not present, removes if present)
box.classList.toggle('highlight');

// Check if class exists
if (box.classList.contains('container')) {
    console.log('Box has container class');
}

// Replace class
box.classList.replace('active', 'inactive');
```

### Working with IDs
```javascript
const element = document.querySelector('div');

// Get ID
console.log(element.id); // "box"

// Set ID
element.id = 'new-box';
```

---

## Modifying Element Styles

### Inline Styles
```html
<div id="styled-box">Styled Box</div>
```

```javascript
const box = document.getElementById('styled-box');

// Set individual styles
box.style.color = 'white';
box.style.backgroundColor = 'blue';
box.style.fontSize = '20px';
box.style.padding = '10px';
box.style.borderRadius = '5px';

// Note: CSS properties with hyphens become camelCase
// background-color → backgroundColor
// font-size → fontSize
```

### CSS Classes for Styling (Recommended)
```css
/* In your CSS file */
.highlight {
    background-color: yellow;
    padding: 10px;
    border: 2px solid orange;
}

.error {
    color: red;
    border-color: red;
}

.success {
    color: green;
    border-color: green;
}
```

```javascript
const message = document.getElementById('message');

// Add highlight class
message.classList.add('highlight');

// Conditionally add classes based on state
function setMessage(type) {
    message.classList.remove('error', 'success');
    message.classList.add(type);
}

setMessage('success'); // Adds success class
```

---

## Creating and Removing Elements

### Creating New Elements
```javascript
// Create new elements
const newDiv = document.createElement('div');
const newParagraph = document.createElement('p');
const newButton = document.createElement('button');

// Set content and attributes
newDiv.textContent = 'New Division';
newParagraph.textContent = 'This is a new paragraph';
newButton.textContent = 'Click Me';
newButton.id = 'new-btn';

// Add styles
newDiv.style.padding = '10px';
newDiv.style.backgroundColor = 'lightblue';

// Append to DOM
document.body.appendChild(newDiv);
newDiv.appendChild(newParagraph);
newDiv.appendChild(newButton);
```

### Creating with HTML Template
```javascript
const container = document.getElementById('container');

// Create multiple elements efficiently
const htmlTemplate = `
  <div class="card">
    <h3>Card Title</h3>
    <p>Card content goes here...</p>
    <button class="card-btn">Learn More</button>
  </div>
`;

container.innerHTML += htmlTemplate;
```

### Removing Elements
```html
<div id="parent">
  <p id="remove-me">This will be removed</p>
  <p>This stays</p>
</div>
```

```javascript
const elementToRemove = document.getElementById('remove-me');

// Remove from DOM
elementToRemove.remove();

// Alternative: remove through parent
const parent = document.getElementById('parent');
parent.removeChild(elementToRemove);
```

### Replacing Elements
```javascript
const oldElement = document.getElementById('old-element');
const newElement = document.createElement('div');
newElement.textContent = 'New content';
newElement.id = 'new-element';

// Replace old element with new one
oldElement.parentNode.replaceChild(newElement, oldElement);
```

---

## Event Handling

Events are actions that occur in the browser, like clicks, key presses, or mouse movements. JavaScript can listen for and respond to these events.

### Click Events
```html
<button id="click-btn">Click Me!</button>
<p id="message">Click the button above</p>
```

```javascript
const button = document.getElementById('click-btn');
const message = document.getElementById('message');

// Add click event listener
button.addEventListener('click', function() {
    message.textContent = 'Button was clicked!';
    message.style.color = 'green';
});

// Using arrow function
button.addEventListener('click', () => {
    console.log('Button clicked!');
});
```

### Multiple Event Types
```html
<input type="text" id="input-field" placeholder="Type here...">
<div id="hover-area" style="width: 200px; height: 100px; background: lightblue;">
  Hover over me
</div>
```

```javascript
const inputField = document.getElementById('input-field');
const hoverArea = document.getElementById('hover-area');

// Input events
inputField.addEventListener('input', function(event) {
    console.log('Current value:', event.target.value);
});

inputField.addEventListener('focus', function() {
    this.style.backgroundColor = 'yellow';
});

inputField.addEventListener('blur', function() {
    this.style.backgroundColor = 'white';
});

// Mouse events
hoverArea.addEventListener('mouseenter', function() {
    this.textContent = 'Mouse entered!';
    this.style.backgroundColor = 'lightgreen';
});

hoverArea.addEventListener('mouseleave', function() {
    this.textContent = 'Hover over me';
    this.style.backgroundColor = 'lightblue';
});
```

### Event Object
Event handlers receive an event object with useful information:

```html
<button id="event-btn">Click for event info</button>
<div id="event-info"></div>
```

```javascript
const eventBtn = document.getElementById('event-btn');
const eventInfo = document.getElementById('event-info');

eventBtn.addEventListener('click', function(event) {
    console.log('Event object:', event);
    console.log('Target element:', event.target);
    console.log('Event type:', event.type);
    console.log('Mouse position:', event.clientX, event.clientY);
    
    eventInfo.innerHTML = `
        <p><strong>Event Type:</strong> ${event.type}</p>
        <p><strong>Target:</strong> ${event.target.tagName}</p>
        <p><strong>Mouse Position:</strong> (${event.clientX}, ${event.clientY})</p>
    `;
});
```

---

## Practical Examples

### Example 1: Interactive Counter
```html
<div id="counter-app">
  <h2>Counter App</h2>
  <p>Count: <span id="count">0</span></p>
  <button id="increment">+</button>
  <button id="decrement">-</button>
  <button id="reset">Reset</button>
</div>
```

```javascript
let count = 0;
const countDisplay = document.getElementById('count');
const incrementBtn = document.getElementById('increment');
const decrementBtn = document.getElementById('decrement');
const resetBtn = document.getElementById('reset');

function updateDisplay() {
    countDisplay.textContent = count;
    
    // Add visual feedback
    if (count > 0) {
        countDisplay.style.color = 'green';
    } else if (count < 0) {
        countDisplay.style.color = 'red';
    } else {
        countDisplay.style.color = 'black';
    }
}

incrementBtn.addEventListener('click', () => {
    count++;
    updateDisplay();
});

decrementBtn.addEventListener('click', () => {
    count--;
    updateDisplay();
});

resetBtn.addEventListener('click', () => {
    count = 0;
    updateDisplay();
});

// Initialize display
updateDisplay();
```

### Example 2: To-Do List
```html
<div id="todo-app">
  <h2>My To-Do List</h2>
  <div>
    <input type="text" id="todo-input" placeholder="Enter a task...">
    <button id="add-todo">Add Task</button>
  </div>
  <ul id="todo-list"></ul>
</div>
```

```javascript
const todoInput = document.getElementById('todo-input');
const addBtn = document.getElementById('add-todo');
const todoList = document.getElementById('todo-list');

let todos = [];

function renderTodos() {
    todoList.innerHTML = '';
    
    todos.forEach((todo, index) => {
        const li = document.createElement('li');
        li.textContent = todo.text;
        
        if (todo.completed) {
            li.style.textDecoration = 'line-through';
            li.style.color = 'gray';
        }
        
        // Toggle completion on click
        li.addEventListener('click', () => {
            todos[index].completed = !todos[index].completed;
            renderTodos();
        });
        
        // Delete button
        const deleteBtn = document.createElement('button');
        deleteBtn.textContent = 'Delete';
        deleteBtn.style.marginLeft = '10px';
        deleteBtn.addEventListener('click', (e) => {
            e.stopPropagation(); // Prevent li click
            todos.splice(index, 1);
            renderTodos();
        });
        
        li.appendChild(deleteBtn);
        todoList.appendChild(li);
    });
}

function addTodo() {
    const text = todoInput.value.trim();
    if (text) {
        todos.push({ text, completed: false });
        todoInput.value = '';
        renderTodos();
    }
}

addBtn.addEventListener('click', addTodo);
todoInput.addEventListener('keypress', (e) => {
    if (e.key === 'Enter') {
        addTodo();
    }
});

// Initial render
renderTodos();
```

### Example 3: Theme Switcher
```html
<div id="theme-switcher">
  <h2>Theme Switcher</h2>
  <button id="light-theme">Light Theme</button>
  <button id="dark-theme">Dark Theme</button>
  <button id="blue-theme">Blue Theme</button>
  
  <div id="content" class="theme-content">
    <p>This content changes theme based on your selection!</p>
    <button class="theme-btn">Sample Button</button>
  </div>
</div>
```

```css
/* CSS for themes */
.theme-content {
    padding: 20px;
    border-radius: 8px;
    transition: all 0.3s ease;
}

.theme-btn {
    padding: 10px 20px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    transition: all 0.3s ease;
}

.light-theme {
    background-color: white;
    color: black;
    border: 1px solid #ccc;
}

.light-theme .theme-btn {
    background-color: #f0f0f0;
    color: black;
}

.dark-theme {
    background-color: #333;
    color: white;
    border: 1px solid #555;
}

.dark-theme .theme-btn {
    background-color: #555;
    color: white;
}

.blue-theme {
    background-color: #e3f2fd;
    color: #1976d2;
    border: 1px solid #90caf9;
}

.blue-theme .theme-btn {
    background-color: #2196f3;
    color: white;
}
```

```javascript
const content = document.getElementById('content');
const lightBtn = document.getElementById('light-theme');
const darkBtn = document.getElementById('dark-theme');
const blueBtn = document.getElementById('blue-theme');

function setTheme(themeName) {
    // Remove all theme classes
    content.classList.remove('light-theme', 'dark-theme', 'blue-theme');
    
    // Add new theme class
    content.classList.add(themeName);
    
    // Store preference
    localStorage.setItem('selectedTheme', themeName);
}

// Add event listeners
lightBtn.addEventListener('click', () => setTheme('light-theme'));
darkBtn.addEventListener('click', () => setTheme('dark-theme'));
blueBtn.addEventListener('click', () => setTheme('blue-theme'));

// Load saved theme on page load
const savedTheme = localStorage.getItem('selectedTheme');
if (savedTheme) {
    setTheme(savedTheme);
} else {
    setTheme('light-theme'); // Default theme
}
```

---

## Best Practices

### 1. Use Meaningful IDs and Classes
```html
<!-- Good -->
<button id="submit-contact-form">Submit</button>
<div class="user-profile-card">...</div>

<!-- Bad -->
<button id="btn1">Submit</button>
<div class="div2">...</div>
```

### 2. Separate Concerns
```javascript
// Good - separate logic from presentation
function validateForm(formData) {
    // Validation logic
}

function showErrorMessage(message) {
    // UI logic
}

// Bad - mix concerns
function handleSubmit() {
    // validation + UI manipulation + data processing all mixed
}
```

### 3. Use Event Delegation for Dynamic Content
```javascript
// Good - event delegation
document.getElementById('parent-container').addEventListener('click', function(e) {
    if (e.target.classList.contains('dynamic-button')) {
        // Handle click for any dynamic button
    }
});

// Bad - adding listeners to each element
buttons.forEach(button => {
    button.addEventListener('click', handler); // Inefficient for many elements
});
```

### 4. Cache DOM References
```javascript
// Good - cache references
const header = document.getElementById('header');
const navMenu = document.getElementById('nav-menu');
const content = document.getElementById('content');

function updatePage() {
    header.textContent = 'New Title';
    navMenu.classList.add('active');
    content.innerHTML = 'New content';
}

// Bad - query DOM repeatedly
function updatePage() {
    document.getElementById('header').textContent = 'New Title';
    document.getElementById('nav-menu').classList.add('active');
    document.getElementById('content').innerHTML = 'New content';
}
```

---

## Common Mistakes to Avoid

### 1. Accessing Elements Before DOM Loads
```javascript
// Wrong - script runs before HTML is loaded
const element = document.getElementById('my-element');
element.textContent = 'Hello'; // Error: element is null

// Right - wait for DOM to load
document.addEventListener('DOMContentLoaded', function() {
    const element = document.getElementById('my-element');
    element.textContent = 'Hello';
});

// Or place script at end of body
```

### 2. Forgetting Event Listeners for Dynamic Elements
```javascript
// Wrong - elements added later won't have listeners
document.querySelectorAll('.button').forEach(btn => {
    btn.addEventListener('click', handler);
});

// Later: new buttons added dynamically won't work
container.innerHTML += '<button class="button">New Button</button>';

// Right - use event delegation
container.addEventListener('click', function(e) {
    if (e.target.classList.contains('button')) {
        handler(e);
    }
});
```

### 3. Overusing innerHTML with User Input
```javascript
// Dangerous - XSS vulnerability
element.innerHTML = userInput; // User could inject malicious scripts

// Safe - use textContent for plain text
element.textContent = userInput;

// Or sanitize HTML if necessary
function sanitizeHTML(str) {
    return str.replace(/[&<>"']/g, function(match) {
        const escape = {
            '&': '&amp;',
            '<': '&lt;',
            '>': '&gt;',
            '"': '&quot;',
            "'": '&#39;'
        };
        return escape[match];
    });
}
```

---

## Practice Exercises

### Exercise 1: Color Changer
Create buttons that change the background color of the page when clicked.

### Exercise 2: Form Validator
Create a form with validation that shows error messages in real-time.

### Exercise 3: Image Gallery
Build a simple image gallery with thumbnails that change the main image when clicked.

### Exercise 4: Timer App
Create a timer that counts down from a user-specified time.

### Exercise 5: Dynamic List Manager
Build an app that lets users add, edit, and delete items from a list.

---

## Daily Checklist

- [ ] **Understand the DOM tree structure** and node types
- [ ] **Select elements** using various methods (getElementById, querySelector, etc.)
- [ ] **Modify element content** with textContent and innerHTML
- [ ] **Manipulate attributes and classes** effectively
- [ ] **Handle events** like clicks, inputs, and mouse movements
- [ ] **Create and remove elements** dynamically
- [ ] **Build interactive examples** that combine multiple concepts
- [ ] **Follow best practices** for clean, maintainable code
- [ ] **Complete all practice exercises** independently
- [ ] **Debug common DOM manipulation mistakes**

---

## Week 4 Summary

Congratulations! You've completed Week 4 of JavaScript fundamentals. You now have:

✅ **JavaScript Basics**: Variables, data types, and operators
✅ **Functions & Conditions**: Reusable code and decision making
✅ **Arrays & Objects**: Working with collections and data structures
✅ **DOM Basics**: Bringing your web pages to life with interactivity

You're ready to move on to more advanced JavaScript concepts and eventually build full-stack applications with the MERN stack!

---

## Next Week Preview

Next week we'll dive into **Advanced JavaScript and ES6+ Features**:
- ES6 fundamentals (arrow functions, destructuring, spread operators)
- Asynchronous JavaScript (callbacks, promises, async/await)
- Advanced DOM manipulation and event handling
- Building a complete vanilla JavaScript project

Get ready to level up your JavaScript skills!
