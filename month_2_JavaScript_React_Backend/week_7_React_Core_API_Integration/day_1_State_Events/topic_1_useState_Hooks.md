# useState Hook & Event Handling in React

## Introduction to Hooks

Hooks are functions that let you "hook into" React state and lifecycle features from functional components. They were introduced in React 16.8.

### Why Hooks?

- Use state and other React features without writing a class
- Reuse stateful logic between components
- Break complex components into smaller functions
- Use more of React's features without deep knowledge

## The useState Hook

`useState` is a Hook that lets you add React state to functional components.

### Basic Syntax

```javascript
import React, { useState } from 'react';

function Counter() {
    // Declare a state variable named "count" with initial value 0
    const [count, setCount] = useState(0);

    return (
        <div>
            <p>You clicked {count} times</p>
            <button onClick={() => setCount(count + 1)}>
                Click me
            </button>
        </div>
    );
}
```

### Understanding the Array Destructuring

```javascript
const [count, setCount] = useState(0);

// Is equivalent to:
const stateArray = useState(0);
const count = stateArray[0];      // Current state value
const setCount = stateArray[1];   // Function to update state
```

### Multiple State Variables

```javascript
function UserProfile() {
    const [name, setName] = useState('');
    const [email, setEmail] = useState('');
    const [age, setAge] = useState(0);
    const [isLoggedIn, setIsLoggedIn] = useState(false);

    return (
        <div>
            <p>Name: {name}</p>
            <p>Email: {email}</p>
            <p>Age: {age}</p>
            <p>Status: {isLoggedIn ? 'Logged in' : 'Logged out'}</p>
        </div>
    );
}
```

### State with Objects

```javascript
function UserForm() {
    const [user, setUser] = useState({
        name: '',
        email: '',
        age: 0
    });

    const updateName = (newName) => {
        // Important: Spread existing state to preserve other properties
        setUser({
            ...user,
            name: newName
        });
    };

    const updateEmail = (newEmail) => {
        setUser(prevUser => ({
            ...prevUser,
            email: newEmail
        }));
    };

    return (
        <div>
            <input 
                value={user.name}
                onChange={(e) => updateName(e.target.value)}
                placeholder="Name"
            />
            <input 
                value={user.email}
                onChange={(e) => updateEmail(e.target.value)}
                placeholder="Email"
            />
        </div>
    );
}
```

### State with Arrays

```javascript
function TodoList() {
    const [todos, setTodos] = useState([]);

    const addTodo = (text) => {
        const newTodo = {
            id: Date.now(),
            text: text,
            completed: false
        };
        // Create a new array with the new todo
        setTodos([...todos, newTodo]);
    };

    const toggleTodo = (id) => {
        setTodos(todos.map(todo =>
            todo.id === id 
                ? { ...todo, completed: !todo.completed }
                : todo
        ));
    };

    const removeTodo = (id) => {
        setTodos(todos.filter(todo => todo.id !== id));
    };

    return (
        <div>
            <button onClick={() => addTodo('New Task')}>Add Todo</button>
            <ul>
                {todos.map(todo => (
                    <li key={todo.id}>
                        <span 
                            style={{ 
                                textDecoration: todo.completed ? 'line-through' : 'none',
                                cursor: 'pointer'
                            }}
                            onClick={() => toggleTodo(todo.id)}
                        >
                            {todo.text}
                        </span>
                        <button onClick={() => removeTodo(todo.id)}>
                            Delete
                        </button>
                    </li>
                ))}
            </ul>
        </div>
    );
}
```

## Event Handling in React

React events are named using camelCase and passed as functions:

### onClick Event

```javascript
function Button() {
    const handleClick = () => {
        console.log('Button clicked!');
    };

    return <button onClick={handleClick}>Click me</button>;
}
```

### Passing Arguments to Event Handlers

```javascript
function ItemList({ items }) {
    const handleDelete = (id) => {
        console.log(`Deleting item ${id}`);
    };

    return (
        <ul>
            {items.map(item => (
                <li key={item.id}>
                    {item.name}
                    <button onClick={() => handleDelete(item.id)}>
                        Delete
                    </button>
                </li>
            ))}
        </ul>
    );
}
```

### Event Object

```javascript
function Form() {
    const handleSubmit = (event) => {
        event.preventDefault(); // Prevents page reload
        console.log('Form submitted');
    };

    return (
        <form onSubmit={handleSubmit}>
            <input type="text" />
            <button type="submit">Submit</button>
        </form>
    );
}
```

### Common Events

```javascript
function InteractiveComponent() {
    const handleChange = (e) => {
        console.log('Input changed:', e.target.value);
    };

    const handleFocus = () => {
        console.log('Input focused');
    };

    const handleBlur = () => {
        console.log('Input blurred');
    };

    const handleMouseEnter = () => {
        console.log('Mouse entered');
    };

    const handleMouseLeave = () => {
        console.log('Mouse left');
    };

    const handleKeyDown = (e) => {
        console.log('Key pressed:', e.key);
    };

    return (
        <div>
            <input
                onChange={handleChange}
                onFocus={handleFocus}
                onBlur={handleBlur}
                onKeyDown={handleKeyDown}
            />
            <div
                onMouseEnter={handleMouseEnter}
                onMouseLeave={handleMouseLeave}
            >
                Hover over me
            </div>
        </div>
    );
}
```

## Controlled Components

A controlled component is one where the form data is handled by React state:

```javascript
function ControlledForm() {
    const [formData, setFormData] = useState({
        username: '',
        email: '',
        password: ''
    });

    const handleChange = (e) => {
        const { name, value } = e.target;
        setFormData(prevData => ({
            ...prevData,
            [name]: value
        }));
    };

    const handleSubmit = (e) => {
        e.preventDefault();
        console.log('Form submitted:', formData);
    };

    return (
        <form onSubmit={handleSubmit}>
            <input
                type="text"
                name="username"
                value={formData.username}
                onChange={handleChange}
                placeholder="Username"
            />
            <input
                type="email"
                name="email"
                value={formData.email}
                onChange={handleChange}
                placeholder="Email"
            />
            <input
                type="password"
                name="password"
                value={formData.password}
                onChange={handleChange}
                placeholder="Password"
            />
            <button type="submit">Register</button>
        </form>
    );
}
```

## Complete Example: Counter with History

```javascript
import React, { useState } from 'react';

function CounterWithHistory() {
    const [count, setCount] = useState(0);
    const [history, setHistory] = useState([]);

    const increment = () => {
        const newCount = count + 1;
        setCount(newCount);
        setHistory([...history, `Incremented to ${newCount}`]);
    };

    const decrement = () => {
        const newCount = count - 1;
        setCount(newCount);
        setHistory([...history, `Decremented to ${newCount}`]);
    };

    const reset = () => {
        setCount(0);
        setHistory([...history, 'Reset to 0']);
    };

    const clearHistory = () => {
        setHistory([]);
    };

    return (
        <div className="counter">
            <h1>Counter: {count}</h1>
            
            <div className="buttons">
                <button onClick={increment}>+</button>
                <button onClick={decrement}>-</button>
                <button onClick={reset}>Reset</button>
            </div>

            <div className="history">
                <h2>History</h2>
                <button onClick={clearHistory}>Clear</button>
                <ul>
                    {history.map((entry, index) => (
                        <li key={index}>{entry}</li>
                    ))}
                </ul>
            </div>
        </div>
    );
}

export default CounterWithHistory;
```

## Key Takeaways

- `useState` adds state to functional components
- The hook returns an array: `[currentState, setStateFunction]`
- State updates are asynchronous and may be batched
- Always create new arrays/objects when updating state (immutability)
- Use the functional form of setState when the new value depends on the previous value
- Event handlers in React use camelCase naming
- Pass functions to event handlers, not function calls
- Use `event.preventDefault()` to stop default browser behavior
- Controlled components have their data controlled by React state
- Multiple state variables can be used in a single component