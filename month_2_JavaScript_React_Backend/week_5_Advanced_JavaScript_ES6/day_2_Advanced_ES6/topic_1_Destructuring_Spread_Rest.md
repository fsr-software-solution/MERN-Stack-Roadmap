# Destructuring, Spread & Rest Operators

## Destructuring

Destructuring is a convenient way to extract values from arrays or properties from objects into distinct variables.

### Array Destructuring

```javascript
// Traditional way
const colors = ['red', 'green', 'blue'];
const first = colors[0];
const second = colors[1];
console.log(first, second); // 'red', 'green'

// With destructuring
const [first, second] = colors;
console.log(first, second); // 'red', 'green'

// Skip elements
const [, , third] = colors;
console.log(third); // 'blue'

// Rest pattern in arrays
const [primary, ...rest] = colors;
console.log(primary); // 'red'
console.log(rest); // ['green', 'blue']
```

### Object Destructuring

```javascript
// Traditional way
const user = { name: 'Alice', age: 25, city: 'NYC' };
const name = user.name;
const age = user.age;
console.log(name, age); // 'Alice', 25

// With destructuring
const { name, age } = user;
console.log(name, age); // 'Alice', 25

// Renaming variables
const { name: userName, age: userAge } = user;
console.log(userName, userAge); // 'Alice', 25

// Default values
const { name, age, country = 'USA' } = user;
console.log(country); // 'USA'

// Nested destructuring
const person = {
    name: 'Bob',
    address: {
        city: 'London',
        zip: 'SW1A'
    }
};
const { address: { city } } = person;
console.log(city); // 'London'
```

### Destructuring in Function Parameters

```javascript
// Object parameter destructuring
function greetUser({ name, age }) {
    console.log(`${name} is ${age} years old`);
}

const user = { name: 'Alice', age: 25 };
greetUser(user); // "Alice is 25 years old"

// Array parameter destructuring
function printCoordinates([x, y]) {
    console.log(`X: ${x}, Y: ${y}`);
}

printCoordinates([10, 20]); // "X: 10, Y: 20"
```

## Spread Operator

The spread operator (`...`) expands an iterable (like an array) into individual elements.

### Array Spread

```javascript
// Combining arrays
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = [...arr1, ...arr2];
console.log(combined); // [1, 2, 3, 4, 5, 6]

// Adding elements
const numbers = [1, 2, 3];
const newNumbers = [...numbers, 4, 5];
console.log(newNumbers); // [1, 2, 3, 4, 5]

// Cloning arrays
const original = [1, 2, 3];
const clone = [...original];
console.log(clone); // [1, 2, 3]
clone.push(4);
console.log(original); // [1, 2, 3] - unchanged
console.log(clone); // [1, 2, 3, 4]

// With function arguments
const nums = [5, 2, 8, 1, 9];
console.log(Math.max(...nums)); // 9
console.log(Math.min(...nums)); // 1
```

### Object Spread

```javascript
// Combining objects
const defaults = { theme: 'light', lang: 'en' };
const userPrefs = { theme: 'dark' };
const settings = { ...defaults, ...userPrefs };
console.log(settings); // { theme: 'dark', lang: 'en' }

// Cloning objects
const original = { a: 1, b: 2 };
const clone = { ...original };
console.log(clone); // { a: 1, b: 2 }
clone.c = 3;
console.log(original); // { a: 1, b: 2 } - unchanged
console.log(clone); // { a: 1, b: 2, c: 3 }

// Adding properties
const user = { name: 'Alice' };
const updatedUser = { ...user, age: 25, city: 'NYC' };
console.log(updatedUser); // { name: 'Alice', age: 25, city: 'NYC' }
```

## Rest Operator

The rest operator (`...`) collects multiple elements into a single array or object.

### Rest in Arrays

```javascript
// Collecting remaining elements
const [first, second, ...rest] = [1, 2, 3, 4, 5];
console.log(first); // 1
console.log(second); // 2
console.log(rest); // [3, 4, 5]

// Function with rest parameters
function sum(...numbers) {
    return numbers.reduce((total, num) => total + num, 0);
}

console.log(sum(1, 2, 3)); // 6
console.log(sum(1, 2, 3, 4, 5)); // 15
```

### Rest in Objects

```javascript
// Collecting remaining properties
const { name, ...otherProps } = { 
    name: 'Alice', 
    age: 25, 
    city: 'NYC' 
};
console.log(name); // 'Alice'
console.log(otherProps); // { age: 25, city: 'NYC' }

// Useful for removing properties
function removePassword({ password, ...userWithoutPassword }) {
    return userWithoutPassword;
}

const user = { name: 'Alice', email: 'alice@example.com', password: 'secret' };
const safeUser = removePassword(user);
console.log(safeUser); // { name: 'Alice', email: 'alice@example.com' }
```

## Complete Examples

### Example 1: Data Transformation

```javascript
// Transform user data using destructuring and spread
const users = [
    { id: 1, name: 'Alice', email: 'alice@example.com', role: 'admin' },
    { id: 2, name: 'Bob', email: 'bob@example.com', role: 'user' }
];

// Extract only name and email, add a new property
const publicUsers = users.map(({ id, name, email }) => ({
    id,
    name,
    email,
    avatar: `https://api.example.com/avatars/${id}`
}));

console.log(publicUsers);
// [
//   { id: 1, name: 'Alice', email: 'alice@example.com', avatar: '...' },
//   { id: 2, name: 'Bob', email: 'bob@example.com', avatar: '...' }
// ]
```

### Example 2: Merging Configuration

```javascript
const baseConfig = {
    port: 3000,
    host: 'localhost',
    database: {
        host: 'localhost',
        port: 5432,
        name: 'mydb'
    }
};

const devConfig = {
    database: {
        name: 'mydb_dev'
    },
    debug: true
};

const config = {
    ...baseConfig,
    ...devConfig,
    database: {
        ...baseConfig.database,
        ...devConfig.database
    }
};

console.log(config);
// {
//   port: 3000,
//   host: 'localhost',
//   database: { host: 'localhost', port: 5432, name: 'mydb_dev' },
//   debug: true
// }
```

### Example 3: Function with Mixed Parameters

```javascript
function createProduct(name, price, ...tags) {
    return {
        name,
        price,
        tags,
        id: Date.now(),
        createdAt: new Date().toISOString()
    };
}

const product = createProduct('Laptop', 999, 'electronics', 'computers', 'sale');
console.log(product);
// {
//   name: 'Laptop',
//   price: 999,
//   tags: ['electronics', 'computers', 'sale'],
//   id: ...,
//   createdAt: ...
// }
```

## Key Takeaways

- **Destructuring** extracts values from arrays or objects into variables
- **Spread operator** (`...`) expands iterables into individual elements
- **Rest operator** (`...`) collects multiple elements into a single array
- Use destructuring in function parameters for cleaner code
- Spread is great for cloning and merging arrays/objects (shallow copy)
- Rest is useful for handling variable arguments and extracting specific properties
- Both spread and rest use the same syntax (`...`) but in different contexts