# Day 2: Functions + Conditions

## Introduction to Functions

Functions are the building blocks of JavaScript programs. They allow you to group related code together, give it a name, and reuse it multiple times. Think of functions as recipes - you define them once and can use them whenever you need to perform the same task.

### Why Use Functions?

- **Reusability**: Write once, use many times
- **Organization**: Group related code together
- **Maintainability**: Easy to update in one place
- **Readability**: Makes code easier to understand
- **Testing**: Can test individual pieces of code

---

## Creating Functions

### Function Declaration
The most traditional way to create functions:

```javascript
function greetUser() {
    console.log("Hello, welcome to JavaScript!");
}

// Call the function
greetUser(); // Output: Hello, welcome to JavaScript!
```

### Function with Parameters
Parameters are inputs that functions can work with:

```javascript
function greetPerson(name) {
    console.log(`Hello, ${name}!`);
}

greetPerson("Alice"); // Output: Hello, Alice!
greetPerson("Bob");   // Output: Hello, Bob!
```

### Function with Multiple Parameters
```javascript
function addNumbers(num1, num2) {
    return num1 + num2;
}

let result = addNumbers(5, 3);
console.log(result); // Output: 8
```

### Function with Return Value
The `return` statement sends a value back from the function:

```javascript
function multiply(a, b) {
    return a * b;
    // Any code after return won't execute
}

let product = multiply(4, 7);
console.log(product); // Output: 28
```

---

## Function Expressions

Functions can also be stored in variables:

```javascript
const sayHello = function(name) {
    return `Hello, ${name}!`;
};

console.log(sayHello("World")); // Output: Hello, World!
```

### Arrow Functions (ES6)
A more concise way to write functions:

```javascript
// Traditional function
const add = function(a, b) {
    return a + b;
};

// Arrow function
const addArrow = (a, b) => a + b;

console.log(addArrow(10, 5)); // Output: 15
```

#### Arrow Function Variations

```javascript
// No parameters
const logHello = () => console.log("Hello!");

// One parameter (parentheses optional)
const square = x => x * x;

// Multiple parameters
const addThree = (a, b, c) => a + b + c;

// Multiple lines (need braces and return)
const calculateArea = (width, height) => {
    let area = width * height;
    return area;
};
```

---

## Function Scope and Variables

### Global vs Local Scope
```javascript
let globalVar = "I'm global!";

function testScope() {
    let localVar = "I'm local!";
    console.log(globalVar); // Can access global
    console.log(localVar);  // Can access local
}

testScope();
console.log(globalVar); // Works
// console.log(localVar);  // Error: localVar is not defined
```

### Function Parameters are Local
```javascript
function modifyValue(x) {
    x = x * 2; // Only changes the local copy
    console.log("Inside function:", x);
}

let num = 5;
modifyValue(num); // Inside function: 10
console.log("Outside function:", num); // Outside function: 5
```

---

## Conditional Statements

Conditional statements allow your program to make decisions and execute different code based on different conditions.

### If Statement
The simplest form of conditional:

```javascript
let age = 18;

if (age >= 18) {
    console.log("You are an adult!");
}
```

### If-Else Statement
Provides an alternative when the condition is false:

```javascript
let weather = "sunny";

if (weather === "sunny") {
    console.log("Wear sunglasses!");
} else {
    console.log("Bring an umbrella!");
}
```

### If-Else If-Else Chain
Multiple conditions to check:

```javascript
let grade = 85;

if (grade >= 90) {
    console.log("A - Excellent!");
} else if (grade >= 80) {
    console.log("B - Good job!");
} else if (grade >= 70) {
    console.log("C - Fair!");
} else if (grade >= 60) {
    console.log("D - Needs improvement!");
} else {
    console.log("F - See me after class!");
}
```

### Nested If Statements
Conditions inside other conditions:

```javascript
let age = 25;
let hasLicense = true;

if (age >= 18) {
    if (hasLicense) {
        console.log("You can drive!");
    } else {
        console.log("Get a license first!");
    }
} else {
    console.log("You're too young to drive!");
}
```

---

## Switch Statement

A cleaner way to handle multiple conditions based on a single value:

```javascript
let day = "Monday";

switch (day) {
    case "Monday":
        console.log("Start of the work week!");
        break;
    case "Tuesday":
    case "Wednesday":
    case "Thursday":
        console.log("Midweek days!");
        break;
    case "Friday":
        console.log("TGIF!");
        break;
    case "Saturday":
    case "Sunday":
        console.log("Weekend!");
        break;
    default:
        console.log("Invalid day!");
}
```

### Switch with Expressions
```javascript
let score = 85;

switch (true) {
    case score >= 90:
        console.log("A grade");
        break;
    case score >= 80:
        console.log("B grade");
        break;
    case score >= 70:
        console.log("C grade");
        break;
    default:
        console.log("Need improvement");
}
```

---

## Combining Functions and Conditions

Functions become powerful when combined with conditional logic:

### Example 1: Age Validator
```javascript
function checkAge(age) {
    if (age < 0) {
        return "Invalid age!";
    } else if (age < 13) {
        return "Child";
    } else if (age < 20) {
        return "Teenager";
    } else if (age < 65) {
        return "Adult";
    } else {
        return "Senior";
    }
}

console.log(checkAge(25)); // Adult
console.log(checkAge(8));  // Child
```

### Example 2: Grade Calculator
```javascript
function calculateGrade(score) {
    if (score > 100 || score < 0) {
        return "Invalid score!";
    }
    
    if (score >= 90) return 'A';
    if (score >= 80) return 'B';
    if (score >= 70) return 'C';
    if (score >= 60) return 'D';
    return 'F';
}

console.log(calculateGrade(85)); // B
console.log(calculateGrade(92)); // A
```

### Example 3: Even/Odd Checker
```javascript
function isEven(number) {
    return number % 2 === 0;
}

function checkNumber(num) {
    if (isEven(num)) {
        return `${num} is even`;
    } else {
        return `${num} is odd`;
    }
}

console.log(checkNumber(4)); // 4 is even
console.log(checkNumber(7)); // 7 is odd
```

---

## Advanced Function Concepts

### Default Parameters
```javascript
function greet(name = "Guest", greeting = "Hello") {
    return `${greeting}, ${name}!`;
}

console.log(greet());                    // Hello, Guest!
console.log(greet("Alice"));             // Hello, Alice!
console.log(greet("Bob", "Good morning")); // Good morning, Bob!
```

### Rest Parameters
```javascript
function sumAll(...numbers) {
    return numbers.reduce((total, num) => total + num, 0);
}

console.log(sumAll(1, 2, 3));      // 6
console.log(sumAll(1, 2, 3, 4, 5)); // 15
```

### Function as Parameters
```javascript
function calculate(operation, a, b) {
    return operation(a, b);
}

function add(x, y) { return x + y; }
function multiply(x, y) { return x * y; }

console.log(calculate(add, 5, 3));      // 8
console.log(calculate(multiply, 5, 3)); // 15
```

---

## Practical Examples

### Example 1: Temperature Converter
```javascript
function celsiusToFahrenheit(celsius) {
    return (celsius * 9/5) + 32;
}

function fahrenheitToCelsius(fahrenheit) {
    return (fahrenheit - 32) * 5/9;
}

function getTemperatureAdvice(temp, scale) {
    if (scale === 'C') {
        if (temp <= 0) return "Freezing! Stay indoors!";
        if (temp <= 10) return "Cold, wear a jacket!";
        if (temp <= 20) return "Cool, perfect weather!";
        if (temp <= 30) return "Warm and pleasant!";
        return "Hot! Stay hydrated!";
    } else {
        // Convert to Celsius for the logic
        let celsius = fahrenheitToCelsius(temp);
        return getTemperatureAdvice(celsius, 'C');
    }
}

console.log(getTemperatureAdvice(25, 'C')); // Cool, perfect weather!
console.log(getTemperatureAdvice(77, 'F')); // Cool, perfect weather!
```

### Example 2: Simple Calculator
```javascript
function calculator(num1, operator, num2) {
    switch (operator) {
        case '+':
            return num1 + num2;
        case '-':
            return num1 - num2;
        case '*':
            return num1 * num2;
        case '/':
            if (num2 === 0) return "Cannot divide by zero!";
            return num1 / num2;
        case '%':
            return num1 % num2;
        default:
            return "Invalid operator!";
    }
}

console.log(calculator(10, '+', 5)); // 15
console.log(calculator(10, '/', 2)); // 5
console.log(calculator(10, '/', 0)); // Cannot divide by zero!
```

### Example 3: Login Validator
```javascript
function validateLogin(username, password) {
    if (!username || !password) {
        return "Please enter both username and password";
    }
    
    if (username.length < 3) {
        return "Username must be at least 3 characters";
    }
    
    if (password.length < 6) {
        return "Password must be at least 6 characters";
    }
    
    if (username === "admin" && password === "password123") {
        return "Login successful! Welcome, Admin!";
    }
    
    return "Invalid username or password";
}

console.log(validateLogin("admin", "password123")); // Login successful!
console.log(validateLogin("user", "123")); // Password must be at least 6 characters
```

---

## Best Practices

### 1. Use Descriptive Function Names
```javascript
// Bad
function x(a, b) { return a + b; }

// Good
function addNumbers(num1, num2) { return num1 + b; }
```

### 2. Keep Functions Small and Focused
```javascript
// Bad - does too many things
function processUser(userData) {
    // validate data
    // save to database
    // send email
    // log activity
    // return result
}

// Good - each function has one responsibility
function validateUserData(userData) { /* ... */ }
function saveUserToDatabase(userData) { /* ... */ }
function sendWelcomeEmail(userData) { /* ... */ }
```

### 3. Use Early Returns
```javascript
// Bad - nested conditions
function checkPermission(user) {
    if (user) {
        if (user.isLoggedIn) {
            if (user.role === 'admin') {
                return true;
            } else {
                return false;
            }
        } else {
            return false;
        }
    } else {
        return false;
    }
}

// Good - early returns
function checkPermission(user) {
    if (!user) return false;
    if (!user.isLoggedIn) return false;
    if (user.role !== 'admin') return false;
    return true;
}
```

### 4. Use Default Parameters Instead of Checks
```javascript
// Bad
function greet(name) {
    if (!name) {
        name = "Guest";
    }
    return `Hello, ${name}`;
}

// Good
function greet(name = "Guest") {
    return `Hello, ${name}`;
}
```

---

## Common Mistakes to Avoid

### 1. Forgetting Return Statements
```javascript
// Wrong - no return
function add(a, b) {
    a + b; // Calculates but doesn't return
}
console.log(add(2, 3)); // undefined

// Right
function add(a, b) {
    return a + b;
}
```

### 2. Using Assignment Instead of Comparison
```javascript
// Wrong
if (x = 5) { /* always true */ }

// Right
if (x === 5) { /* proper comparison */ }
```

### 3. Not Breaking in Switch Statements
```javascript
// Wrong - fallthrough
switch (day) {
    case "Monday":
        console.log("Monday");
    case "Tuesday":
        console.log("Tuesday"); // This also runs on Monday!
}

// Right
switch (day) {
    case "Monday":
        console.log("Monday");
        break;
    case "Tuesday":
        console.log("Tuesday");
        break;
}
```

---

## Practice Exercises

### Exercise 1: Basic Functions
Create functions that:
- Calculate the area of a rectangle
- Convert minutes to hours
- Check if a number is positive

### Exercise 2: Conditional Logic
Write a function that takes a person's age and returns:
- "Child" if under 13
- "Teen" if 13-19
- "Adult" if 20-64
- "Senior" if 65 or older

### Exercise 3: Calculator Function
Create a calculator function that takes two numbers and an operator (+, -, *, /) and returns the result.

### Exercise 4: Grade Classification
Write a function that takes a numerical score (0-100) and returns the letter grade (A, B, C, D, F).

### Exercise 5: Password Validator
Create a function that validates passwords based on:
- At least 8 characters
- Contains both letters and numbers
- Contains at least one uppercase letter

---

## Daily Checklist

- [ ] **Understand function declaration** and function expressions
- [ ] **Create functions with parameters** and return values
- [ ] **Use arrow functions** for concise syntax
- [ ] **Implement if-else statements** for decision making
- [ ] **Use switch statements** for multiple conditions
- [ ] **Combine functions with conditions** for complex logic
- [ ] **Apply best practices** for clean, readable code
- [ ] **Complete all practice exercises** independently
- [ ] **Debug common mistakes** in your own code
- [ ] **Test functions with different inputs** to ensure they work correctly

---

## Next Day Preview

Tomorrow we'll explore **Arrays and Objects** in JavaScript. You'll learn how to:
- Create and manipulate arrays
- Use array methods like map, filter, and reduce
- Work with objects and JSON data
- Combine arrays and objects for complex data structures

This will build on your function knowledge and enable you to work with collections of data!
