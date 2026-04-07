# Functions and Conditions

## Functions

Functions are reusable blocks of code that perform specific tasks.

### Function Declaration

```javascript
function greet(name) {
    return 'Hello, ' + name + '!';
}

let message = greet('Alice');
console.log(message); // "Hello, Alice!"
```

### Function Expression

```javascript
const add = function(a, b) {
    return a + b;
};

console.log(add(5, 3)); // 8
```

### Arrow Functions (ES6)

```javascript
const multiply = (a, b) => {
    return a * b;
};

// Shorter syntax for single expression
const square = (x) => x * x;

console.log(multiply(4, 5)); // 20
console.log(square(4)); // 16
```

### Parameters and Arguments

```javascript
function introduce(name, age, city) {
    console.log(`My name is ${name}, I'm ${age} years old, from ${city}.`);
}

introduce('Bob', 30, 'New York');
```

### Default Parameters

```javascript
function greet(name = 'Guest') {
    console.log('Hello, ' + name);
}

greet(); // "Hello, Guest"
greet('Alice'); // "Hello, Alice"
```

## Conditions

### if Statement

```javascript
let age = 18;

if (age >= 18) {
    console.log('You are an adult.');
}
```

### if...else Statement

```javascript
let score = 75;

if (score >= 60) {
    console.log('Passed!');
} else {
    console.log('Failed.');
}
```

### if...else if...else Statement

```javascript
let grade = 85;

if (grade >= 90) {
    console.log('A');
} else if (grade >= 80) {
    console.log('B');
} else if (grade >= 70) {
    console.log('C');
} else {
    console.log('F');
}
```

### switch Statement

```javascript
let day = 'Monday';

switch (day) {
    case 'Monday':
        console.log('Start of the week');
        break;
    case 'Friday':
        console.log('End of the work week');
        break;
    case 'Saturday':
    case 'Sunday':
        console.log('Weekend!');
        break;
    default:
        console.log('Midweek day');
}
```

### Ternary Operator

```javascript
let age = 20;
let status = (age >= 18) ? 'Adult' : 'Minor';
console.log(status); // "Adult"
```

## Truthy and Falsy Values

```javascript
// Falsy values
false
0
'' (empty string)
null
undefined
NaN

// Everything else is truthy
'hello'
[]
{}
42
```

## Complete Example: Calculator

```javascript
// Calculator functions
function add(a, b) {
    return a + b;
}

function subtract(a, b) {
    return a - b;
}

function multiply(a, b) {
    return a * b;
}

function divide(a, b) {
    if (b === 0) {
        return 'Cannot divide by zero';
    }
    return a / b;
}

// Calculator function
function calculate(a, b, operator) {
    switch (operator) {
        case '+':
            return add(a, b);
        case '-':
            return subtract(a, b);
        case '*':
            return multiply(a, b);
        case '/':
            return divide(a, b);
        default:
            return 'Invalid operator';
    }
}

// Test
console.log(calculate(10, 5, '+')); // 15
console.log(calculate(10, 5, '-')); // 5
console.log(calculate(10, 5, '*')); // 50
console.log(calculate(10, 5, '/')); // 2
```

## Key Takeaways

- Functions are reusable code blocks
- Use `function` keyword or arrow syntax
- Parameters pass data into functions
- `return` sends data back from functions
- `if`, `else if`, `else` for conditions
- `switch` for multiple conditions
- Ternary operator for simple conditions
- Understand truthy and falsy values