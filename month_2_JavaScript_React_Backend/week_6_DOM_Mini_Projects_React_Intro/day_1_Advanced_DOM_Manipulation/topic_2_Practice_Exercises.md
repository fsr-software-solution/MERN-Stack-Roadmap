# DOM Manipulation Practice Exercises

## Exercise 1: Create and Append Elements

### Problem
Create a function that dynamically creates a card component and appends it to a container:

```javascript
function createCard(title, description, imageUrl) {
    // Create a card with:
    // - div.container
    //   - img (with imageUrl)
    //   - h3 (with title)
    //   - p (with description)
    //   - button "Read More"
}

const container = document.getElementById('cards');
createCard('My Card', 'Card description', 'image.jpg');
```

### Solution
```javascript
function createCard(title, description, imageUrl) {
    const card = document.createElement('div');
    card.className = 'card';
    
    const img = document.createElement('img');
    img.src = imageUrl;
    img.alt = title;
    
    const heading = document.createElement('h3');
    heading.textContent = title;
    
    const desc = document.createElement('p');
    desc.textContent = description;
    
    const button = document.createElement('button');
    button.textContent = 'Read More';
    button.className = 'read-more-btn';
    
    card.appendChild(img);
    card.appendChild(heading);
    card.appendChild(desc);
    card.appendChild(button);
    
    return card;
}

const container = document.getElementById('cards');
container.appendChild(createCard('My Card', 'Card description', 'image.jpg'));
```

## Exercise 2: Event Delegation for Dynamic List

### Problem
Create a list where items can be deleted by clicking a delete button, using event delegation:

```html
<ul id="my-list">
    <li>Item 1 <button class="delete">X</button></li>
    <li>Item 2 <button class="delete">X</button></li>
    <li>Item 3 <button class="delete">X</button></li>
</ul>
```

### Solution
```javascript
const list = document.getElementById('my-list');

list.addEventListener('click', (event) => {
    if (event.target.classList.contains('delete')) {
        const li = event.target.parentElement;
        li.remove();
    }
});

// Add new item dynamically
function addItem(text) {
    const li = document.createElement('li');
    li.innerHTML = `${text} <button class="delete">X</button>`;
    list.appendChild(li);
}

addItem('Item 4'); // Delete button works without adding new listener!
```

## Exercise 3: Toggle Class on Click

### Problem
Create a function that toggles a class when an element is clicked:

```javascript
// Make an element toggle 'active' class on click
function makeToggleable(element, className = 'active') {
    // Your code here
}

const box = document.querySelector('.box');
makeToggleable(box);
```

### Solution
```javascript
function makeToggleable(element, className = 'active') {
    element.addEventListener('click', () => {
        element.classList.toggle(className);
    });
}

// Usage
const box = document.querySelector('.box');
makeToggleable(box);

// Or with custom class
makeToggleable(box, 'highlighted');
```

## Exercise 4: Form Validation with DOM

### Problem
Create real-time form validation that shows error messages:

```html
<form id="signup-form">
    <input type="text" id="username" placeholder="Username">
    <span class="error" id="username-error"></span>
    
    <input type="email" id="email" placeholder="Email">
    <span class="error" id="email-error"></span>
    
    <input type="password" id="password" placeholder="Password">
    <span class="error" id="password-error"></span>
    
    <button type="submit">Sign Up</button>
</form>
```

### Solution
```javascript
const form = document.getElementById('signup-form');
const username = document.getElementById('username');
const email = document.getElementById('email');
const password = document.getElementById('password');

// Real-time validation
username.addEventListener('blur', () => {
    const error = document.getElementById('username-error');
    if (username.value.length < 3) {
        error.textContent = 'Username must be at least 3 characters';
        username.classList.add('error');
    } else {
        error.textContent = '';
        username.classList.remove('error');
    }
});

email.addEventListener('blur', () => {
    const error = document.getElementById('email-error');
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailRegex.test(email.value)) {
        error.textContent = 'Please enter a valid email';
        email.classList.add('error');
    } else {
        error.textContent = '';
        email.classList.remove('error');
    }
});

password.addEventListener('blur', () => {
    const error = document.getElementById('password-error');
    if (password.value.length < 8) {
        error.textContent = 'Password must be at least 8 characters';
        password.classList.add('error');
    } else {
        error.textContent = '';
        password.classList.remove('error');
    }
});

// Form submission
form.addEventListener('submit', (e) => {
    e.preventDefault();
    
    const isValid = 
        username.value.length >= 3 &&
        /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.value) &&
        password.value.length >= 8;
    
    if (isValid) {
        console.log('Form submitted!', {
            username: username.value,
            email: email.value
        });
    }
});
```

## Exercise 5: Dynamic Table Builder

### Problem
Create a function that builds a table from an array of objects:

```javascript
const data = [
    { name: 'Alice', age: 25, city: 'NYC' },
    { name: 'Bob', age: 30, city: 'LA' },
    { name: 'Charlie', age: 35, city: 'Chicago' }
];

function buildTable(data, containerId) {
    // Create table with headers and rows from data
}

buildTable(data, 'table-container');
```

### Solution
```javascript
function buildTable(data, containerId) {
    const container = document.getElementById(containerId);
    
    if (!data.length) {
        container.innerHTML = '<p>No data available</p>';
        return;
    }
    
    const table = document.createElement('table');
    table.className = 'data-table';
    
    // Create header
    const thead = document.createElement('thead');
    const headerRow = document.createElement('tr');
    const headers = Object.keys(data[0]);
    
    headers.forEach(header => {
        const th = document.createElement('th');
        th.textContent = header.charAt(0).toUpperCase() + header.slice(1);
        headerRow.appendChild(th);
    });
    
    thead.appendChild(headerRow);
    table.appendChild(thead);
    
    // Create body
    const tbody = document.createElement('tbody');
    data.forEach(item => {
        const row = document.createElement('tr');
        headers.forEach(key => {
            const td = document.createElement('td');
            td.textContent = item[key];
            row.appendChild(td);
        });
        tbody.appendChild(row);
    });
    
    table.appendChild(tbody);
    container.innerHTML = '';
    container.appendChild(table);
}

// Usage
const data = [
    { name: 'Alice', age: 25, city: 'NYC' },
    { name: 'Bob', age: 30, city: 'LA' },
    { name: 'Charlie', age: 35, city: 'Chicago' }
];

buildTable(data, 'table-container');
```

## Exercise 6: Modal Dialog

### Problem
Create a reusable modal dialog function:

```javascript
function showModal(title, message, onConfirm) {
    // Create and show a modal with:
    // - Overlay
    // - Title
    // - Message
    // - Confirm and Cancel buttons
    // Call onConfirm when Confirm is clicked
}

showModal('Delete Item', 'Are you sure?', () => {
    console.log('Item deleted');
});
```

### Solution
```javascript
function showModal(title, message, onConfirm, onCancel) {
    // Create overlay
    const overlay = document.createElement('div');
    overlay.className = 'modal-overlay';
    overlay.style.cssText = `
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: rgba(0,0,0,0.5);
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1000;
    `;
    
    // Create modal
    const modal = document.createElement('div');
    modal.className = 'modal';
    modal.style.cssText = `
        background: white;
        padding: 24px;
        border-radius: 8px;
        max-width: 400px;
        width: 90%;
        box-shadow: 0 4px 20px rgba(0,0,0,0.3);
    `;
    
    modal.innerHTML = `
        <h2 style="margin-top: 0;">${title}</h2>
        <p>${message}</p>
        <div style="display: flex; gap: 12px; justify-content: flex-end; margin-top: 20px;">
            <button class="cancel-btn" style="padding: 8px 16px;">Cancel</button>
            <button class="confirm-btn" style="padding: 8px 16px; background: #007bff; color: white; border: none; border-radius: 4px;">Confirm</button>
        </div>
    `;
    
    overlay.appendChild(modal);
    document.body.appendChild(overlay);
    
    // Handle confirm
    modal.querySelector('.confirm-btn').addEventListener('click', () => {
        if (onConfirm) onConfirm();
        closeModal();
    });
    
    // Handle cancel
    modal.querySelector('.cancel-btn').addEventListener('click', () => {
        if (onCancel) onCancel();
        closeModal();
    });
    
    // Close on overlay click
    overlay.addEventListener('click', (e) => {
        if (e.target === overlay) {
            closeModal();
        }
    });
    
    function closeModal() {
        overlay.remove();
    }
}

// Usage
showModal('Delete Item', 'Are you sure you want to delete this item?', 
    () => console.log('Item deleted'),
    () => console.log('Deletion cancelled')
);
```

## Exercise 7: Infinite Scroll

### Problem
Create an infinite scroll that loads more content when the user reaches the bottom:

```javascript
function setupInfiniteScroll(loadMore) {
    // Detect when user scrolls near bottom
    // Call loadMore() to load additional content
}

setupInfiniteScroll(() => {
    console.log('Loading more content...');
    // Simulate loading
    setTimeout(() => {
        // Add more content to page
    }, 1000);
});
```

### Solution
```javascript
function setupInfiniteScroll(loadMore) {
    let isLoading = false;
    
    const handleScroll = () => {
        if (isLoading) return;
        
        const { scrollTop, scrollHeight, clientHeight } = document.documentElement;
        
        // Check if user is near bottom (within 100px)
        if (scrollTop + clientHeight >= scrollHeight - 100) {
            isLoading = true;
            
            loadMore().then(() => {
                isLoading = false;
            });
        }
    };
    
    window.addEventListener('scroll', handleScroll);
    
    // Return cleanup function
    return () => window.removeEventListener('scroll', handleScroll);
}

// Usage
const cleanup = setupInfiniteScroll(() => {
    return new Promise(resolve => {
        console.log('Loading more content...');
        
        setTimeout(() => {
            const container = document.getElementById('content');
            for (let i = 0; i < 10; i++) {
                const item = document.createElement('div');
                item.className = 'content-item';
                item.textContent = `Item ${Date.now()}-${i}`;
                container.appendChild(item);
            }
            resolve();
        }, 1000);
    });
});
```

## Exercise 8: Tab Component

### Problem
Create a tabbed interface using vanilla JavaScript:

```html
<div class="tabs">
    <div class="tab-buttons">
        <button data-tab="tab1">Tab 1</button>
        <button data-tab="tab2">Tab 2</button>
        <button data-tab="tab3">Tab 3</button>
    </div>
    <div class="tab-content">
        <div id="tab1">Content 1</div>
        <div id="tab2">Content 2</div>
        <div id="tab3">Content 3</div>
    </div>
</div>
```

### Solution
```javascript
function initTabs() {
    const tabButtons = document.querySelectorAll('.tab-buttons button');
    const tabContents = document.querySelectorAll('.tab-content > div');
    
    // Hide all tabs except first
    tabContents.forEach((content, index) => {
        content.style.display = index === 0 ? 'block' : 'none';
    });
    
    // Add click handlers
    tabButtons.forEach(button => {
        button.addEventListener('click', () => {
            const tabId = button.dataset.tab;
            
            // Remove active class from all buttons
            tabButtons.forEach(btn => btn.classList.remove('active'));
            
            // Add active class to clicked button
            button.classList.add('active');
            
            // Hide all content
            tabContents.forEach(content => {
                content.style.display = 'none';
            });
            
            // Show selected content
            const selectedContent = document.getElementById(tabId);
            if (selectedContent) {
                selectedContent.style.display = 'block';
            }
        });
    });
    
    // Set first tab as active
    tabButtons[0].classList.add('active');
}

// Initialize on DOM load
document.addEventListener('DOMContentLoaded', initTabs);
```

## Key Takeaways

- Use `document.createElement()` for creating new elements
- Event delegation is essential for dynamic content
- `classList` provides clean class manipulation
- Use `textContent` for safe text insertion (prevents XSS)
- Forms benefit from real-time validation with DOM events
- Modals can be created dynamically with proper cleanup
- Infinite scroll uses scroll position detection
- Tab components demonstrate state management with DOM
- Always consider accessibility when manipulating the DOM
- Clean up event listeners when removing elements