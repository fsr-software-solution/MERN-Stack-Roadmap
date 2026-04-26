# Day 3: State + Events

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Understand what state is and why it's important in React
- Use the `useState` hook to manage component state
- Handle user events (click, change, submit, etc.)
- Use the `useEffect` hook for side effects
- Implement basic state management with Zustand
- Use the `useRef` hook for DOM references
- Create custom hooks for reusable logic

---

## 🔄 What is State?

### Understanding State

**State** is data that can change over time and affects what the component renders. When state changes, React automatically re-renders the component to reflect the new data.

### State vs Props

| Aspect | Props | State |
|--------|-------|-------|
| Source | Passed from parent | Managed within component |
| Mutability | Read-only | Can be changed |
| Purpose | Configure component | Track component data |
| Updates | Trigger re-render in child | Trigger re-render in self |

### When to Use State

Use state when you need to:
- Track user input (form fields, search queries)
- Toggle UI elements (modals, dropdowns, tabs)
- Store data that changes over time (counters, timers)
- Manage application state (user authentication, theme)

---

## 🪝 useState Hook

### Basic Syntax

```jsx
import { useState } from 'react';

function Counter() {
  // state variable, setter function
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

### useState with Different Data Types

```jsx
import { useState } from 'react';

function StateExamples() {
  // Number
  const [age, setAge] = useState(25);
  
  // String
  const [name, setName] = useState('John');
  
  // Boolean
  const [isLoggedIn, setIsLoggedIn] = useState(false);
  
  // Array
  const [todos, setTodos] = useState(['Learn React', 'Build App']);
  
  // Object
  const [user, setUser] = useState({
    name: 'Alice',
    email: 'alice@example.com',
    age: 30
  });

  return (
    <div>
      <p>Age: {age}</p>
      <p>Name: {name}</p>
      <p>Logged in: {isLoggedIn ? 'Yes' : 'No'}</p>
      <p>Todos: {todos.join(', ')}</p>
      <p>User: {user.name} ({user.email})</p>
    </div>
  );
}
```

### Updating State

#### 1. Direct Value Update

```jsx
function SimpleCounter() {
  const [count, setCount] = useState(0);

  const increment = () => {
    setCount(count + 1); // Direct update
  };

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>Increment</button>
    </div>
  );
}
```

#### 2. Functional Update (Recommended for Multiple Updates)

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  const handleMultipleClicks = () => {
    // ❌ Problematic: Multiple state updates in one function
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
    // Result: count increases by only 1, not 3!
  };

  const handleCorrectMultipleClicks = () => {
    // ✅ Correct: Use functional updates
    setCount(prevCount => prevCount + 1);
    setCount(prevCount => prevCount + 1);
    setCount(prevCount => prevCount + 1);
    // Result: count increases by 3
  };

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={handleMultipleClicks}>Bad Increment</button>
      <button onClick={handleCorrectMultipleClicks}>Good Increment</button>
    </div>
  );
}
```

#### 3. Updating Objects

```jsx
function UserProfile() {
  const [user, setUser] = useState({
    name: 'John',
    age: 25,
    email: 'john@example.com'
  });

  const updateName = () => {
    // ❌ Wrong: This replaces the entire object
    setUser({ name: 'Jane' });
    // Result: { name: 'Jane' } - age and email are lost!

    // ✅ Correct: Spread existing properties
    setUser(prevUser => ({
      ...prevUser,
      name: 'Jane'
    }));
  };

  const updateMultipleFields = () => {
    setUser(prevUser => ({
      ...prevUser,
      name: 'Jane Doe',
      age: 26
    }));
  };

  return (
    <div>
      <p>Name: {user.name}</p>
      <p>Age: {user.age}</p>
      <p>Email: {user.email}</p>
      <button onClick={updateName}>Update Name</button>
      <button onClick={updateMultipleFields}>Update Multiple</button>
    </div>
  );
}
```

#### 4. Updating Arrays

```jsx
function TodoList() {
  const [todos, setTodos] = useState([
    { id: 1, text: 'Learn React', completed: false },
    { id: 2, text: 'Build App', completed: false }
  ]);

  const addTodo = (text) => {
    const newTodo = {
      id: Date.now(),
      text,
      completed: false
    };
    
    setTodos(prevTodos => [...prevTodos, newTodo]);
  };

  const toggleTodo = (id) => {
    setTodos(prevTodos =>
      prevTodos.map(todo =>
        todo.id === id
          ? { ...todo, completed: !todo.completed }
          : todo
      )
    );
  };

  const deleteTodo = (id) => {
    setTodos(prevTodos =>
      prevTodos.filter(todo => todo.id !== id)
    );
  };

  return (
    <div>
      <ul>
        {todos.map(todo => (
          <li key={todo.id}>
            <span
              style={{
                textDecoration: todo.completed ? 'line-through' : 'none'
              }}
            >
              {todo.text}
            </span>
            <button onClick={() => toggleTodo(todo.id)}>
              Toggle
            </button>
            <button onClick={() => deleteTodo(todo.id)}>
              Delete
            </button>
          </li>
        ))}
      </ul>
      <button onClick={() => addTodo('New Todo')}>
        Add Todo
      </button>
    </div>
  );
}
```

---

## 🎯 Handling Events

### Event Handling Basics

React events are named using camelCase and you pass functions as event handlers.

```jsx
function EventExamples() {
  const handleClick = () => {
    console.log('Button clicked!');
  };

  const handleMouseOver = () => {
    console.log('Mouse over!');
  };

  return (
    <div>
      <button onClick={handleClick}>
        Click me
      </button>
      <div onMouseOver={handleMouseOver}>
        Hover over me
      </div>
    </div>
  );
}
```

### Common Event Types

#### 1. Click Events

```jsx
function ClickExamples() {
  const [clickCount, setClickCount] = useState(0);

  const handleClick = () => {
    setClickCount(prevCount => prevCount + 1);
  };

  const handleDoubleClick = () => {
    alert('Double clicked!');
  };

  return (
    <div>
      <p>Clicks: {clickCount}</p>
      <button onClick={handleClick}>
        Single Click
      </button>
      <button onDoubleClick={handleDoubleClick}>
        Double Click
      </button>
    </div>
  );
}
```

#### 2. Form Events

```jsx
function FormExample() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    message: ''
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({
      ...prev,
      [name]: value
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault(); // Prevent form submission
    console.log('Form submitted:', formData);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        name="name"
        value={formData.name}
        onChange={handleChange}
        placeholder="Name"
      />
      <input
        type="email"
        name="email"
        value={formData.email}
        onChange={handleChange}
        placeholder="Email"
      />
      <textarea
        name="message"
        value={formData.message}
        onChange={handleChange}
        placeholder="Message"
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

#### 3. Keyboard Events

```jsx
function KeyboardExample() {
  const [keyPressed, setKeyPressed] = useState('');

  const handleKeyDown = (e) => {
    setKeyPressed(e.key);
    
    // Handle specific keys
    if (e.key === 'Enter') {
      console.log('Enter key pressed');
    }
  };

  return (
    <div>
      <input
        type="text"
        onKeyDown={handleKeyDown}
        placeholder="Type something..."
      />
      <p>Last key pressed: {keyPressed}</p>
    </div>
  );
}
```

### Event Object

The event object contains useful information about the event:

```jsx
function EventObjectExample() {
  const handleClick = (e) => {
    console.log('Event type:', e.type);
    console.log('Target:', e.target);
    console.log('Current target:', e.currentTarget);
    console.log('Mouse position:', e.clientX, e.clientY);
  };

  return (
    <button onClick={handleClick}>
      Click to see event details
    </button>
  );
}
```

---

## ⚡ useEffect Hook

### What are Side Effects?

**Side effects** are operations that affect something outside the component scope:
- API calls
- DOM manipulation
- Subscriptions (timers, intervals)
- Local storage operations

### Basic useEffect Syntax

```jsx
import { useState, useEffect } from 'react';

function EffectExample() {
  const [count, setCount] = useState(0);

  // Runs after every render
  useEffect(() => {
    console.log('Component rendered or updated');
    document.title = `Count: ${count}`;
  });

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

### useEffect with Dependencies

#### 1. No Dependencies (Runs Every Render)

```jsx
function NoDependencies() {
  const [count, setCount] = useState(0);

  // Runs after every render
  useEffect(() => {
    console.log('This runs every time');
  });

  return <button onClick={() => setCount(count + 1)}>Click</button>;
}
```

#### 2. Empty Dependency Array (Runs Once)

```jsx
function RunOnce() {
  useEffect(() => {
    console.log('This runs only once, when component mounts');
    
    // Cleanup function (runs when component unmounts)
    return () => {
      console.log('Cleanup: Component unmounting');
    };
  }, []); // Empty array = run once

  return <div>Component</div>;
}
```

#### 3. With Dependencies (Runs When Dependencies Change)

```jsx
function WithDependencies() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');

  // Runs when count changes
  useEffect(() => {
    console.log('Count changed:', count);
  }, [count]);

  // Runs when name changes
  useEffect(() => {
    console.log('Name changed:', name);
  }, [name]);

  // Runs when either count or name changes
  useEffect(() => {
    console.log('Count or name changed');
  }, [count, name]);

  return (
    <div>
      <p>Count: {count}</p>
      <p>Name: {name}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <input
        type="text"
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Enter name"
      />
    </div>
  );
}
```

### Common useEffect Patterns

#### 1. API Calls

```jsx
function ApiExample() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchData = async () => {
      try {
        setLoading(true);
        const response = await fetch('https://api.example.com/data');
        const result = await response.json();
        setData(result);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, []); // Empty array = run once

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;
  if (!data) return <p>No data</p>;

  return <div>{JSON.stringify(data)}</div>;
}
```

#### 2. Timers and Intervals

```jsx
function TimerExample() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(prev => prev + 1);
    }, 1000);

    // Cleanup: Clear interval when component unmounts
    return () => clearInterval(interval);
  }, []); // Empty array = set up interval once

  return <p>Timer: {seconds}s</p>;
}
```

---

## 🗃️ State Management with Zustand

### What is Zustand?

**Zustand** is a small, fast, and scalable state management solution for React. It's simpler than Redux and great for managing global state.

### Installing Zustand

```bash
npm install zustand
```

### Creating a Store

```jsx
// store/useCounterStore.js
import { create } from 'zustand';

const useCounterStore = create((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
  setCount: (newCount) => set({ count: newCount }),
}));

export default useCounterStore;
```

### Using the Store in Components

```jsx
import useCounterStore from './store/useCounterStore';

function CounterComponent() {
  // Select specific state and actions
  const count = useCounterStore((state) => state.count);
  const increment = useCounterStore((state) => state.increment);
  const decrement = useCounterStore((state) => state.decrement);
  const reset = useCounterStore((state) => state.reset);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}

// Another component can access the same state
function AnotherComponent() {
  const count = useCounterStore((state) => state.count);
  return <p>Current count from another component: {count}</p>;
}
```

### More Complex Store Example

```jsx
// store/useUserStore.js
import { create } from 'zustand';

export const useUserStore = create((set, get) => ({
  user: null,
  isLoading: false,
  error: null,

  // Login action
  login: async (email, password) => {
    set({ isLoading: true, error: null });
    
    try {
      // Simulate API call
      const response = await fetch('/api/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ email, password })
      });
      
      if (!response.ok) throw new Error('Login failed');
      
      const userData = await response.json();
      set({ user: userData, isLoading: false });
    } catch (error) {
      set({ error: error.message, isLoading: false });
    }
  },

  // Logout action
  logout: () => {
    set({ user: null, error: null });
  },

  // Update user profile
  updateProfile: (updates) => {
    const currentUser = get().user;
    if (currentUser) {
      set({ user: { ...currentUser, ...updates } });
    }
  },
}));
```

---

## 🎯 useRef Hook

### What is useRef?

`useRef` returns a mutable object that persists for the full lifetime of the component. It's commonly used to:
- Access DOM elements directly
- Store values that don't trigger re-renders

### Basic useRef Usage

```jsx
import { useRef, useEffect } from 'react';

function RefExample() {
  const inputRef = useRef(null);
  const countRef = useRef(0); // Doesn't cause re-renders

  useEffect(() => {
    // Focus the input when component mounts
    inputRef.current.focus();
  }, []);

  const handleClick = () => {
    // Access DOM element
    inputRef.current.value = 'Hello!';
    
    // Update ref value (no re-render)
    countRef.current += 1;
    console.log('Button clicked:', countRef.current, 'times');
  };

  return (
    <div>
      <input ref={inputRef} placeholder="Auto-focused input" />
      <button onClick={handleClick}>Click Me</button>
    </div>
  );
}
```

### Common useRef Patterns

#### 1. Form Focus Management

```jsx
function FormWithRefs() {
  const nameRef = useRef(null);
  const emailRef = useRef(null);
  const passwordRef = useRef(null);

  const handleSubmit = (e) => {
    e.preventDefault();
    
    // Validate and focus first empty field
    if (!nameRef.current.value) {
      nameRef.current.focus();
      return;
    }
    if (!emailRef.current.value) {
      emailRef.current.focus();
      return;
    }
    if (!passwordRef.current.value) {
      passwordRef.current.focus();
      return;
    }
    
    // All fields are filled
    console.log('Form submitted');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef} placeholder="Name" />
      <input ref={emailRef} placeholder="Email" />
      <input ref={passwordRef} type="password" placeholder="Password" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

#### 2. Tracking Previous Values

```jsx
function PreviousValueExample() {
  const [count, setCount] = useState(0);
  const prevCountRef = useRef();

  useEffect(() => {
    prevCountRef.current = count; // Update ref after render
  });

  const prevCount = prevCountRef.current;

  return (
    <div>
      <p>Current: {count}</p>
      <p>Previous: {prevCount ?? 'N/A'}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

---

## 🪝 Custom Hooks

### What are Custom Hooks?

Custom hooks are JavaScript functions that start with "use" and can call other hooks. They allow you to extract component logic into reusable functions.

### Creating a Custom Hook

```jsx
// hooks/useCounter.js
import { useState, useEffect } from 'react';

function useCounter(initialValue = 0, step = 1) {
  const [count, setCount] = useState(initialValue);

  const increment = () => setCount(prev => prev + step);
  const decrement = () => setCount(prev => prev - step);
  const reset = () => setCount(initialValue);

  // Log count changes
  useEffect(() => {
    console.log('Count changed:', count);
  }, [count]);

  return {
    count,
    increment,
    decrement,
    reset,
    isEven: count % 2 === 0,
    isPositive: count > 0
  };
}

export default useCounter;
```

### Using Custom Hooks

```jsx
import useCounter from './hooks/useCounter';

function CounterComponent() {
  const {
    count,
    increment,
    decrement,
    reset,
    isEven,
    isPositive
  } = useCounter(0, 2); // Start at 0, step by 2

  return (
    <div>
      <p>Count: {count}</p>
      <p>Is even: {isEven ? 'Yes' : 'No'}</p>
      <p>Is positive: {isPositive ? 'Yes' : 'No'}</p>
      <button onClick={increment}>+2</button>
      <button onClick={decrement}>-2</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}
```

### More Custom Hook Examples

#### 1. useLocalStorage Hook

```jsx
// hooks/useLocalStorage.js
import { useState, useEffect } from 'react';

function useLocalStorage(key, initialValue) {
  // Get from local storage then parse stored json or return initialValue
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      console.error(error);
      return initialValue;
    }
  });

  // Return a wrapped version of useState's setter function that
  // persists the new value to localStorage.
  const setValue = (value) => {
    try {
      // Allow value to be a function so we have same API as useState
      const valueToStore =
        value instanceof Function ? value(storedValue) : value;
      setStoredValue(valueToStore);
      window.localStorage.setItem(key, JSON.stringify(valueToStore));
    } catch (error) {
      console.error(error);
    }
  };

  return [storedValue, setValue];
}

export default useLocalStorage;
```

```jsx
// Using useLocalStorage
import useLocalStorage from './hooks/useLocalStorage';

function PersistentForm() {
  const [name, setName] = useLocalStorage('name', '');
  const [email, setEmail] = useLocalStorage('email', '');

  return (
    <form>
      <input
        type="text"
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Name"
      />
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Email"
      />
      <p>Data persists across page refreshes!</p>
    </form>
  );
}
```

#### 2. useApi Hook

```jsx
// hooks/useApi.js
import { useState, useEffect } from 'react';

function useApi(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchData = async () => {
      try {
        setLoading(true);
        const response = await fetch(url);
        if (!response.ok) throw new Error('API request failed');
        const result = await response.json();
        setData(result);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, [url]);

  return { data, loading, error };
}

export default useApi;
```

---

## 💡 Best Practices

### 1. State Management

- Keep state local to components when possible
- Lift state up when multiple components need it
- Use global state management (like Zustand) for truly global data
- Avoid deeply nested state objects

### 2. Event Handlers

- Keep event handlers simple and focused
- Extract complex logic into separate functions
- Use descriptive names for event handlers

### 3. useEffect

- Always include dependency arrays
- Include cleanup functions when needed
- Be careful with infinite re-renders
- Separate effects by concern

### 4. Custom Hooks

- Start custom hook names with "use"
- Make hooks reusable and focused
- Don't pass hooks as props
- Use hooks to share stateful logic, not JSX

---

## 🎯 Summary

Today you learned:
- **useState Hook**: Managing component state with different data types
- **State Updates**: Direct vs functional updates, objects, and arrays
- **Event Handling**: Click, form, and keyboard events
- **useEffect Hook**: Managing side effects with proper dependencies
- **Zustand**: Simple global state management
- **useRef Hook**: DOM access and persistent values
- **Custom Hooks**: Creating reusable logic

---

## ✅ Checklists

- [ ] I understand what state is and when to use it
- [ ] I can use useState with different data types (numbers, strings, booleans, objects, arrays)
- [ ] I know the difference between direct and functional state updates
- [ ] I can properly update objects and arrays in state
- [ ] I can handle various user events (click, change, submit, keyboard)
- [ ] I understand the event object and its properties
- [ ] I can use useEffect for side effects with proper dependencies
- [ ] I understand when useEffect runs (no deps, empty deps, with deps)
- [ ] I can create and use a Zustand store for global state
- [ ] I can use useRef to access DOM elements
- [ ] I understand when to use useRef vs useState
- [ ] I can create custom hooks for reusable logic
- [ ] I follow best practices for state and event management
- [ ] I'm ready to learn about lists and conditional rendering tomorrow

---

## 🚀 Next Up

Tomorrow we'll dive into **Lists and Conditional Rendering** - displaying dynamic data efficiently! You'll learn:
- Rendering lists with the `.map()` method
- Understanding the importance of keys in lists
- Conditional rendering techniques
- Working with mock data
- Building dynamic, data-driven components

Get ready to make your applications truly dynamic! 🎉
