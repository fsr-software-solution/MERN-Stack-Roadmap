# useState & Events Practice Exercises

## Exercise 1: Simple Counter

### Problem
Create a counter that increments and decrements:

```javascript
import React, { useState } from 'react';

function Counter() {
    // Your code here
    // 1. Create state for count with initial value 0
    // 2. Create increment and decrement functions
    // 3. Display count and buttons
}
```

### Solution
```javascript
import React, { useState } from 'react';

function Counter() {
    const [count, setCount] = useState(0);

    const increment = () => setCount(count + 1);
    const decrement = () => setCount(count - 1);
    const reset = () => setCount(0);

    return (
        <div>
            <h1>Count: {count}</h1>
            <button onClick={increment}>+</button>
            <button onClick={decrement}>-</button>
            <button onClick={reset}>Reset</button>
        </div>
    );
}
```

## Exercise 2: Toggle Visibility

### Problem
Create a component that toggles visibility of content:

```javascript
function ToggleContent() {
    // Your code here
    // 1. Create state for visibility (boolean)
    // 2. Toggle button shows/hides content
}
```

### Solution
```javascript
import React, { useState } from 'react';

function ToggleContent() {
    const [isVisible, setIsVisible] = useState(true);

    const toggle = () => setIsVisible(!isVisible);

    return (
        <div>
            <button onClick={toggle}>
                {isVisible ? 'Hide' : 'Show'}
            </button>
            {isVisible && (
                <p>This content is visible!</p>
            )}
        </div>
    );
}
```

## Exercise 3: Form Input Binding

### Problem
Create a form that displays input value in real-time:

```javascript
function LiveInput() {
    // Your code here
    // 1. Create state for input value
    // 2. Bind input to state
    // 3. Display the current value
}
```

### Solution
```javascript
import React, { useState } from 'react';

function LiveInput() {
    const [value, setValue] = useState('');

    const handleChange = (e) => {
        setValue(e.target.value);
    };

    return (
        <div>
            <input
                type="text"
                value={value}
                onChange={handleChange}
                placeholder="Type something..."
            />
            <p>You typed: {value}</p>
        </div>
    );
}
```

## Exercise 4: Color Switcher

### Problem
Create a component that changes background color on button click:

```javascript
function ColorSwitcher() {
    const colors = ['red', 'blue', 'green', 'yellow', 'purple'];
    // Your code here
    // 1. Create state for current color
    // 2. Create function to change to random color
    // 3. Display button and colored box
}
```

### Solution
```javascript
import React, { useState } from 'react';

function ColorSwitcher() {
    const colors = ['red', 'blue', 'green', 'yellow', 'purple'];
    const [color, setColor] = useState('red');

    const changeColor = () => {
        const randomIndex = Math.floor(Math.random() * colors.length);
        setColor(colors[randomIndex]);
    };

    return (
        <div>
            <button onClick={changeColor}>Change Color</button>
            <div
                style={{
                    width: '200px',
                    height: '200px',
                    backgroundColor: color,
                    marginTop: '20px'
                }}
            />
            <p>Current color: {color}</p>
        </div>
    );
}
```

## Exercise 5: Character Counter

### Problem
Create a textarea with character counter (like Twitter):

```javascript
function CharacterCounter() {
    const maxLength = 100;
    // Your code here
    // 1. Create state for text
    // 2. Count remaining characters
    // 3. Show warning when near limit
}
```

### Solution
```javascript
import React, { useState } from 'react';

function CharacterCounter() {
    const maxLength = 100;
    const [text, setText] = useState('');

    const remaining = maxLength - text.length;
    const isOverLimit = remaining < 0;
    const isNearLimit = remaining <= 10 && remaining >= 0;

    const handleChange = (e) => {
        setText(e.target.value);
    };

    return (
        <div>
            <textarea
                value={text}
                onChange={handleChange}
                maxLength={maxLength + 20} // Allow slight overflow for demo
                rows={4}
                placeholder="What's on your mind?"
            />
            <p style={{
                color: isOverLimit ? 'red' : isNearLimit ? 'orange' : 'gray'
            }}>
                {remaining} characters remaining
            </p>
        </div>
    );
}
```

## Exercise 6: Shopping List

### Problem
Create a shopping list where you can add and remove items:

```javascript
function ShoppingList() {
    // Your code here
    // 1. Create state for items array
    // 2. Create state for input value
    // 3. Add/remove items
}
```

### Solution
```javascript
import React, { useState } from 'react';

function ShoppingList() {
    const [items, setItems] = useState([]);
    const [inputValue, setInputValue] = useState('');

    const addItem = () => {
        if (inputValue.trim()) {
            setItems([...items, {
                id: Date.now(),
                name: inputValue.trim()
            }]);
            setInputValue('');
        }
    };

    const removeItem = (id) => {
        setItems(items.filter(item => item.id !== id));
    };

    const handleKeyPress = (e) => {
        if (e.key === 'Enter') {
            addItem();
        }
    };

    return (
        <div>
            <h2>Shopping List</h2>
            <div>
                <input
                    type="text"
                    value={inputValue}
                    onChange={(e) => setInputValue(e.target.value)}
                    onKeyPress={handleKeyPress}
                    placeholder="Add item..."
                />
                <button onClick={addItem}>Add</button>
            </div>
            <ul>
                {items.map(item => (
                    <li key={item.id}>
                        {item.name}
                        <button onClick={() => removeItem(item.id)}>
                            Remove
                        </button>
                    </li>
                ))}
            </ul>
            <p>Total items: {items.length}</p>
        </div>
    );
}
```

## Exercise 7: Star Rating

### Problem
Create an interactive star rating component:

```javascript
function StarRating({ maxStars = 5 }) {
    // Your code here
    // 1. Create state for current rating
    // 2. Hover effect (optional)
    // 3. Click to set rating
}
```

### Solution
```javascript
import React, { useState } from 'react';

function StarRating({ maxStars = 5 }) {
    const [rating, setRating] = useState(0);
    const [hover, setHover] = useState(0);

    return (
        <div>
            <div>
                {[...Array(maxStars)].map((_, index) => {
                    const starValue = index + 1;
                    return (
                        <span
                            key={starValue}
                            style={{
                                cursor: 'pointer',
                                color: starValue <= (hover || rating) ? '#ffc107' : '#e4e5e9',
                                fontSize: '2rem'
                            }}
                            onClick={() => setRating(starValue)}
                            onMouseEnter={() => setHover(starValue)}
                            onMouseLeave={() => setHover(rating)}
                        >
                            ★
                        </span>
                    );
                })}
            </div>
            <p>Rating: {rating} / {maxStars}</p>
        </div>
    );
}
```

## Exercise 8: Tabs Component

### Problem
Create a tabbed interface:

```javascript
function Tabs({ tabs }) {
    // tabs = [{ label: 'Tab 1', content: 'Content 1' }, ...]
    // Your code here
    // 1. Create state for active tab index
    // 2. Render tab buttons and content
}
```

### Solution
```javascript
import React, { useState } from 'react';

function Tabs({ tabs }) {
    const [activeIndex, setActiveIndex] = useState(0);

    return (
        <div>
            <div className="tab-buttons">
                {tabs.map((tab, index) => (
                    <button
                        key={index}
                        onClick={() => setActiveIndex(index)}
                        style={{
                            fontWeight: activeIndex === index ? 'bold' : 'normal',
                            borderBottom: activeIndex === index ? '2px solid blue' : 'none'
                        }}
                    >
                        {tab.label}
                    </button>
                ))}
            </div>
            <div className="tab-content">
                {tabs[activeIndex]?.content}
            </div>
        </div>
    );
}

// Usage
const tabs = [
    { label: 'Home', content: 'Welcome to the home page!' },
    { label: 'About', content: 'Learn about us.' },
    { label: 'Contact', content: 'Get in touch.' }
];

<Tabs tabs={tabs} />;
```

## Exercise 9: Password Strength Checker

### Problem
Create a password input with strength indicator:

```javascript
function PasswordInput() {
    // Your code here
    // 1. Create state for password
    // 2. Calculate strength based on criteria
    // 3. Show strength indicator
}
```

### Solution
```javascript
import React, { useState } from 'react';

function PasswordInput() {
    const [password, setPassword] = useState('');

    const checkStrength = (pwd) => {
        let strength = 0;
        if (pwd.length >= 8) strength++;
        if (pwd.match(/[a-z]/)) strength++;
        if (pwd.match(/[A-Z]/)) strength++;
        if (pwd.match(/[0-9]/)) strength++;
        if (pwd.match(/[^a-zA-Z0-9]/)) strength++;
        return strength;
    };

    const strength = checkStrength(password);
    const strengthLabels = ['Very Weak', 'Weak', 'Fair', 'Strong', 'Very Strong'];
    const strengthColors = ['red', 'orange', 'yellow', 'lightgreen', 'green'];

    return (
        <div>
            <input
                type="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                placeholder="Enter password"
            />
            {password && (
                <div>
                    <div style={{
                        width: '100%',
                        height: '5px',
                        backgroundColor: '#e0e0e0',
                        marginTop: '10px'
                    }}>
                        <div style={{
                            width: `${(strength / 5) * 100}%`,
                            height: '100%',
                            backgroundColor: strengthColors[strength - 1] || '#e0e0e0',
                            transition: 'width 0.3s'
                        }} />
                    </div>
                    <p style={{ color: strengthColors[strength - 1] || 'gray' }}>
                        {strengthLabels[strength - 1] || 'Enter password'}
                    </p>
                </div>
            )}
        </div>
    );
}
```

## Key Takeaways

- Use `useState` to add state to functional components
- State updates trigger re-renders
- Always use the setter function to update state
- For objects/arrays, create new copies instead of mutating
- Use functional updates when new state depends on previous state
- Event handlers receive the event object as the first argument
- Use `onChange` for input elements to create controlled components
- Conditional rendering with `{condition && <Component />}`
- Multiple state variables can be used in the same component
- Keep state as close to where it's used as possible