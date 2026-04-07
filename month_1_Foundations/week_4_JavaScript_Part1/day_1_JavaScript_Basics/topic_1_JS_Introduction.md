# JavaScript Introduction

## What is JavaScript?

JavaScript is a programming language that adds interactivity and dynamic behavior to websites. It's one of the three core technologies of the web, alongside HTML and CSS.

## What Can JavaScript Do?

- **Manipulate HTML** - Change content, attributes, and styles
- **Handle events** - Respond to clicks, input, page loads
- **Validate forms** - Check user input before submission
- **Animate elements** - Create visual effects
- **Fetch data** - Load content without page refresh (AJAX)
- **Store data** - Use localStorage and sessionStorage

## Adding JavaScript to HTML

### 1. Inline JavaScript

```html
<button onclick="alert('Hello!')">Click Me</button>
```

### 2. Internal JavaScript

```html
<script>
    function sayHello() {
        alert('Hello World!');
    }
</script>

<button onclick="sayHello()">Click Me</button>
```

### 3. External JavaScript (Recommended)

```html
<!-- In HTML -->
<script src="script.js"></script>
```

```javascript
// In script.js
function sayHello() {
    alert('Hello World!');
}
```

## Variables

Variables store data values.

### let (Block-scoped, can be reassigned)

```javascript
let name = 'John';
let age = 25;
age = 26; // OK, can be reassigned
```

### const (Block-scoped, cannot be reassigned)

```javascript
const PI = 3.14159;
const name = 'Jane';
// name = 'Bob'; // Error: cannot reassign const
```

### var (Function-scoped, avoid using)

```javascript
var oldWay = 'This still works but avoid it';
```

## Data Types

### Primitive Types

```javascript
// String
let text = 'Hello World';
let name = "John";

// Number
let age = 25;
let price = 19.99;

// Boolean
let isActive = true;
let isComplete = false;

// Null
let empty = null;

// Undefined
let notDefined;

// Symbol (ES6)
let id = Symbol('id');
```

### Reference Types

```javascript
// Object
let person = {
    name: 'John',
    age: 25,
    isStudent: false
};

// Array
let colors = ['red', 'green', 'blue'];

// Function
function greet() {
    console.log('Hello!');
}
```

## Operators

### Arithmetic Operators

```javascript
let a = 10;
let b = 3;

console.log(a + b);  // 13 (addition)
console.log(a - b);  // 7 (subtraction)
console.log(a * b);  // 30 (multiplication)
console.log(a / b);  // 3.333... (division)
console.log(a % b);  // 1 (modulus/remainder)
console.log(a ** b); // 1000 (exponentiation)
```

### Assignment Operators

```javascript
let x = 10;
x += 5;  // x = x + 5 = 15
x -= 3;  // x = x - 3 = 12
x *= 2;  // x = x * 2 = 24
x /= 4;  // x = x / 4 = 6
```

### Comparison Operators

```javascript
console.log(5 == '5');   // true (loose equality)
console.log(5 === '5');  // false (strict equality)
console.log(5 != '5');   // false
console.log(5 !== '5');  // true
console.log(5 > 3);      // true
console.log(5 < 3);      // false
console.log(5 >= 5);     // true
console.log(5 <= 4);     // false
```

### Logical Operators

```javascript
let a = true;
let b = false;

console.log(a && b);  // false (AND)
console.log(a || b);  // true (OR)
console.log(!a);      // false (NOT)
```

## Console Methods

```javascript
console.log('Regular message');      // Regular output
console.warn('Warning message');     // Warning
console.error('Error message');      // Error
console.info('Info message');        // Info
console.table({name: 'John', age: 25}); // Table format
```

## Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JavaScript Basics</title>
</head>
<body>
    <h1>JavaScript Introduction</h1>
    
    <button id="greetBtn">Greet</button>
    <button id="calcBtn">Calculate</button>
    
    <p id="output"></p>

    <script src="script.js"></script>
</body>
</html>
```

```javascript
// script.js

// Variables
let greeting = 'Hello, World!';
const appName = 'JS Basics';

// Function
function greet() {
    let name = prompt('What is your name?');
    let message = greeting + ' My name is ' + name;
    document.getElementById('output').textContent = message;
    console.log(message);
}

// Event listener
document.getElementById('greetBtn').addEventListener('click', greet);

// Calculator function
function calculate() {
    let num1 = 10;
    let num2 = 5;
    let sum = num1 + num2;
    let product = num1 * num2;
    
    console.log('Sum:', sum);
    console.log('Product:', product);
    
    document.getElementById('output').textContent = 
        `Sum: ${sum}, Product: ${product}`;
}

document.getElementById('calcBtn').addEventListener('click', calculate);
```

## Key Takeaways

- JavaScript adds interactivity to websites
- Use `let` for variables that change, `const` for constants
- Data types: string, number, boolean, null, undefined, object, array
- Operators: arithmetic, assignment, comparison, logical
- Add JS via inline, internal, or external scripts
- Use `console.log()` for debugging
- External scripts are recommended for organization