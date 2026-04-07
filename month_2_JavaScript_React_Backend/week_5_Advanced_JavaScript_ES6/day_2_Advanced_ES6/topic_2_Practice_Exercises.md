# Advanced ES6 Practice Exercises

## Exercise 1: Array Destructuring

### Problem
Given an array of coordinates, extract the values using destructuring:

```javascript
const coordinates = [100, 200, 300, 400];

// Extract x, y, z and skip the fourth value
// Your code here
```

### Solution
```javascript
const coordinates = [100, 200, 300, 400];
const [x, y, z] = coordinates;
// or: const [x, y, z,] = coordinates;

console.log(x); // 100
console.log(y); // 200
console.log(z); // 300

// Skip the first value
const [, y, z] = coordinates;
console.log(y, z); // 200, 300
```

## Exercise 2: Object Destructuring with Renaming

### Problem
Extract user data and rename the properties:

```javascript
const userData = {
    user_id: 42,
    user_name: 'JohnDoe',
    user_email: 'john@example.com',
    user_age: 30
};

// Extract and rename: user_id -> id, user_name -> name
// Your code here
```

### Solution
```javascript
const userData = {
    user_id: 42,
    user_name: 'JohnDoe',
    user_email: 'john@example.com',
    user_age: 30
};

const { user_id: id, user_name: name, user_email: email, user_age: age } = userData;

console.log(id); // 42
console.log(name); // 'JohnDoe'
console.log(email); // 'john@example.com'
console.log(age); // 30
```

## Exercise 3: Spread Operator for Array Manipulation

### Problem
Use the spread operator to:
1. Combine two arrays
2. Add an element at the beginning
3. Clone an array

```javascript
const fruits = ['apple', 'banana'];
const vegetables = ['carrot', 'broccoli'];

// Your code here
```

### Solution
```javascript
const fruits = ['apple', 'banana'];
const vegetables = ['carrot', 'broccoli'];

// 1. Combine arrays
const allFoods = [...fruits, ...vegetables];
console.log(allFoods); // ['apple', 'banana', 'carrot', 'broccoli']

// 2. Add element at beginning
const shoppingList = ['milk', ...fruits];
console.log(shoppingList); // ['milk', 'apple', 'banana']

// 3. Clone array
const fruitsClone = [...fruits];
fruitsClone.push('orange');
console.log(fruits); // ['apple', 'banana'] - unchanged
console.log(fruitsClone); // ['apple', 'banana', 'orange']
```

## Exercise 4: Rest Parameters in Functions

### Problem
Create a function that accepts any number of arguments and returns an object with the sum and average:

```javascript
function calculateStats(/* your code here */) {
    // Your code here
}

console.log(calculateStats(10, 20, 30)); // { sum: 60, average: 20 }
console.log(calculateStats(5, 15, 25, 35, 45)); // { sum: 125, average: 25 }
```

### Solution
```javascript
function calculateStats(...numbers) {
    const sum = numbers.reduce((total, num) => total + num, 0);
    const average = sum / numbers.length;
    
    return { sum, average };
}

console.log(calculateStats(10, 20, 30)); // { sum: 60, average: 20 }
console.log(calculateStats(5, 15, 25, 35, 45)); // { sum: 125, average: 25 }
```

## Exercise 5: Object Spread for State Updates

### Problem
Use object spread to update a user object (similar to React state updates):

```javascript
const initialState = {
    name: 'Alice',
    age: 25,
    email: 'alice@example.com',
    isLoggedIn: false,
    role: 'user'
};

// Update isLoggedIn to true and add lastLogin timestamp
// Your code here
```

### Solution
```javascript
const initialState = {
    name: 'Alice',
    age: 25,
    email: 'alice@example.com',
    isLoggedIn: false,
    role: 'user'
};

const updatedState = {
    ...initialState,
    isLoggedIn: true,
    lastLogin: new Date().toISOString()
};

console.log(updatedState);
// {
//   name: 'Alice',
//   age: 25,
//   email: 'alice@example.com',
//   isLoggedIn: true,
//   role: 'user',
//   lastLogin: '...'
// }
```

## Exercise 6: Destructuring in Function Parameters

### Problem
Create a function that accepts a configuration object and uses destructuring:

```javascript
function createButton(/* your code here */) {
    // Return a button configuration object
    // Your code here
}

const btn = createButton({ 
    text: 'Click me', 
    color: 'blue',
    size: 'large'
});
console.log(btn);
// { text: 'Click me', color: 'blue', size: 'large', disabled: false, type: 'button' }
```

### Solution
```javascript
function createButton({ 
    text, 
    color = 'gray', 
    size = 'medium', 
    disabled = false, 
    type = 'button' 
} = {}) {
    return {
        text,
        color,
        size,
        disabled,
        type,
        createdAt: new Date().toISOString()
    };
}

const btn = createButton({ 
    text: 'Click me', 
    color: 'blue',
    size: 'large'
});
console.log(btn);
// { text: 'Click me', color: 'blue', size: 'large', disabled: false, type: 'button', createdAt: '...' }
```

## Exercise 7: Nested Destructuring

### Problem
Extract deeply nested values from a complex object:

```javascript
const company = {
    name: 'TechCorp',
    location: {
        city: 'San Francisco',
        state: 'CA',
        address: {
            street: '123 Tech Ave',
            zip: '94105'
        }
    },
    employees: [
        { name: 'Alice', role: 'Developer' },
        { name: 'Bob', role: 'Designer' }
    ]
};

// Extract: city, zip, and first employee's name
// Your code here
```

### Solution
```javascript
const company = {
    name: 'TechCorp',
    location: {
        city: 'San Francisco',
        state: 'CA',
        address: {
            street: '123 Tech Ave',
            zip: '94105'
        }
    },
    employees: [
        { name: 'Alice', role: 'Developer' },
        { name: 'Bob', role: 'Designer' }
    ]
};

const { 
    location: { city, address: { zip } },
    employees: [{ name: firstEmployee }]
} = company;

console.log(city); // 'San Francisco'
console.log(zip); // '94105'
console.log(firstEmployee); // 'Alice'
```

## Exercise 8: Remove Properties with Rest

### Problem
Create a function that removes sensitive data from an object:

```javascript
function sanitizeUser(/* your code here */) {
    // Return user without password and ssn
    // Your code here
}

const user = {
    name: 'John',
    email: 'john@example.com',
    password: 'secret123',
    ssn: '123-45-6789',
    age: 30
};

console.log(sanitizeUser(user));
// { name: 'John', email: 'john@example.com', age: 30 }
```

### Solution
```javascript
function sanitizeUser({ password, ssn, ...safeData }) {
    return safeData;
}

const user = {
    name: 'John',
    email: 'john@example.com',
    password: 'secret123',
    ssn: '123-45-6789',
    age: 30
};

console.log(sanitizeUser(user));
// { name: 'John', email: 'john@example.com', age: 30 }
```

## Challenge: Build a Shopping Cart

### Problem
Create a shopping cart system using destructuring, spread, and rest:

```javascript
// 1. Create a function to add items to cart
// 2. Create a function to update item quantity
// 3. Create a function to calculate total

// Your code here
```

### Solution
```javascript
const cart = {
    items: [],
    discount: 0
};

// Add items using spread
function addItem(cart, ...newItems) {
    return {
        ...cart,
        items: [...cart.items, ...newItems]
    };
}

// Update item using map and spread
function updateQuantity(cart, itemId, newQuantity) {
    return {
        ...cart,
        items: cart.items.map(item => 
            item.id === itemId 
                ? { ...item, quantity: newQuantity }
                : item
        )
    };
}

// Calculate total using reduce
function calculateTotal(cart) {
    const subtotal = cart.items.reduce((total, item) => {
        return total + (item.price * item.quantity);
    }, 0);
    
    return subtotal - cart.discount;
}

// Usage
let myCart = cart;
myCart = addItem(myCart, 
    { id: 1, name: 'Laptop', price: 999, quantity: 1 },
    { id: 2, name: 'Mouse', price: 29, quantity: 2 }
);

myCart = updateQuantity(myCart, 2, 3);

console.log(myCart.items);
console.log(`Total: $${calculateTotal(myCart)}`); // Total: $1086
```

## Key Takeaways

- Destructuring simplifies extracting values from arrays and objects
- Spread operator is essential for immutable data manipulation
- Rest parameters allow functions to accept variable arguments
- Use destructuring in function parameters for cleaner APIs
- Object spread is crucial for React state updates
- Practice combining these features for powerful data transformations