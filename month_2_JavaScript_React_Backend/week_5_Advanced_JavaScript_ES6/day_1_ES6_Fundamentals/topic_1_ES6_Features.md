# ES6 Fundamentals

## What is ES6?

ES6 (ECMAScript 2015) is a major update to JavaScript that introduced many new features making code more readable, concise, and maintainable.

## let vs const vs var

### var (Function-scoped, avoid)

```javascript
var x = 10;
if (true) {
    var x = 20; // Same variable
    console.log(x); // 20
}
console.log(x); // 20
```

### let (Block-scoped, reassignable)

```javascript
let y = 10;
if (true) {
    let y = 20; // Different variable
    console.log(y); // 20
}
console.log(y); // 10
```

### const (Block-scoped, not reassignable)

```javascript
const z = 10;
// z = 20; // Error: Assignment to constant

const obj = { name: 'John' };
obj.name = 'Jane'; // OK - object properties can change
// obj = {}; // Error: Cannot reassign
```

## Arrow Functions

### Basic Syntax

```javascript
// Traditional function
function add(a, b) {
    return a + b;
}

// Arrow function
const add = (a, b) => {
    return a + b;
};

// Implicit return (single expression)
const add = (a, b) => a + b;
```

### Single Parameter

```javascript
// With parentheses
const square = (x) => {
    return x * x;
};

// Without parentheses (single param)
const square = x => x * x;
```

### No Parameters

```javascript
const sayHello = () => console.log('Hello!');
```

### Arrow Functions and `this`

Arrow functions don't have their own `this` - they inherit from parent scope:

```javascript
const person = {
    name: 'John',
    greet: function() {
        console.log(`Hello, I'm ${this.name}`);
    }
};

person.greet(); // "Hello, I'm John"
```

## Template Literals

### Basic Usage

```javascript
const name = 'Alice';
const age = 25;

// Traditional
const message = 'My name is ' + name + ' and I am ' + age + ' years old.';

// Template literal
const message = `My name is ${name} and I am ${age} years old.`;
```

### Multi-line Strings

```javascript
const html = `
    <div class="container">
        <h1>${title}</h1>
        <p>${description}</p>
    </div>
`;
```

### Expression Interpolation

```javascript
const a = 5;
const b = 10;
console.log(`The sum of ${a} and ${b} is ${a + b}`);
// "The sum of 5 and 10 is 15"
```

## Default Parameters

```javascript
// Traditional
function greet(name) {
    name = name || 'Guest';
    console.log('Hello, ' + name);
}

// ES6
function greet(name = 'Guest') {
    console.log(`Hello, ${name}!`);
}

greet(); // "Hello, Guest!"
greet('Alice'); // "Hello, Alice!"
```

## Complete Example

```javascript
// ES6 Features Demo

// let vs const
const PI = 3.14159;
let counter = 0;

// Arrow functions
const multiply = (a, b) => a * b;
const greet = (name = 'World') => `Hello, ${name}!`;

// Template literals
const result = `5 × 3 = ${multiply(5, 3)}`;
console.log(result); // "5 × 3 = 15"

// Default parameters
const createUser = (name, role = 'user', active = true) => ({
    name,
    role,
    active,
    createdAt: new Date().toISOString()
});

const admin = createUser('Bob', 'admin');
console.log(admin);
// { name: 'Bob', role: 'admin', active: true, createdAt: '...' }

const guest = createUser('Guest');
console.log(guest);
// { name: 'Guest', role: 'user', active: true, createdAt: '...' }
```

## Key Takeaways

- Use `const` by default, `let` when reassignment is needed
- Avoid `var` - use `let` and `const` instead
- Arrow functions provide shorter syntax
- Arrow functions inherit `this` from parent scope
- Template literals use backticks and `${}` for interpolation
- Default parameters simplify function calls
- ES6 features make code more readable and maintainable