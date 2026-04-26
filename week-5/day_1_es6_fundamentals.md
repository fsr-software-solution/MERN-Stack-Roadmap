# Day 1: ES6 Fundamentals

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Understand the differences between `let`, `const`, and `var`
- Write arrow functions and understand their benefits
- Use template literals for string interpolation
- Apply destructuring to arrays and objects
- Utilize spread and rest operators effectively
- Implement default parameters in functions

---

## 📚 Introduction to ES6

ES6 (ECMAScript 2015) was a major update to JavaScript that introduced many powerful features to make the language more expressive, readable, and efficient. These features are now essential for modern JavaScript development and form the foundation for frameworks like React.

---

## 🔧 Variable Declarations: `let` vs `const` vs `var`

### `var` - The Old Way
```javascript
// Function-scoped, can be redeclared and reassigned
var name = "John";
var name = "Jane"; // No error - redeclaration allowed
name = "Bob";      // Reassignment allowed

// Hoisting - variables are moved to top
console.log(age); // undefined (not error)
var age = 25;
```

### `let` - Block-Scoped Variables
```javascript
// Block-scoped, cannot be redeclared, can be reassigned
let city = "New York";
// let city = "Boston"; // Error - cannot redeclare
city = "Chicago";      // OK - can reassign

// Block scope demonstration
if (true) {
    let blockVar = "I'm inside the block";
    console.log(blockVar); // Works here
}
// console.log(blockVar); // Error - not accessible outside block
```

### `const` - Block-Scoped Constants
```javascript
// Block-scoped, cannot be redeclared or reassigned
const PI = 3.14159;
// PI = 3.14; // Error - cannot reassign

// Objects and arrays are still mutable
const person = { name: "John", age: 25 };
person.age = 26; // OK - modifying object properties
// person = {}; // Error - cannot reassign entire object

const numbers = [1, 2, 3];
numbers.push(4); // OK - modifying array contents
// numbers = []; // Error - cannot reassign entire array
```

### 🎓 Best Practices
- Use `const` by default for all variables
- Use `let` only when you know you need to reassign
- Avoid `var` in modern JavaScript code

---

## 🏹 Arrow Functions

### Traditional Function vs Arrow Function
```javascript
// Traditional function
function add(a, b) {
    return a + b;
}

// Arrow function
const addArrow = (a, b) => a + b;

// Multiple statements need curly braces
const multiply = (a, b) => {
    const result = a * b;
    return result;
};
```

### Key Benefits of Arrow Functions
```javascript
// 1. Concise syntax
const greet = name => `Hello, ${name}!`;

// 2. No 'this' binding issues
const person = {
    name: "John",
    // Traditional function - 'this' refers to global object
    traditionalGreet: function() {
        setTimeout(function() {
            console.log("Traditional:", this.name); // undefined
        }, 1000);
    },
    
    // Arrow function - inherits 'this' from surrounding scope
    arrowGreet: function() {
        setTimeout(() => {
            console.log("Arrow:", this.name); // "John"
        }, 1000);
    }
};
```

---

## 📝 Template Literals

### String Interpolation
```javascript
const name = "John";
const age = 25;

// Old way (string concatenation)
const oldWay = "My name is " + name + " and I am " + age + " years old.";

// Template literals (much cleaner!)
const newWay = `My name is ${name} and I am ${age} years old.`;
```

### Multi-line Strings
```javascript
// Old way
const oldMultiLine = "Line 1\n" +
                    "Line 2\n" +
                    "Line 3";

// Template literals
const newMultiLine = `Line 1
Line 2
Line 3`;
```

### Expressions in Template Literals
```javascript
const price = 19.99;
const quantity = 3;
const total = `Total: $${(price * quantity).toFixed(2)}`;
console.log(total); // "Total: $59.97"
```

---

## 🎁 Destructuring

### Array Destructuring
```javascript
const colors = ["red", "green", "blue", "yellow"];

// Basic destructuring
const [first, second, third] = colors;
console.log(first, second, third); // "red green blue"

// Skipping elements
const [, , , fourth] = colors;
console.log(fourth); // "yellow"

// Default values
const [a, b, c, d, e = "purple"] = colors;
console.log(e); // "purple"

// Rest operator with destructuring
const [primary, ...secondary] = colors;
console.log(primary); // "red"
console.log(secondary); // ["green", "blue", "yellow"]
```

### Object Destructuring
```javascript
const person = {
    name: "John",
    age: 25,
    city: "New York",
    country: "USA"
};

// Basic destructuring
const { name, age } = person;
console.log(name, age); // "John 25"

// Renaming variables
const { name: fullName, age: years } = person;
console.log(fullName, years); // "John 25"

// Default values
const { name, occupation = "Developer" } = person;
console.log(occupation); // "Developer"

// Nested destructuring
const user = {
    profile: {
        name: "Jane",
        address: {
            city: "Boston",
            state: "MA"
        }
    }
};
const { profile: { name, address: { city } } } = user;
console.log(name, city); // "Jane Boston"
```

---

## 🌟 Spread & Rest Operators

### Spread Operator (`...`)
```javascript
// Spreading arrays
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = [...arr1, ...arr2]; // [1, 2, 3, 4, 5, 6]

// Adding elements to arrays
const numbers = [2, 3, 4];
const allNumbers = [1, ...numbers, 5]; // [1, 2, 3, 4, 5]

// Spreading objects
const person = { name: "John", age: 25 };
const employee = { ...person, job: "Developer" };
// { name: "John", age: 25, job: "Developer" }

// Copying objects (shallow copy)
const original = { a: 1, b: { c: 2 } };
const copy = { ...original };
copy.b.c = 3; // Affects original too (shallow copy)
```

### Rest Operator (`...`)
```javascript
// In function parameters
function sum(...numbers) {
    return numbers.reduce((total, num) => total + num, 0);
}
console.log(sum(1, 2, 3, 4)); // 10

// In destructuring
const [first, ...rest] = [1, 2, 3, 4, 5];
console.log(first); // 1
console.log(rest); // [2, 3, 4, 5]

const { name, ...details } = {
    name: "John",
    age: 25,
    city: "NYC",
    job: "Developer"
};
console.log(name); // "John"
console.log(details); // { age: 25, city: "NYC", job: "Developer" }
```

---

## 🔧 Default Parameters

### Function Default Parameters
```javascript
// Before ES6
function greet(name) {
    name = name || "Guest";
    console.log("Hello, " + name);
}

// With ES6 default parameters
function greetES6(name = "Guest", age = 18) {
    console.log(`Hello, ${name}! You are ${age} years old.`);
}

greetES6(); // "Hello, Guest! You are 18 years old."
greetES6("John", 25); // "Hello, John! You are 25 years old."

// Default parameters can be expressions
function createArray(length = 5, value = Math.random()) {
    return Array(length).fill(value);
}
console.log(createArray()); // Array of 5 random numbers
```

---

## 🛠️ Practical Examples

### Example 1: Modern Function Writing
```javascript
// Old way
function createUser(firstName, lastName, age) {
    age = age || 18;
    return {
        firstName: firstName,
        lastName: lastName,
        age: age,
        fullName: firstName + " " + lastName
    };
}

// Modern ES6 way
const createUserES6 = (firstName, lastName, age = 18) => ({
    firstName,
    lastName,
    age,
    fullName: `${firstName} ${lastName}`
});
```

### Example 2: Array Manipulation
```javascript
const users = [
    { id: 1, name: "John", active: true },
    { id: 2, name: "Jane", active: false },
    { id: 3, name: "Bob", active: true }
];

// Extract active users
const activeUsers = users.filter(user => user.active);

// Get just the names
const userNames = activeUsers.map(({ name }) => name);

// Create a summary object
const summary = {
    totalUsers: users.length,
    activeCount: activeUsers.length,
    activeUsers: userNames
};
```

---

## 🎯 Practice Exercises

### Exercise 1: Variable Scoping
```javascript
// Fix the following code to use modern JavaScript practices
var count = 0;
for (var i = 0; i < 5; i++) {
    setTimeout(function() {
        count++;
        console.log("Count:", count);
    }, 100);
}
```

### Exercise 2: Function Refactoring
```javascript
// Convert this traditional function to modern ES6 syntax
function calculatePrice(price, tax, discount) {
    tax = tax || 0.08;
    discount = discount || 0;
    var finalPrice = price + (price * tax) - discount;
    return {
        price: price,
        tax: tax,
        discount: discount,
        final: finalPrice
    };
}
```

### Exercise 3: Destructuring Practice
```javascript
const product = {
    id: 123,
    name: "Laptop",
    specs: {
        cpu: "Intel i7",
        ram: "16GB",
        storage: "512GB SSD"
    },
    price: 999.99,
    inStock: true
};

// Use destructuring to extract:
// 1. The product name
// 2. The CPU and RAM from specs
// 3. All other properties as a separate object
```

---

## ✅ Daily Checklist

- [ ] **Understand variable declarations**: Can explain the differences between `let`, `const`, and `var`
- [ ] **Write arrow functions**: Can convert traditional functions to arrow functions and understand `this` binding
- [ ] **Use template literals**: Can create multi-line strings and interpolate variables
- [ ] **Apply destructuring**: Can destructure arrays and objects, including nested structures
- [ ] **Master spread/rest operators**: Can use spread for copying/combining and rest for collecting parameters
- [ ] **Implement default parameters**: Can write functions with sensible default values
- [ ] **Complete practice exercises**: Successfully solved all three coding exercises
- [ ] **Refactor old code**: Can identify and update legacy JavaScript patterns to modern ES6

---

## 🚀 Next Steps

Tomorrow we'll dive into **Asynchronous JavaScript**, where you'll learn about callbacks, promises, and async/await. These concepts build directly on the ES6 foundation we've established today and are crucial for working with APIs and handling real-world data operations.

## 💡 Pro Tip

Start using ES6 features immediately in your code. The more you practice, the more natural these patterns will become. Modern JavaScript development expects you to be comfortable with these features, especially when working with frameworks like React!
