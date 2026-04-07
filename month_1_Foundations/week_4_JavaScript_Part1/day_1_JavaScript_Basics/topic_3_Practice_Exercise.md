# Practice Exercise: Simple Scripts in Browser Console

## Objective

Practice JavaScript basics by writing simple scripts in the browser console. This exercise will help you get comfortable with variables, data types, operators, and basic functions.

## Getting Started

### Open Browser Console

1. **Chrome/Edge:** Right-click → Inspect → Console tab
2. **Firefox:** Right-click → Inspect Element → Console tab
3. **Safari:** Develop → Show JavaScript Console

### Alternative: Create HTML File

```html
<!DOCTYPE html>
<html>
<head>
    <title>JS Practice</title>
</head>
<body>
    <h1>JavaScript Practice</h1>
    <script src="practice.js"></script>
</body>
</html>
```

## Exercises

### Exercise 1: Variables and Data Types

```javascript
// 1. Declare variables
let name = 'Your Name';
let age = 25;
let isStudent = true;
let hobbies = ['coding', 'reading', 'gaming'];

// 2. Log them to console
console.log('Name:', name);
console.log('Age:', age);
console.log('Is Student:', isStudent);
console.log('Hobbies:', hobbies);

// 3. Check types
console.log(typeof name);    // "string"
console.log(typeof age);     // "number"
console.log(typeof isStudent); // "boolean"
console.log(typeof hobbies); // "object"
```

### Exercise 2: Operators

```javascript
// 1. Arithmetic
let a = 10;
let b = 3;

console.log('Addition:', a + b);      // 13
console.log('Subtraction:', a - b);   // 7
console.log('Multiplication:', a * b); // 30
console.log('Division:', a / b);      // 3.333...
console.log('Modulus:', a % b);       // 1

// 2. Comparison
console.log(a > b);    // true
console.log(a === b);  // false
console.log(a !== b);  // true

// 3. Logical
let x = true;
let y = false;
console.log(x && y);  // false (AND)
console.log(x || y);  // true (OR)
console.log(!x);      // false (NOT)
```

### Exercise 3: Simple Calculator

```javascript
// Create calculator functions
function add(num1, num2) {
    return num1 + num2;
}

function subtract(num1, num2) {
    return num1 - num2;
}

function multiply(num1, num2) {
    return num1 * num2;
}

function divide(num1, num2) {
    if (num2 === 0) {
        return 'Cannot divide by zero!';
    }
    return num1 / num2;
}

// Test the calculator
console.log('10 + 5 =', add(10, 5));
console.log('10 - 5 =', subtract(10, 5));
console.log('10 * 5 =', multiply(10, 5));
console.log('10 / 5 =', divide(10, 5));
console.log('10 / 0 =', divide(10, 0));
```

### Exercise 4: Temperature Converter

```javascript
// Convert Celsius to Fahrenheit
function celsiusToFahrenheit(celsius) {
    return (celsius * 9/5) + 32;
}

// Convert Fahrenheit to Celsius
function fahrenheitToCelsius(fahrenheit) {
    return (fahrenheit - 32) * 5/9;
}

// Test
console.log('25°C =', celsiusToFahrenheit(25), '°F');
console.log('77°F =', fahrenheitToCelsius(77), '°C');
```

### Exercise 5: Age Checker

```javascript
function checkAge(age) {
    if (age < 0) {
        return 'Invalid age!';
    } else if (age < 13) {
        return 'Child';
    } else if (age < 20) {
        return 'Teenager';
    } else if (age < 65) {
        return 'Adult';
    } else {
        return 'Senior';
    }
}

// Test
console.log('Age 5:', checkAge(5));      // Child
console.log('Age 15:', checkAge(15));    // Teenager
console.log('Age 30:', checkAge(30));    // Adult
console.log('Age 70:', checkAge(70));    // Senior
```

### Exercise 6: Greeting Generator

```javascript
function generateGreeting(name, hour) {
    let greeting;
    
    if (hour >= 5 && hour < 12) {
        greeting = 'Good morning';
    } else if (hour >= 12 && hour < 18) {
        greeting = 'Good afternoon';
    } else if (hour >= 18 && hour < 22) {
        greeting = 'Good evening';
    } else {
        greeting = 'Good night';
    }
    
    return `${greeting}, ${name}!`;
}

// Test
console.log(generateGreeting('Alice', 9));   // Good morning, Alice!
console.log(generateGreeting('Bob', 14));    // Good afternoon, Bob!
console.log(generateGreeting('Carol', 20));  // Good evening, Carol!
console.log(generateGreeting('Dave', 2));    // Good night, Dave!
```

## Checklist

- [ ] Opened browser console
- [ ] Created variables with different data types
- [ ] Used arithmetic operators
- [ ] Used comparison operators
- [ ] Used logical operators
- [ ] Created functions
- [ ] Used if/else conditions
- [ ] Tested all exercises

## Key Takeaways

- Use `let` and `const` for variables
- JavaScript has dynamic typing
- Operators work with numbers and strings
- Functions are reusable code blocks
- Conditions control program flow
- Test code in browser console
- Practice makes perfect!