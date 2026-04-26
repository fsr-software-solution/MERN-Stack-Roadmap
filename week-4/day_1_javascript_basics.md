# Day 1: JavaScript Basics

## Introduction to JavaScript

JavaScript is the programming language of the web. It allows you to add interactivity, dynamic content, and complex functionality to your websites. Originally created to make web pages "come alive," JavaScript has evolved into a powerful, versatile language used for both frontend and backend development.

### What Makes JavaScript Special?

- **Runs in browsers**: No installation needed for users
- **Event-driven**: Responds to user actions like clicks, typing, and scrolling
- **Dynamic typing**: Variables can hold different types of data
- **First-class functions**: Functions can be treated like variables
- **Prototype-based**: Uses objects and inheritance for code organization

---

## Variables: Storing Data

Variables are containers for storing data values. In modern JavaScript, we primarily use `let` and `const`.

### `let` - Reassignable Variables

```javascript
let age = 25;
console.log(age); // Output: 25

age = 26; // We can change the value
console.log(age); // Output: 26

let name = "John";
name = "Jane"; // Works fine
```

### `const` - Constant Variables

```javascript
const birthYear = 1998;
console.log(birthYear); // Output: 1998

// birthYear = 1999; // This would cause an error!
// TypeError: Assignment to constant variable.

const PI = 3.14159;
// PI = 3.14; // Error - cannot reassign const
```

### When to Use Which?

- **Use `const`** by default - prevents accidental changes
- **Use `let`** when you know the value will change
- **Avoid `var`** - it's outdated and has tricky behavior

```javascript
// Good practice
const userName = "Alice";
let userScore = 0;
userScore = userScore + 10; // This changes, so use let

// Bad practice
var oldWay = "Don't do this";
```

---

## Data Types in JavaScript

JavaScript has several built-in data types. Understanding them is crucial for effective programming.

### Primitive Types

#### 1. Numbers
```javascript
let integer = 42;
let decimal = 3.14;
let negative = -10;
let scientific = 1.5e3; // 1500

console.log(typeof integer); // "number"
```

#### 2. Strings
```javascript
let singleQuotes = 'Hello World';
let doubleQuotes = "Hello World";
let templateLiterals = `Hello ${userName}`; // Modern approach

console.log(typeof singleQuotes); // "string"
```

#### 3. Booleans
```javascript
let isTrue = true;
let isFalse = false;
let isLoggedIn = true;

console.log(typeof isTrue); // "boolean"
```

#### 4. Undefined
```javascript
let notDefined;
console.log(notDefined); // undefined
console.log(typeof notDefined); // "undefined"
```

#### 5. Null
```javascript
let emptyValue = null;
console.log(emptyValue); // null
console.log(typeof emptyValue); // "object" (This is a JavaScript quirk!)
```

#### 6. Symbol (ES6)
```javascript
let uniqueId = Symbol('id');
console.log(typeof uniqueId); // "symbol"
```

#### 7. BigInt (ES2020)
```javascript
let bigNumber = 123456789012345678901234567890n;
console.log(typeof bigNumber); // "bigint"
```

### Checking Types
```javascript
let value = 42;
console.log(typeof value); // "number"

value = "Hello";
console.log(typeof value); // "string"

// Better type checking
console.log(Array.isArray([1, 2, 3])); // true
console.log(value === null); // false
```

---

## Operators: Performing Actions

Operators allow you to perform operations on variables and values.

### Arithmetic Operators

```javascript
let a = 10, b = 3;

console.log(a + b);  // 13 (Addition)
console.log(a - b);  // 7  (Subtraction)
console.log(a * b);  // 30 (Multiplication)
console.log(a / b);  // 3.333... (Division)
console.log(a % b);  // 1  (Modulo - remainder)
console.log(a ** b);  // 1000 (Exponentiation)
```

### Assignment Operators

```javascript
let x = 10;

x += 5;  // x = x + 5;  // 15
x -= 3;  // x = x - 3;  // 12
x *= 2;  // x = x * 2;  // 24
x /= 4;  // x = x / 4;  // 6
x %= 4;  // x = x % 4;  // 2
```

### Increment/Decrement Operators

```javascript
let count = 5;

count++;  // count = count + 1;  // 6
console.log(count++); // 6 (returns then increments)
console.log(count);   // 7

count--;  // count = count - 1;  // 6
console.log(--count); // 5 (increments then returns)
```

### Comparison Operators

```javascript
let num1 = 5, num2 = '5';

console.log(num1 == num2);   // true  (loose equality - converts types)
console.log(num1 === num2);  // false (strict equality - no type conversion)

console.log(num1 != num2);   // false (loose inequality)
console.log(num1 !== num2);  // true  (strict inequality)

console.log(10 > 5);    // true
console.log(10 >= 10);  // true
console.log(5 < 10);    // true
console.log(5 <= 5);    // true
```

### Logical Operators

```javascript
let isLoggedIn = true;
let hasPermission = false;

console.log(isLoggedIn && hasPermission); // false (AND)
console.log(isLoggedIn || hasPermission); // true  (OR)
console.log(!isLoggedIn);                 // false (NOT)

// Short-circuit evaluation
let userName = isLoggedIn && "John"; // "John"
let defaultName = userName || "Guest"; // "John"
```

### Ternary Operator

```javascript
let age = 18;
let canVote = age >= 18 ? "Yes" : "No";
console.log(canVote); // "Yes"

// Equivalent to if-else:
let canVote2;
if (age >= 18) {
    canVote2 = "Yes";
} else {
    canVote2 = "No";
}
```

---

## Type Coercion and Conversion

JavaScript automatically converts types in certain situations. Understanding this prevents bugs!

### Implicit Coercion
```javascript
console.log("5" + 5);     // "55" (string concatenation)
console.log("5" - 5);     // 0   (number subtraction)
console.log("5" * 5);     // 25  (number multiplication)
console.log(true + 1);    // 2   (true becomes 1)
console.log(false + 1);   // 1   (false becomes 0)
```

### Explicit Conversion
```javascript
// String conversion
let num = 42;
console.log(String(num));        // "42"
console.log(num.toString());     // "42"
console.log(num + "");          // "42" (quick trick)

// Number conversion
let str = "123";
console.log(Number(str));        // 123
console.log(parseInt(str));      // 123
console.log(parseFloat("3.14")); // 3.14

// Boolean conversion
console.log(Boolean(1));         // true
console.log(Boolean(0));         // false
console.log(Boolean(""));        // false
console.log(Boolean("Hello"));   // true
```

---

## Practical Examples

### Example 1: Simple Calculator
```javascript
let num1 = 15, num2 = 4;

let sum = num1 + num2;
let difference = num1 - num2;
let product = num1 * num2;
let quotient = num1 / num2;
let remainder = num1 % num2;

console.log(`Sum: ${sum}`);
console.log(`Difference: ${difference}`);
console.log(`Product: ${product}`);
console.log(`Quotient: ${quotient}`);
console.log(`Remainder: ${remainder}`);
```

### Example 2: Temperature Converter
```javascript
let celsius = 25;
let fahrenheit = (celsius * 9/5) + 32;

console.log(`${celsius}°C = ${fahrenheit}°F`);

// Using ternary operator
let weather = fahrenheit > 70 ? "Hot" : "Cool";
console.log(`The weather is ${weather}`);
```

### Example 3: Age Calculator
```javascript
const currentYear = 2024;
const birthYear = 1998;
let age = currentYear - birthYear;

let canDrive = age >= 16 ? "Can drive" : "Cannot drive";
let canVote = age >= 18 ? "Can vote" : "Cannot vote";

console.log(`Age: ${age}`);
console.log(canDrive);
console.log(canVote);
```

---

## Best Practices

### 1. Use Meaningful Variable Names
```javascript
// Bad
let x = 25;
let y = true;

// Good
let userAge = 25;
let isLoggedIn = true;
```

### 2. Use `const` by Default
```javascript
// Good
const API_URL = "https://api.example.com";
const MAX_ATTEMPTS = 3;

let currentAttempt = 0; // Only use let when needed
```

### 3. Use Strict Equality (===)
```javascript
// Avoid
if (value == null) { /* ... */ }

// Prefer
if (value === null || value === undefined) { /* ... */ }
```

### 4. Initialize Variables
```javascript
// Bad
let userName;
// ... later in code
if (someCondition) {
    userName = "John";
}

// Good
let userName = ""; // or null, or appropriate default
if (someCondition) {
    userName = "John";
}
```

---

## Common Mistakes to Avoid

### 1. Using `=` Instead of `===`
```javascript
// Wrong
if (x = 5) { /* always true */ }

// Right
if (x === 5) { /* correct comparison */ }
```

### 2. Forgetting Semicolons
```javascript
// Can cause unexpected behavior
let a = 1
let b = 2
console.log(a + b) // Might work, but don't rely on it
```

### 3. Mixing Data Types Unintentionally
```javascript
let result = "5" + 5; // "55" not 10
let correct = Number("5") + 5; // 10
```

---

## Practice Exercises

### Exercise 1: Variable Declaration
Create variables for:
- Your name (string)
- Your age (number)
- Whether you're a student (boolean)
- Your favorite color (string)

### Exercise 2: Math Operations
Given two numbers, calculate and display:
- Sum
- Difference
- Product
- Quotient
- Remainder

### Exercise 3: Type Checking
Create variables of different types and use `typeof` to verify their types.

### Exercise 4: Conditional Logic
Write a program that determines if a number is positive, negative, or zero using comparison operators.

---

## Daily Checklist

- [ ] **Understand variable declaration** with `let` and `const`
- [ ] **Identify all JavaScript data types** and their characteristics
- [ ] **Use arithmetic operators** to perform basic calculations
- [ ] **Apply comparison operators** to compare values
- [ ] **Utilize logical operators** for complex conditions
- [ ] **Practice type conversion** between strings, numbers, and booleans
- [ ] **Write clean, readable code** with meaningful variable names
- [ ] **Complete all practice exercises** without copying
- [ ] **Test your code** in browser console or Node.js
- [ ] **Review common mistakes** and how to avoid them

---

## Next Day Preview

Tomorrow we'll explore **Functions and Conditions** in JavaScript. You'll learn how to:
- Create reusable functions
- Use if/else statements for decision making
- Implement switch statements for multiple conditions
- Combine functions with conditional logic

This will build directly on today's foundation of variables, data types, and operators!
