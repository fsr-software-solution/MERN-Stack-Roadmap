# Day 3: Advanced DOM Manipulation

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Create HTML elements dynamically using JavaScript
- Manipulate element properties, attributes, and styles
- Add and remove event listeners efficiently
- Implement event delegation for better performance
- Understand event bubbling and capturing
- Build interactive user interfaces with DOM manipulation

---

## 📚 Introduction to DOM Manipulation

The Document Object Model (DOM) is a programming interface for HTML documents. It represents the page structure as a tree of nodes that can be manipulated with JavaScript. Advanced DOM manipulation allows you to create dynamic, interactive web applications.

### DOM Tree Structure
```html
<!DOCTYPE html>
<html>
  <head>
    <title>My Page</title>
  </head>
  <body>
    <div id="container">
      <h1>Hello World</h1>
      <p class="text">Some text</p>
    </div>
  </body>
</html>
```

---

## 🏗️ Creating Elements Dynamically

### Creating Single Elements

```javascript
// Method 1: createElement
const newDiv = document.createElement('div');
newDiv.textContent = 'Hello, I was created dynamically!';
newDiv.className = 'dynamic-element';
newDiv.id = 'my-div';

// Add to the DOM
document.body.appendChild(newDiv);

// Method 2: Using innerHTML (be careful with security)
const container = document.getElementById('container');
container.innerHTML = '<p>This paragraph was added with innerHTML</p>';
```

### Creating Complex Elements

```javascript
function createCard(title, content, author) {
    // Create the main card element
    const card = document.createElement('div');
    card.className = 'card';
    
    // Create card header
    const header = document.createElement('div');
    header.className = 'card-header';
    header.innerHTML = `<h3>${title}</h3>`;
    
    // Create card body
    const body = document.createElement('div');
    body.className = 'card-body';
    body.innerHTML = `<p>${content}</p>`;
    
    // Create card footer
    const footer = document.createElement('div');
    footer.className = 'card-footer';
    footer.innerHTML = `<small>By ${author}</small>`;
    
    // Assemble the card
    card.appendChild(header);
    card.appendChild(body);
    card.appendChild(footer);
    
    return card;
}

// Usage
const myCard = createCard('JavaScript Tips', 'Learn advanced DOM manipulation!', 'John Doe');
document.getElementById('container').appendChild(myCard);
```

### Creating Multiple Elements Efficiently

```javascript
function createList(items) {
    const ul = document.createElement('ul');
    ul.className = 'dynamic-list';
    
    // Using DocumentFragment for better performance
    const fragment = document.createDocumentFragment();
    
    items.forEach(item => {
        const li = document.createElement('li');
        li.textContent = item;
        li.className = 'list-item';
        
        // Add click event to each item
        li.addEventListener('click', function() {
            console.log('Clicked:', item);
        });
        
        fragment.appendChild(li);
    });
    
    ul.appendChild(fragment);
    return ul;
}

// Usage
const fruits = ['Apple', 'Banana', 'Orange', 'Grape'];
const fruitList = createList(fruits);
document.body.appendChild(fruitList);
```

---

## 🎨 Manipulating Element Properties

### Working with Attributes

```javascript
const button = document.createElement('button');
button.textContent = 'Click me';

// Setting attributes
button.setAttribute('id', 'my-button');
button.setAttribute('type', 'button');
button.setAttribute('disabled', 'disabled');

// Getting attributes
console.log(button.getAttribute('id')); // 'my-button'

// Checking if attribute exists
console.log(button.hasAttribute('disabled')); // true

// Removing attributes
button.removeAttribute('disabled');

// Direct property access (for common attributes)
button.id = 'another-button';
button.type = 'submit';
button.disabled = false;
```

### Working with Classes

```javascript
const element = document.querySelector('.my-element');

// Add classes
element.classList.add('new-class');
element.classList.add('class1', 'class2', 'class3'); // Multiple classes

// Remove classes
element.classList.remove('old-class');
element.classList.remove('class1', 'class2'); // Multiple classes

// Toggle classes
element.classList.toggle('active'); // Adds if not present, removes if present

// Check if class exists
console.log(element.classList.contains('active')); // true/false

// Replace a class
element.classList.replace('old-class', 'new-class');
```

### Working with Styles

```javascript
const box = document.querySelector('.box');

// Setting individual styles
box.style.color = 'red';
box.style.backgroundColor = '#f0f0f0';
box.style.border = '2px solid blue';
box.style.fontSize = '18px';

// Getting computed styles
const computedStyles = window.getComputedStyle(box);
console.log(computedStyles.color); // Returns the actual computed color

// Setting multiple styles at once
Object.assign(box.style, {
    padding: '10px',
    margin: '5px',
    borderRadius: '5px',
    boxShadow: '0 2px 4px rgba(0,0,0,0.1)'
});

// Working with CSS variables
box.style.setProperty('--primary-color', '#007bff');
const primaryColor = getComputedStyle(box).getPropertyValue('--primary-color');
```

---

## 🎯 Event Listeners

### Basic Event Handling

```javascript
const button = document.getElementById('my-button');

// Add event listener
button.addEventListener('click', function(event) {
    console.log('Button clicked!');
    console.log('Event object:', event);
    console.log('Target element:', event.target);
});

// Arrow function (no 'this' binding)
button.addEventListener('click', (event) => {
    console.log('Arrow function click');
});

// Named function (can be removed later)
function handleClick(event) {
    console.log('Named function click');
}
button.addEventListener('click', handleClick);

// Remove event listener
button.removeEventListener('click', handleClick);
```

### Common Event Types

```javascript
const input = document.querySelector('input');
const form = document.querySelector('form');
const link = document.querySelector('a');

// Mouse events
element.addEventListener('click', handler);
element.addEventListener('dblclick', handler);
element.addEventListener('mousedown', handler);
element.addEventListener('mouseup', handler);
element.addEventListener('mouseover', handler);
element.addEventListener('mouseout', handler);
element.addEventListener('mouseenter', handler);
element.addEventListener('mouseleave', handler);

// Keyboard events
input.addEventListener('keydown', handler);
input.addEventListener('keyup', handler);
input.addEventListener('keypress', handler);

// Form events
form.addEventListener('submit', handler);
input.addEventListener('change', handler);
input.addEventListener('input', handler);
input.addEventListener('focus', handler);
input.addEventListener('blur', handler);

// Window/document events
window.addEventListener('load', handler);
window.addEventListener('resize', handler);
window.addEventListener('scroll', handler);
document.addEventListener('DOMContentLoaded', handler);
```

### Event Object Properties

```javascript
document.addEventListener('click', function(event) {
    console.log('Event type:', event.type);
    console.log('Target:', event.target);
    console.log('Current target:', event.currentTarget);
    console.log('Timestamp:', event.timeStamp);
    
    // Mouse events
    console.log('Client X:', event.clientX);
    console.log('Client Y:', event.clientY);
    console.log('Screen X:', event.screenX);
    console.log('Screen Y:', event.screenY);
    
    // Keyboard events
    console.log('Key:', event.key);
    console.log('Code:', event.code);
    console.log('Shift key:', event.shiftKey);
    console.log('Ctrl key:', event.ctrlKey);
    
    // Prevent default behavior
    event.preventDefault();
    
    // Stop event propagation
    event.stopPropagation();
});
```

---

## 🌊 Event Delegation

### What is Event Delegation?

Event delegation is a technique where you add a single event listener to a parent element to handle events for multiple child elements. This is more efficient and works for dynamically added elements.

### Basic Event Delegation Example

```javascript
// Instead of adding listeners to each button
const buttons = document.querySelectorAll('.item-button');
buttons.forEach(button => {
    button.addEventListener('click', function() {
        console.log('Button clicked:', this.textContent);
    });
});

// Use event delegation on the parent
const container = document.getElementById('container');
container.addEventListener('click', function(event) {
    // Check if the clicked element is a button
    if (event.target.classList.contains('item-button')) {
        console.log('Button clicked:', event.target.textContent);
    }
});
```

### Advanced Event Delegation

```javascript
function setupEventDelegation(parent, selector, eventType, handler) {
    parent.addEventListener(eventType, function(event) {
        // Find the matching element (could be the target or its parent)
        const matchingElement = event.target.closest(selector);
        
        if (matchingElement && parent.contains(matchingElement)) {
            // Call the handler with the matching element
            handler.call(matchingElement, event);
        }
    });
}

// Usage
const listContainer = document.getElementById('list-container');

setupEventDelegation(listContainer, '.list-item', 'click', function(event) {
    console.log('List item clicked:', this.textContent);
    this.classList.toggle('selected');
});

setupEventDelegation(listContainer, '.delete-btn', 'click', function(event) {
    event.stopPropagation(); // Prevent the list item click
    console.log('Delete clicked for:', this.parentElement.textContent);
    this.parentElement.remove();
});
```

### Benefits of Event Delegation

```javascript
// 1. Works with dynamically added elements
function addNewItem(text) {
    const li = document.createElement('li');
    li.className = 'list-item';
    li.innerHTML = `${text} <button class="delete-btn">Delete</button>`;
    document.getElementById('list').appendChild(li);
}

// The event delegation will automatically work for new items!

// 2. Better performance (one listener vs many)
// 3. Easier memory management
// 4. Cleaner code structure
```

---

## 🔄 Event Bubbling and Capturing

### Event Phases

```javascript
<div id="outer">
    <div id="middle">
        <div id="inner">Click me!</div>
    </div>
</div>

<script>
const outer = document.getElementById('outer');
const middle = document.getElementById('middle');
const inner = document.getElementById('inner');

// Capturing phase (true = capture)
outer.addEventListener('click', () => console.log('Outer - Capture'), true);
middle.addEventListener('click', () => console.log('Middle - Capture'), true);
inner.addEventListener('click', () => console.log('Inner - Capture'), true);

// Bubbling phase (false = bubble, default)
inner.addEventListener('click', () => console.log('Inner - Bubble'));
middle.addEventListener('click', () => console.log('Middle - Bubble'));
outer.addEventListener('click', () => console.log('Outer - Bubble'));

// Click on inner will log:
// Outer - Capture
// Middle - Capture
// Inner - Capture
// Inner - Bubble
// Middle - Bubble
// Outer - Bubble
</script>
```

### Controlling Event Flow

```javascript
inner.addEventListener('click', function(event) {
    console.log('Inner clicked');
    
    // Stop the event from bubbling up
    event.stopPropagation();
    
    // Prevent default behavior
    event.preventDefault();
    
    // Stop both propagation and immediate propagation
    event.stopImmediatePropagation();
});
```

---

## 🛠️ Practical Examples

### Example 1: Dynamic Todo List

```javascript
class TodoList {
    constructor(containerId) {
        this.container = document.getElementById(containerId);
        this.todos = [];
        this.setupEventListeners();
        this.render();
    }
    
    setupEventListeners() {
        // Form submission
        document.getElementById('todo-form').addEventListener('submit', (e) => {
            e.preventDefault();
            this.addTodo();
        });
        
        // Event delegation for todo items
        this.container.addEventListener('click', (e) => {
            const todoItem = e.target.closest('.todo-item');
            if (!todoItem) return;
            
            if (e.target.classList.contains('delete-btn')) {
                this.deleteTodo(todoItem.dataset.id);
            } else if (e.target.classList.contains('complete-btn')) {
                this.toggleComplete(todoItem.dataset.id);
            }
        });
    }
    
    addTodo() {
        const input = document.getElementById('todo-input');
        const text = input.value.trim();
        
        if (!text) return;
        
        const todo = {
            id: Date.now().toString(),
            text: text,
            completed: false,
            createdAt: new Date()
        };
        
        this.todos.push(todo);
        input.value = '';
        this.render();
    }
    
    deleteTodo(id) {
        this.todos = this.todos.filter(todo => todo.id !== id);
        this.render();
    }
    
    toggleComplete(id) {
        const todo = this.todos.find(todo => todo.id === id);
        if (todo) {
            todo.completed = !todo.completed;
            this.render();
        }
    }
    
    render() {
        const fragment = document.createDocumentFragment();
        
        this.todos.forEach(todo => {
            const todoElement = this.createTodoElement(todo);
            fragment.appendChild(todoElement);
        });
        
        this.container.innerHTML = '';
        this.container.appendChild(fragment);
    }
    
    createTodoElement(todo) {
        const div = document.createElement('div');
        div.className = `todo-item ${todo.completed ? 'completed' : ''}`;
        div.dataset.id = todo.id;
        
        div.innerHTML = `
            <span class="todo-text">${todo.text}</span>
            <button class="complete-btn">${todo.completed ? 'Undo' : 'Complete'}</button>
            <button class="delete-btn">Delete</button>
        `;
        
        return div;
    }
}

// Initialize the todo list
const todoList = new TodoList('todo-container');
```

### Example 2: Interactive Image Gallery

```javascript
class ImageGallery {
    constructor(containerId, images) {
        this.container = document.getElementById(containerId);
        this.images = images;
        this.currentIndex = 0;
        this.createGallery();
        this.setupEventListeners();
    }
    
    createGallery() {
        // Create gallery structure
        this.gallery = document.createElement('div');
        this.gallery.className = 'image-gallery';
        
        // Main image display
        this.mainImage = document.createElement('img');
        this.mainImage.className = 'main-image';
        this.mainImage.src = this.images[0];
        
        // Navigation buttons
        this.prevBtn = document.createElement('button');
        this.prevBtn.className = 'nav-btn prev';
        this.prevBtn.innerHTML = '&#10094;';
        
        this.nextBtn = document.createElement('button');
        this.nextBtn.className = 'nav-btn next';
        this.nextBtn.innerHTML = '&#10095;';
        
        // Thumbnail container
        this.thumbnails = document.createElement('div');
        this.thumbnails.className = 'thumbnails';
        
        this.images.forEach((src, index) => {
            const thumb = document.createElement('img');
            thumb.className = `thumbnail ${index === 0 ? 'active' : ''}`;
            thumb.src = src;
            thumb.dataset.index = index;
            this.thumbnails.appendChild(thumb);
        });
        
        // Assemble gallery
        this.gallery.appendChild(this.prevBtn);
        this.gallery.appendChild(this.mainImage);
        this.gallery.appendChild(this.nextBtn);
        this.gallery.appendChild(this.thumbnails);
        
        this.container.appendChild(this.gallery);
    }
    
    setupEventListeners() {
        // Navigation buttons
        this.prevBtn.addEventListener('click', () => this.navigate(-1));
        this.nextBtn.addEventListener('click', () => this.navigate(1));
        
        // Thumbnail clicks (event delegation)
        this.thumbnails.addEventListener('click', (e) => {
            if (e.target.classList.contains('thumbnail')) {
                this.currentIndex = parseInt(e.target.dataset.index);
                this.updateGallery();
            }
        });
        
        // Keyboard navigation
        document.addEventListener('keydown', (e) => {
            if (e.key === 'ArrowLeft') this.navigate(-1);
            if (e.key === 'ArrowRight') this.navigate(1);
        });
        
        // Touch/swipe support
        let startX = 0;
        this.mainImage.addEventListener('touchstart', (e) => {
            startX = e.touches[0].clientX;
        });
        
        this.mainImage.addEventListener('touchend', (e) => {
            const endX = e.changedTouches[0].clientX;
            const diff = startX - endX;
            
            if (Math.abs(diff) > 50) {
                this.navigate(diff > 0 ? 1 : -1);
            }
        });
    }
    
    navigate(direction) {
        this.currentIndex += direction;
        
        if (this.currentIndex < 0) {
            this.currentIndex = this.images.length - 1;
        } else if (this.currentIndex >= this.images.length) {
            this.currentIndex = 0;
        }
        
        this.updateGallery();
    }
    
    updateGallery() {
        // Update main image
        this.mainImage.src = this.images[this.currentIndex];
        
        // Update active thumbnail
        document.querySelectorAll('.thumbnail').forEach((thumb, index) => {
            thumb.classList.toggle('active', index === this.currentIndex);
        });
    }
}

// Usage
const images = [
    'image1.jpg',
    'image2.jpg',
    'image3.jpg',
    'image4.jpg'
];

const gallery = new ImageGallery('gallery-container', images);
```

---

## 🧪 Practice Exercises

### Exercise 1: Dynamic Form Builder
```javascript
// Create a function that builds a form dynamically based on a configuration object
const formConfig = {
    fields: [
        { name: 'username', type: 'text', label: 'Username', required: true },
        { name: 'email', type: 'email', label: 'Email', required: true },
        { name: 'password', type: 'password', label: 'Password', required: true },
        { name: 'age', type: 'number', label: 'Age', min: 18, max: 120 },
        { name: 'bio', type: 'textarea', label: 'Bio', rows: 4 }
    ],
    submitText: 'Register'
};

// Your task: Create a function that builds this form dynamically
function buildDynamicForm(config, containerId) {
    // Your implementation here
}
```

### Exercise 2: Interactive Table
```javascript
// Create an interactive table with sorting and filtering capabilities
const tableData = [
    { name: 'John', age: 25, city: 'New York', salary: 50000 },
    { name: 'Jane', age: 30, city: 'Boston', salary: 60000 },
    { name: 'Bob', age: 35, city: 'Chicago', salary: 70000 }
];

// Your task: Create a table that can be sorted by clicking headers
// and filtered using an input field
function createInteractiveTable(data, containerId) {
    // Your implementation here
}
```

### Exercise 3: Modal System
```javascript
// Build a modal system that can show different types of content
// (alerts, confirm dialogs, custom content)
class ModalSystem {
    constructor() {
        // Your implementation here
    }
    
    showAlert(message) {
        // Show an alert modal
    }
    
    showConfirm(message, onConfirm, onCancel) {
        // Show a confirmation modal
    }
    
    showCustom(content) {
        // Show modal with custom content
    }
}
```

---

## ✅ Daily Checklist

- [ ] **Create elements dynamically**: Can build HTML elements programmatically using JavaScript
- [ ] **Manipulate properties**: Can modify attributes, classes, and styles of elements
- [ ] **Handle events**: Can add and remove event listeners for various user interactions
- [ ] **Implement event delegation**: Can use delegation patterns for better performance
- [ ] **Understand event flow**: Can explain event bubbling, capturing, and how to control them
- [ ] **Build interactive UIs**: Can create dynamic user interfaces with DOM manipulation
- [ ] **Complete practice exercises**: Successfully built dynamic form, interactive table, and modal system
- [ ] **Use best practices**: Can write efficient, maintainable DOM manipulation code

---

## 🚀 Next Steps

Tomorrow we'll apply all these concepts in a **Mini Project: Vanilla JS To-Do List App**. You'll build a complete application from scratch using ES6 features, async operations, and advanced DOM manipulation techniques. This project will solidify your understanding and give you a portfolio-worthy piece that demonstrates your vanilla JavaScript skills.

## 💡 Pro Tip

When manipulating the DOM, always consider performance. Use `DocumentFragment` for multiple insertions, implement event delegation for lists with many items, and batch DOM reads/writes to minimize layout thrashing. Remember that direct DOM manipulation is expensive, so use it wisely!
