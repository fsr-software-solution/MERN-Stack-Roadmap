# Mini Project: To-Do List Application (Vanilla JavaScript)

## Project Overview

Build a fully functional To-Do List application using vanilla JavaScript. This project will help you practice DOM manipulation, event handling, and data persistence with localStorage.

## Features

- Add new tasks
- Mark tasks as complete/incomplete
- Delete tasks
- Filter tasks (All, Active, Completed)
- Persist data to localStorage
- Clear all completed tasks
- Task counter

## Project Structure

```
todo-app/
├── index.html
├── styles.css
└── app.js
```

## HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>To-Do List App</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="container">
        <header>
            <h1>My To-Do List</h1>
            <p class="task-counter">0 tasks remaining</p>
        </header>

        <form id="todo-form" class="todo-form">
            <input 
                type="text" 
                id="todo-input" 
                placeholder="Add a new task..." 
                autocomplete="off"
            >
            <button type="submit">Add</button>
        </form>

        <div class="filters">
            <button class="filter-btn active" data-filter="all">All</button>
            <button class="filter-btn" data-filter="active">Active</button>
            <button class="filter-btn" data-filter="completed">Completed</button>
        </div>

        <ul id="todo-list" class="todo-list">
            <!-- Tasks will be added here dynamically -->
        </ul>

        <button id="clear-completed" class="clear-btn">Clear Completed</button>
    </div>

    <script src="app.js"></script>
</body>
</html>
```

## CSS Styling

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    padding: 40px 20px;
}

.container {
    max-width: 600px;
    margin: 0 auto;
    background: white;
    border-radius: 10px;
    box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
    padding: 30px;
}

header {
    text-align: center;
    margin-bottom: 30px;
}

header h1 {
    color: #333;
    margin-bottom: 10px;
}

.task-counter {
    color: #666;
    font-size: 14px;
}

.todo-form {
    display: flex;
    gap: 10px;
    margin-bottom: 20px;
}

.todo-form input {
    flex: 1;
    padding: 12px 16px;
    border: 2px solid #e0e0e0;
    border-radius: 6px;
    font-size: 16px;
    transition: border-color 0.3s;
}

.todo-form input:focus {
    outline: none;
    border-color: #667eea;
}

.todo-form button {
    padding: 12px 24px;
    background: #667eea;
    color: white;
    border: none;
    border-radius: 6px;
    font-size: 16px;
    cursor: pointer;
    transition: background 0.3s;
}

.todo-form button:hover {
    background: #5a6fd6;
}

.filters {
    display: flex;
    gap: 10px;
    margin-bottom: 20px;
    justify-content: center;
}

.filter-btn {
    padding: 8px 20px;
    background: #f0f0f0;
    border: none;
    border-radius: 20px;
    cursor: pointer;
    transition: all 0.3s;
}

.filter-btn:hover {
    background: #e0e0e0;
}

.filter-btn.active {
    background: #667eea;
    color: white;
}

.todo-list {
    list-style: none;
    margin-bottom: 20px;
}

.todo-item {
    display: flex;
    align-items: center;
    padding: 12px;
    background: #f9f9f9;
    border-radius: 6px;
    margin-bottom: 8px;
    transition: all 0.3s;
}

.todo-item:hover {
    background: #f0f0f0;
}

.todo-item.completed .todo-text {
    text-decoration: line-through;
    color: #999;
}

.todo-item.removing {
    opacity: 0;
    transform: translateX(20px);
}

.checkbox {
    width: 20px;
    height: 20px;
    margin-right: 12px;
    cursor: pointer;
    accent-color: #667eea;
}

.todo-text {
    flex: 1;
    font-size: 16px;
    color: #333;
}

.delete-btn {
    padding: 4px 12px;
    background: #ff4444;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 14px;
    opacity: 0;
    transition: opacity 0.3s;
}

.todo-item:hover .delete-btn {
    opacity: 1;
}

.delete-btn:hover {
    background: #cc0000;
}

.clear-btn {
    width: 100%;
    padding: 10px;
    background: #f0f0f0;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    color: #666;
    font-size: 14px;
    transition: background 0.3s;
}

.clear-btn:hover {
    background: #e0e0e0;
}

.empty-state {
    text-align: center;
    padding: 40px;
    color: #999;
}

.empty-state p {
    font-size: 18px;
}
```

## JavaScript Implementation

```javascript
// app.js

class TodoApp {
    constructor() {
        this.todos = [];
        this.filter = 'all';
        
        // DOM Elements
        this.form = document.getElementById('todo-form');
        this.input = document.getElementById('todo-input');
        this.list = document.getElementById('todo-list');
        this.counter = document.querySelector('.task-counter');
        this.filterBtns = document.querySelectorAll('.filter-btn');
        this.clearBtn = document.getElementById('clear-completed');
        
        this.init();
    }

    init() {
        // Load todos from localStorage
        this.loadTodos();
        
        // Bind events
        this.form.addEventListener('submit', (e) => this.addTodo(e));
        this.clearBtn.addEventListener('click', () => this.clearCompleted());
        
        // Filter buttons
        this.filterBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                this.setFilter(btn.dataset.filter);
            });
        });
        
        // Initial render
        this.render();
    }

    loadTodos() {
        const stored = localStorage.getItem('todos');
        if (stored) {
            this.todos = JSON.parse(stored);
        }
    }

    saveTodos() {
        localStorage.setItem('todos', JSON.stringify(this.todos));
    }

    addTodo(e) {
        e.preventDefault();
        
        const text = this.input.value.trim();
        if (!text) return;
        
        const todo = {
            id: Date.now(),
            text: text,
            completed: false,
            createdAt: new Date().toISOString()
        };
        
        this.todos.unshift(todo); // Add to beginning
        this.input.value = '';
        this.saveTodos();
        this.render();
    }

    toggleTodo(id) {
        this.todos = this.todos.map(todo => 
            todo.id === id ? { ...todo, completed: !todo.completed } : todo
        );
        this.saveTodos();
        this.render();
    }

    deleteTodo(id) {
        // Find the element and animate removal
        const element = document.querySelector(`[data-id="${id}"]`);
        if (element) {
            element.classList.add('removing');
            element.addEventListener('transitionend', () => {
                this.todos = this.todos.filter(todo => todo.id !== id);
                this.saveTodos();
                this.render();
            });
        } else {
            this.todos = this.todos.filter(todo => todo.id !== id);
            this.saveTodos();
            this.render();
        }
    }

    clearCompleted() {
        const completedItems = document.querySelectorAll('.todo-item.completed');
        completedItems.forEach(item => item.classList.add('removing'));
        
        setTimeout(() => {
            this.todos = this.todos.filter(todo => !todo.completed);
            this.saveTodos();
            this.render();
        }, 300);
    }

    setFilter(filter) {
        this.filter = filter;
        
        // Update active button
        this.filterBtns.forEach(btn => {
            btn.classList.toggle('active', btn.dataset.filter === filter);
        });
        
        this.render();
    }

    getFilteredTodos() {
        switch (this.filter) {
            case 'active':
                return this.todos.filter(todo => !todo.completed);
            case 'completed':
                return this.todos.filter(todo => todo.completed);
            default:
                return this.todos;
        }
    }

    updateCounter() {
        const activeCount = this.todos.filter(todo => !todo.completed).length;
        const text = activeCount === 1 ? 'task' : 'tasks';
        this.counter.textContent = `${activeCount} ${text} remaining`;
    }

    render() {
        const filteredTodos = this.getFilteredTodos();
        this.updateCounter();
        
        if (filteredTodos.length === 0) {
            const messages = {
                all: 'No tasks yet. Add one above!',
                active: 'No active tasks!',
                completed: 'No completed tasks yet.'
            };
            
            this.list.innerHTML = `
                <li class="empty-state">
                    <p>${messages[this.filter]}</p>
                </li>
            `;
            return;
        }
        
        this.list.innerHTML = filteredTodos.map(todo => `
            <li class="todo-item ${todo.completed ? 'completed' : ''}" data-id="${todo.id}">
                <input 
                    type="checkbox" 
                    class="checkbox" 
                    ${todo.completed ? 'checked' : ''}
                    onchange="app.toggleTodo(${todo.id})"
                >
                <span class="todo-text">${this.escapeHtml(todo.text)}</span>
                <button class="delete-btn" onclick="app.deleteTodo(${todo.id})">Delete</button>
            </li>
        `).join('');
    }

    escapeHtml(text) {
        const div = document.createElement('div');
        div.textContent = text;
        return div.innerHTML;
    }
}

// Initialize the app
const app = new TodoApp();
```

## How It Works

### 1. TodoApp Class

The application is built as a class that manages:
- **State**: `todos` array and current `filter`
- **DOM Elements**: References to form, list, buttons
- **Methods**: Add, toggle, delete, filter, render

### 2. LocalStorage Persistence

```javascript
// Save to localStorage
localStorage.setItem('todos', JSON.stringify(this.todos));

// Load from localStorage
const stored = localStorage.getItem('todos');
if (stored) {
    this.todos = JSON.parse(stored);
}
```

### 3. Event Delegation

Instead of adding listeners to each todo item, we use inline event handlers that call methods on the `app` instance:

```javascript
// In the rendered HTML
onclick="app.toggleTodo(${todo.id})"
onclick="app.deleteTodo(${todo.id})"
```

### 4. Filtering

The filter method updates the current filter and re-renders:

```javascript
getFilteredTodos() {
    switch (this.filter) {
        case 'active':
            return this.todos.filter(todo => !todo.completed);
        case 'completed':
            return this.todos.filter(todo => todo.completed);
        default:
            return this.todos;
    }
}
```

### 5. XSS Protection

User input is escaped before being inserted into HTML:

```javascript
escapeHtml(text) {
    const div = document.createElement('div');
    div.textContent = text;
    return div.innerHTML;
}
```

## Extending the Project

### Add Edit Functionality

```javascript
editTodo(id) {
    const todo = this.todos.find(t => t.id === id);
    const newText = prompt('Edit task:', todo.text);
    
    if (newText !== null && newText.trim()) {
        this.todos = this.todos.map(t => 
            t.id === id ? { ...t, text: newText.trim() } : t
        );
        this.saveTodos();
        this.render();
    }
}
```

### Add Due Dates

```javascript
// Add to todo object
const todo = {
    id: Date.now(),
    text: text,
    completed: false,
    dueDate: null, // Add this
    createdAt: new Date().toISOString()
};

// Add date input to form
<input type="date" id="todo-date">
```

### Add Categories/Tags

```javascript
const todo = {
    id: Date.now(),
    text: text,
    completed: false,
    category: 'personal', // work, personal, shopping
    createdAt: new Date().toISOString()
};
```

## Key Takeaways

- Use a class to organize your application code
- Store data in localStorage for persistence
- Use event delegation for dynamic elements
- Always escape user input to prevent XSS
- Separate concerns: data management, rendering, event handling
- Use CSS transitions for smooth animations
- Filter functionality is just a different view of the same data
- Inline event handlers can work well with class-based apps
- Empty states improve user experience
- Counter updates provide immediate feedback