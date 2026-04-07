# Advanced DOM Manipulation Techniques

## Creating Elements Dynamically

### createElement() and appendChild()

```javascript
// Create a new div element
const newDiv = document.createElement('div');
newDiv.className = 'dynamic-content';
newDiv.textContent = 'Hello, Dynamic World!';

// Append to the body or another element
document.body.appendChild(newDiv);

// Create and append multiple elements
const fragment = document.createDocumentFragment();

for (let i = 0; i < 5; i++) {
    const item = document.createElement('li');
    item.textContent = `Item ${i + 1}`;
    fragment.appendChild(item);
}

const ul = document.querySelector('ul');
ul.appendChild(fragment); // Single DOM update for all items
```

### insertAdjacentHTML()

```javascript
const container = document.querySelector('.container');

// Insert HTML at different positions
container.insertAdjacentHTML('beforebegin', '<p>Before the container</p>');
container.insertAdjacentHTML('afterbegin', '<p>First child of container</p>');
container.insertAdjacentHTML('beforeend', '<p>Last child of container</p>');
container.insertAdjacentHTML('afterend', '<p>After the container</p>');
```

## Event Listeners

### addEventListener()

```javascript
// Basic event listener
const button = document.querySelector('#myButton');

button.addEventListener('click', function(event) {
    console.log('Button clicked!', event);
});

// Arrow function syntax
button.addEventListener('click', (event) => {
    console.log('Button clicked!', event.target);
});

// Multiple listeners on the same element
button.addEventListener('click', () => console.log('First handler'));
button.addEventListener('click', () => console.log('Second handler'));

// Removing event listeners
function handleClick() {
    console.log('Clicked!');
}

button.addEventListener('click', handleClick);
button.removeEventListener('click', handleClick); // Must pass the same function reference
```

### Event Object Properties

```javascript
document.addEventListener('click', (event) => {
    console.log('Type:', event.type);           // 'click'
    console.log('Target:', event.target);       // Element that was clicked
    console.log('CurrentTarget:', event.currentTarget); // Element with the listener
    console.log('ClientX/Y:', event.clientX, event.clientY); // Mouse position
    console.log('Bubbles:', event.bubbles);     // true for bubbling events
    
    // Prevent default behavior
    event.preventDefault();
    
    // Stop event propagation
    event.stopPropagation();
});
```

## Event Delegation

Event delegation allows you to handle events on multiple elements by attaching a single listener to a parent element.

```javascript
// HTML: <ul id="list"><li>Item 1</li><li>Item 2</li><li>Item 3</li></ul>

// Without delegation (inefficient)
const items = document.querySelectorAll('#list li');
items.forEach(item => {
    item.addEventListener('click', () => {
        console.log('Item clicked:', item.textContent);
    });
});

// With delegation (efficient)
const list = document.querySelector('#list');
list.addEventListener('click', (event) => {
    if (event.target.tagName === 'LI') {
        console.log('Item clicked:', event.target.textContent);
    }
});

// Adding new items dynamically - delegation still works!
const newItem = document.createElement('li');
newItem.textContent = 'New Item';
list.appendChild(newItem);
// No need to add a new event listener!
```

### Practical Event Delegation Example

```javascript
// Todo list with add/delete functionality
const todoList = document.querySelector('#todo-list');
const addInput = document.querySelector('#todo-input');

// Add new todo
document.querySelector('#add-btn').addEventListener('click', () => {
    const text = addInput.value.trim();
    if (text) {
        const li = document.createElement('li');
        li.innerHTML = `
            <span>${text}</span>
            <button class="delete-btn">Delete</button>
        `;
        todoList.appendChild(li);
        addInput.value = '';
    }
});

// Handle delete and toggle complete via delegation
todoList.addEventListener('click', (event) => {
    const target = event.target;
    
    // Delete button clicked
    if (target.classList.contains('delete-btn')) {
        target.parentElement.remove();
    }
    
    // Todo text clicked (toggle complete)
    if (target.tagName === 'SPAN') {
        target.classList.toggle('completed');
    }
});
```

## Traversing the DOM

```javascript
const element = document.querySelector('.selected');

// Parent
const parent = element.parentElement;
const closestParent = element.closest('.container'); // Find closest ancestor

// Children
const children = element.children; // HTMLCollection
const childElements = element.querySelectorAll(':scope > *'); // All direct children

// Siblings
const nextSibling = element.nextElementSibling;
const previousSibling = element.previousElementSibling;

// First/Last child
const firstChild = element.firstElementChild;
const lastChild = element.lastElementChild;
```

## Modifying Elements

### Classes

```javascript
const element = document.querySelector('.my-element');

// Add class
element.classList.add('active');
element.classList.add('class1', 'class2', 'class3');

// Remove class
element.classList.remove('active');

// Toggle class
element.classList.toggle('hidden');

// Check for class
if (element.classList.contains('active')) {
    console.log('Element is active');
}

// Replace class
element.classList.replace('old-class', 'new-class');
```

### Attributes

```javascript
const img = document.querySelector('img');

// Get attribute
const src = img.getAttribute('src');

// Set attribute
img.setAttribute('alt', 'Description of image');
img.setAttribute('width', '500');

// Remove attribute
img.removeAttribute('width');

// Check for attribute
if (img.hasAttribute('src')) {
    console.log('Image has src attribute');
}

// Common properties (direct access)
img.src = 'new-image.jpg';
img.alt = 'New description';
console.log(img.id, img.className);
```

### Styles

```javascript
const element = document.querySelector('.my-element');

// Set inline styles
element.style.color = 'red';
element.style.fontSize = '16px';
element.style.backgroundColor = '#f0f0f0';

// Get computed style
const computedStyle = window.getComputedStyle(element);
console.log(computedStyle.color);
console.log(computedStyle.marginTop);

// Set multiple styles
Object.assign(element.style, {
    padding: '20px',
    border: '1px solid black',
    borderRadius: '5px'
});
```

### Content

```javascript
const element = document.querySelector('.content');

// textContent - gets/sets text only
element.textContent = 'Plain text content';
console.log(element.textContent);

// innerHTML - gets/sets HTML
element.innerHTML = '<strong>Bold</strong> and <em>italic</em>';
console.log(element.innerHTML);

// outerHTML - replaces the element itself
element.outerHTML = '<div class="replacement">Replaced!</div>';

// innerText - similar to textContent but respects CSS styling
console.log(element.innerText);
```

## Complete Example: Dynamic List Builder

```javascript
class DynamicList {
    constructor(containerId) {
        this.container = document.getElementById(containerId);
        this.items = [];
        this.init();
    }

    init() {
        // Create list structure
        this.container.innerHTML = `
            <ul class="dynamic-list"></ul>
            <div class="controls">
                <input type="text" class="item-input" placeholder="Enter item...">
                <button class="add-btn">Add</button>
                <button class="clear-btn">Clear All</button>
            </div>
        `;

        this.list = this.container.querySelector('.dynamic-list');
        this.input = this.container.querySelector('.item-input');
        this.addBtn = this.container.querySelector('.add-btn');
        this.clearBtn = this.container.querySelector('.clear-btn');

        this.bindEvents();
    }

    bindEvents() {
        this.addBtn.addEventListener('click', () => this.addItem());
        this.clearBtn.addEventListener('click', () => this.clearAll());
        
        this.input.addEventListener('keypress', (e) => {
            if (e.key === 'Enter') this.addItem();
        });

        // Event delegation for list items
        this.list.addEventListener('click', (e) => {
            if (e.target.classList.contains('delete-btn')) {
                this.deleteItem(e.target.parentElement);
            } else if (e.target.classList.contains('item-text')) {
                this.toggleComplete(e.target);
            }
        });
    }

    addItem() {
        const text = this.input.value.trim();
        if (!text) return;

        const li = document.createElement('li');
        li.className = 'list-item';
        li.innerHTML = `
            <span class="item-text">${this.escapeHtml(text)}</span>
            <button class="delete-btn">&times;</button>
        `;

        this.list.appendChild(li);
        this.items.push(text);
        this.input.value = '';
        this.input.focus();
    }

    deleteItem(li) {
        li.classList.add('removing');
        li.addEventListener('animationend', () => li.remove());
    }

    toggleComplete(span) {
        span.classList.toggle('completed');
    }

    clearAll() {
        this.list.innerHTML = '';
        this.items = [];
    }

    escapeHtml(text) {
        const div = document.createElement('div');
        div.textContent = text;
        return div.innerHTML;
    }
}

// Usage
const myList = new DynamicList('my-list-container');
```

## Key Takeaways

- Use `document.createElement()` to create new elements dynamically
- `DocumentFragment` allows batch DOM updates for better performance
- `addEventListener()` is preferred over inline event handlers
- Event delegation improves performance by using a single listener on a parent
- `classList` provides a clean API for managing CSS classes
- Use `textContent` for plain text, `innerHTML` for HTML content
- `insertAdjacentHTML()` is efficient for inserting HTML at specific positions
- Always consider performance when manipulating the DOM
- Use `closest()` for finding ancestor elements matching a selector
- CSS transitions can smooth DOM changes for better UX