# Mini Project: React To-Do App

## Project Overview

Build a complete To-Do application using React. This project will help you practice useState, useEffect, conditional rendering, and component composition.

## Features

- Add new tasks
- Mark tasks as complete/incomplete
- Delete tasks
- Filter tasks (All, Active, Completed)
- Persist data to localStorage
- Edit existing tasks
- Task counter

## Project Structure

```
react-todo-app/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── TodoForm.jsx
│   │   ├── TodoList.jsx
│   │   ├── TodoItem.jsx
│   │   ├── FilterBar.jsx
│   │   └── TaskCounter.jsx
│   ├── hooks/
│   │   └── useLocalStorage.js
│   ├── App.jsx
│   ├── App.css
│   ├── index.js
│   └── index.css
└── package.json
```

## Setting Up the Project

```bash
# Create the project
npm create vite@latest react-todo-app -- --template react
cd react-todo-app
npm install
npm run dev
```

## Implementation

### 1. Custom Hook for localStorage (useLocalStorage.js)

```javascript
import { useState, useEffect } from 'react';

function useLocalStorage(key, initialValue) {
    // Get initial value from localStorage or use provided default
    const [storedValue, setStoredValue] = useState(() => {
        try {
            const item = window.localStorage.getItem(key);
            return item ? JSON.parse(item) : initialValue;
        } catch (error) {
            console.error('Error reading from localStorage:', error);
            return initialValue;
        }
    });

    // Update localStorage when value changes
    useEffect(() => {
        try {
            window.localStorage.setItem(key, JSON.stringify(storedValue));
        } catch (error) {
            console.error('Error writing to localStorage:', error);
        }
    }, [key, storedValue]);

    return [storedValue, setStoredValue];
}

export default useLocalStorage;
```

### 2. TodoForm Component (TodoForm.jsx)

```javascript
import React, { useState } from 'react';

function TodoForm({ onAdd }) {
    const [text, setText] = useState('');
    const [error, setError] = useState('');

    const handleSubmit = (e) => {
        e.preventDefault();
        
        if (!text.trim()) {
            setError('Task cannot be empty');
            return;
        }

        onAdd(text.trim());
        setText('');
        setError('');
    };

    const handleChange = (e) => {
        setText(e.target.value);
        if (error) setError('');
    };

    return (
        <form onSubmit={handleSubmit} className="todo-form">
            <input
                type="text"
                value={text}
                onChange={handleChange}
                placeholder="Add a new task..."
                className="todo-input"
            />
            <button type="submit" className="add-btn">
                Add
            </button>
            {error && <span className="error">{error}</span>}
        </form>
    );
}

export default TodoForm;
```

### 3. TodoItem Component (TodoItem.jsx)

```javascript
import React, { useState } from 'react';

function TodoItem({ todo, onToggle, onDelete, onEdit }) {
    const [isEditing, setIsEditing] = useState(false);
    const [editText, setEditText] = useState(todo.text);

    const handleEdit = () => {
        if (editText.trim()) {
            onEdit(todo.id, editText.trim());
            setIsEditing(false);
        }
    };

    const handleKeyDown = (e) => {
        if (e.key === 'Enter') {
            handleEdit();
        } else if (e.key === 'Escape') {
            setEditText(todo.text);
            setIsEditing(false);
        }
    };

    if (isEditing) {
        return (
            <li className="todo-item editing">
                <input
                    type="text"
                    value={editText}
                    onChange={(e) => setEditText(e.target.value)}
                    onBlur={handleEdit}
                    onKeyDown={handleKeyDown}
                    className="edit-input"
                    autoFocus
                />
            </li>
        );
    }

    return (
        <li className={`todo-item ${todo.completed ? 'completed' : ''}`}>
            <input
                type="checkbox"
                checked={todo.completed}
                onChange={() => onToggle(todo.id)}
                className="todo-checkbox"
            />
            <span 
                className="todo-text" 
                onDoubleClick={() => setIsEditing(true)}
            >
                {todo.text}
            </span>
            <div className="todo-actions">
                <button 
                    onClick={() => setIsEditing(true)}
                    className="edit-btn"
                >
                    Edit
                </button>
                <button 
                    onClick={() => onDelete(todo.id)}
                    className="delete-btn"
                >
                    Delete
                </button>
            </div>
        </li>
    );
}

export default TodoItem;
```

### 4. TodoList Component (TodoList.jsx)

```javascript
import React from 'react';
import TodoItem from './TodoItem';

function TodoList({ todos, onToggle, onDelete, onEdit }) {
    if (todos.length === 0) {
        return (
            <div className="empty-state">
                <p>No tasks yet. Add one above!</p>
            </div>
        );
    }

    return (
        <ul className="todo-list">
            {todos.map(todo => (
                <TodoItem
                    key={todo.id}
                    todo={todo}
                    onToggle={onToggle}
                    onDelete={onDelete}
                    onEdit={onEdit}
                />
            ))}
        </ul>
    );
}

export default TodoList;
```

### 5. FilterBar Component (FilterBar.jsx)

```javascript
import React from 'react';

function FilterBar({ filter, onFilterChange }) {
    const filters = [
        { key: 'all', label: 'All' },
        { key: 'active', label: 'Active' },
        { key: 'completed', label: 'Completed' }
    ];

    return (
        <div className="filter-bar">
            {filters.map(({ key, label }) => (
                <button
                    key={key}
                    className={`filter-btn ${filter === key ? 'active' : ''}`}
                    onClick={() => onFilterChange(key)}
                >
                    {label}
                </button>
            ))}
        </div>
    );
}

export default FilterBar;
```

### 6. TaskCounter Component (TaskCounter.jsx)

```javascript
import React from 'react';

function TaskCounter({ total, completed }) {
    const active = total - completed;
    
    return (
        <div className="task-counter">
            <span>{active} task{active !== 1 ? 's' : ''} remaining</span>
            <span>•</span>
            <span>{total} total</span>
        </div>
    );
}

export default TaskCounter;
```

### 7. Main App Component (App.jsx)

```javascript
import React, { useState, useMemo } from 'react';
import TodoForm from './components/TodoForm';
import TodoList from './components/TodoList';
import FilterBar from './components/FilterBar';
import TaskCounter from './components/TaskCounter';
import useLocalStorage from './hooks/useLocalStorage';
import './App.css';

function App() {
    const [todos, setTodos] = useLocalStorage('todos', []);
    const [filter, setFilter] = useState('all');

    // Add new todo
    const addTodo = (text) => {
        const newTodo = {
            id: Date.now(),
            text,
            completed: false,
            createdAt: new Date().toISOString()
        };
        setTodos([newTodo, ...todos]);
    };

    // Toggle todo completion
    const toggleTodo = (id) => {
        setTodos(todos.map(todo =>
            todo.id === id ? { ...todo, completed: !todo.completed } : todo
        ));
    };

    // Delete todo
    const deleteTodo = (id) => {
        setTodos(todos.filter(todo => todo.id !== id));
    };

    // Edit todo
    const editTodo = (id, newText) => {
        setTodos(todos.map(todo =>
            todo.id === id ? { ...todo, text: newText } : todo
        ));
    };

    // Clear completed todos
    const clearCompleted = () => {
        setTodos(todos.filter(todo => !todo.completed));
    };

    // Filtered todos
    const filteredTodos = useMemo(() => {
        switch (filter) {
            case 'active':
                return todos.filter(todo => !todo.completed);
            case 'completed':
                return todos.filter(todo => todo.completed);
            default:
                return todos;
        }
    }, [todos, filter]);

    // Stats
    const stats = useMemo(() => ({
        total: todos.length,
        completed: todos.filter(todo => todo.completed).length
    }), [todos]);

    return (
        <div className="App">
            <div className="container">
                <header className="header">
                    <h1>React To-Do</h1>
                    <TaskCounter 
                        total={stats.total} 
                        completed={stats.completed} 
                    />
                </header>

                <TodoForm onAdd={addTodo} />

                <FilterBar 
                    filter={filter} 
                    onFilterChange={setFilter} 
                />

                <TodoList 
                    todos={filteredTodos}
                    onToggle={toggleTodo}
                    onDelete={deleteTodo}
                    onEdit={editTodo}
                />

                {stats.completed > 0 && (
                    <button 
                        onClick={clearCompleted}
                        className="clear-btn"
                    >
                        Clear Completed ({stats.completed})
                    </button>
                )}
            </div>
        </div>
    );
}

export default App;
```

### 8. CSS Styling (App.css)

```css
.App {
    min-height: 100vh;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    padding: 40px 20px;
}

.container {
    max-width: 600px;
    margin: 0 auto;
    background: white;
    border-radius: 12px;
    box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
    padding: 30px;
}

.header {
    text-align: center;
    margin-bottom: 30px;
}

.header h1 {
    color: #333;
    margin-bottom: 10px;
}

.todo-form {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-bottom: 20px;
}

.todo-input {
    padding: 12px 16px;
    border: 2px solid #e0e0e0;
    border-radius: 8px;
    font-size: 16px;
    transition: border-color 0.3s;
}

.todo-input:focus {
    outline: none;
    border-color: #667eea;
}

.add-btn {
    padding: 12px 24px;
    background: #667eea;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 16px;
    cursor: pointer;
    transition: background 0.3s;
}

.add-btn:hover {
    background: #5a6fd6;
}

.error {
    color: #ff4444;
    font-size: 14px;
}

.filter-bar {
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
    border-radius: 8px;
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

.todo-checkbox {
    width: 20px;
    height: 20px;
    margin-right: 12px;
    cursor: pointer;
    accent-color: #667eea;
}

.todo-text {
    flex: 1;
    cursor: pointer;
}

.todo-actions {
    display: flex;
    gap: 8px;
    opacity: 0;
    transition: opacity 0.3s;
}

.todo-item:hover .todo-actions {
    opacity: 1;
}

.edit-btn, .delete-btn {
    padding: 4px 12px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 12px;
}

.edit-btn {
    background: #4CAF50;
    color: white;
}

.delete-btn {
    background: #ff4444;
    color: white;
}

.edit-input {
    flex: 1;
    padding: 8px;
    border: 2px solid #667eea;
    border-radius: 4px;
    font-size: 16px;
}

.empty-state {
    text-align: center;
    padding: 40px;
    color: #999;
}

.task-counter {
    display: flex;
    gap: 10px;
    justify-content: center;
    color: #666;
    font-size: 14px;
}

.clear-btn {
    width: 100%;
    padding: 10px;
    background: #f0f0f0;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    color: #666;
    font-size: 14px;
    transition: background 0.3s;
}

.clear-btn:hover {
    background: #e0e0e0;
}
```

## Key Takeaways

- Use custom hooks for reusable logic like localStorage persistence
- Break UI into small, focused components
- Use `useMemo` for expensive calculations
- Handle loading, error, and empty states
- Provide visual feedback for user actions
- Support keyboard interactions (Enter, Escape)
- Use CSS transitions for smooth animations
- Keep state as close to where it's used as possible
- Use descriptive variable and function names
- Always validate user input before processing