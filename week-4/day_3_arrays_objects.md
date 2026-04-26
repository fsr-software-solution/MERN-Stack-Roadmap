# Day 3: Arrays + Objects

## Introduction to Arrays

Arrays are ordered collections of values that can hold multiple items of different data types. Think of arrays as containers that store lists of related items, like a shopping list, a list of students, or a collection of colors.

### Why Use Arrays?

- **Store multiple values** in a single variable
- **Maintain order** of elements
- **Access elements** by their position (index)
- **Perform operations** on entire collections
- **Essential for data management** in applications

---

## Creating Arrays

### Array Literal (Most Common)
```javascript
let fruits = ["apple", "banana", "orange"];
let numbers = [1, 2, 3, 4, 5];
let mixed = ["hello", 42, true, null];
let empty = [];
```

### Array Constructor
```javascript
let arr1 = new Array("a", "b", "c");
let arr2 = new Array(5); // Creates array with 5 empty slots
```

### Accessing Array Elements
Arrays use zero-based indexing (first element is at index 0):

```javascript
let colors = ["red", "green", "blue", "yellow"];

console.log(colors[0]); // "red"
console.log(colors[2]); // "blue"
console.log(colors[colors.length - 1]); // "yellow" (last element)
```

---

## Basic Array Operations

### Getting Array Length
```javascript
let animals = ["dog", "cat", "bird"];
console.log(animals.length); // 3
```

### Modifying Elements
```javascript
let cars = ["Toyota", "Honda", "Ford"];
cars[1] = "BMW"; // Change element at index 1
console.log(cars); // ["Toyota", "BMW", "Ford"]
```

### Adding Elements
```javascript
let numbers = [1, 2, 3];

// Add to end
numbers.push(4); // [1, 2, 3, 4]

// Add to beginning
numbers.unshift(0); // [0, 1, 2, 3, 4]

// Add at specific position
numbers.splice(2, 0, 1.5); // [0, 1, 1.5, 2, 3, 4]
```

### Removing Elements
```javascript
let fruits = ["apple", "banana", "orange", "grape"];

// Remove from end
let last = fruits.pop(); // "apple", ["apple", "banana", "orange"]

// Remove from beginning
let first = fruits.shift(); // "apple", ["banana", "orange", "grape"]

// Remove from specific position
fruits.splice(1, 1); // ["banana", "grape"] (removed "orange")
```

---

## Essential Array Methods

### Iterating Arrays

#### forEach()
```javascript
let numbers = [1, 2, 3, 4, 5];

numbers.forEach(function(num) {
    console.log(num * 2);
});

// With arrow function
numbers.forEach(num => console.log(num * 2));
```

#### map() - Transform Array
```javascript
let numbers = [1, 2, 3, 4, 5];
let doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

let names = ["alice", "bob", "charlie"];
let capitalized = names.map(name => name.toUpperCase());
console.log(capitalized); // ["ALICE", "BOB", "CHARLIE"]
```

#### filter() - Select Elements
```javascript
let numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
let evenNumbers = numbers.filter(num => num % 2 === 0);
console.log(evenNumbers); // [2, 4, 6, 8, 10]

let words = ["hello", "world", "javascript", "code"];
let longWords = words.filter(word => word.length > 5);
console.log(longWords); // ["javascript"]
```

#### reduce() - Accumulate Values
```javascript
let numbers = [1, 2, 3, 4, 5];
let sum = numbers.reduce((total, num) => total + num, 0);
console.log(sum); // 15

let products = [
    {name: "Laptop", price: 1000},
    {name: "Phone", price: 500},
    {name: "Tablet", price: 300}
];
let totalCost = products.reduce((total, product) => total + product.price, 0);
console.log(totalCost); // 1800
```

### Finding Elements

#### find() - Find First Match
```javascript
let users = [
    {id: 1, name: "Alice", age: 25},
    {id: 2, name: "Bob", age: 30},
    {id: 3, name: "Charlie", age: 35}
];

let user = users.find(u => u.id === 2);
console.log(user); // {id: 2, name: "Bob", age: 30}
```

#### findIndex() - Find Index of Element
```javascript
let numbers = [10, 20, 30, 40, 50];
let index = numbers.findIndex(num => num > 25);
console.log(index); // 2
```

#### includes() - Check if Element Exists
```javascript
let fruits = ["apple", "banana", "orange"];
console.log(fruits.includes("banana")); // true
console.log(fruits.includes("grape")); // false
```

### Combining and Splitting

#### concat() - Join Arrays
```javascript
let arr1 = [1, 2, 3];
let arr2 = [4, 5, 6];
let combined = arr1.concat(arr2);
console.log(combined); // [1, 2, 3, 4, 5, 6]

// Spread operator (modern approach)
let combined2 = [...arr1, ...arr2];
console.log(combined2); // [1, 2, 3, 4, 5, 6]
```

#### slice() - Extract Portion
```javascript
let numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// From index 2 to 5 (5 not included)
let subset = numbers.slice(2, 5);
console.log(subset); // [3, 4, 5]

// From index 3 to end
let fromThree = numbers.slice(3);
console.log(fromThree); // [4, 5, 6, 7, 8, 9, 10]
```

#### join() - Convert to String
```javascript
let words = ["Hello", "world", "JavaScript"];
let sentence = words.join(" ");
console.log(sentence); // "Hello world JavaScript"

let csv = ["Name,Age,City", "Alice,25,NYC", "Bob,30,LA"];
let data = csv.join("\n");
console.log(data);
```

---

## Introduction to Objects

Objects are collections of key-value pairs that represent real-world entities. Unlike arrays that use numeric indices, objects use named properties to store and access data.

### Why Use Objects?

- **Represent real-world entities** (users, products, cars)
- **Organize related data** with meaningful names
- **Create complex data structures**
- **Model relationships** between different pieces of data
- **Foundation for JSON** and API communication

---

## Creating Objects

### Object Literal (Most Common)
```javascript
let person = {
    name: "John Doe",
    age: 30,
    city: "New York",
    isStudent: false
};

let car = {
    make: "Toyota",
    model: "Camry",
    year: 2022,
    features: ["GPS", "Bluetooth", "Backup Camera"]
};
```

### Object Constructor
```javascript
let user = new Object();
user.name = "Jane Smith";
user.age = 25;
user.email = "jane@example.com";
```

### Accessing Object Properties

#### Dot Notation
```javascript
let person = {
    name: "Alice",
    age: 25,
    city: "Boston"
};

console.log(person.name); // "Alice"
console.log(person.age);  // 25
```

#### Bracket Notation
```javascript
console.log(person["name"]); // "Alice"
console.log(person["age"]);  // 25

// Useful for dynamic property names
let propertyName = "city";
console.log(person[propertyName]); // "Boston"
```

---

## Working with Objects

### Adding and Modifying Properties
```javascript
let student = {
    name: "Bob",
    grade: "A"
};

// Add new property
student.age = 20;
student["major"] = "Computer Science";

// Modify existing property
student.grade = "A+";

console.log(student);
// {
//   name: "Bob",
//   grade: "A+",
//   age: 20,
//   major: "Computer Science"
// }
```

### Deleting Properties
```javascript
let person = {
    name: "Alice",
    age: 25,
    city: "NYC",
    job: "Developer"
};

delete person.job;
console.log(person); // {name: "Alice", age: 25, city: "NYC"}
```

### Checking if Property Exists
```javascript
let car = {
    make: "Honda",
    model: "Civic",
    year: 2021
};

console.log("make" in car);        // true
console.log(car.hasOwnProperty("make")); // true
console.log("color" in car);       // false
```

---

## Object Methods

### Object.keys() - Get All Keys
```javascript
let person = {
    name: "John",
    age: 30,
    city: "NYC"
};

let keys = Object.keys(person);
console.log(keys); // ["name", "age", "city"]
```

### Object.values() - Get All Values
```javascript
let values = Object.values(person);
console.log(values); // ["John", 30, "NYC"]
```

### Object.entries() - Get Key-Value Pairs
```javascript
let entries = Object.entries(person);
console.log(entries); // [["name", "John"], ["age", 30], ["city", "NYC"]]
```

### Object.assign() - Merge Objects
```javascript
let obj1 = {a: 1, b: 2};
let obj2 = {c: 3, d: 4};
let merged = Object.assign({}, obj1, obj2);
console.log(merged); // {a: 1, b: 2, c: 3, d: 4}

// Spread operator (modern approach)
let merged2 = {...obj1, ...obj2};
console.log(merged2); // {a: 1, b: 2, c: 3, d: 4}
```

---

## Methods in Objects

Objects can contain functions as properties:

```javascript
let calculator = {
    add: function(a, b) {
        return a + b;
    },
    
    subtract: (a, b) => a - b,
    
    multiply(a, b) {
        return a * b;
    }
};

console.log(calculator.add(5, 3));      // 8
console.log(calculator.subtract(10, 4)); // 6
console.log(calculator.multiply(3, 7));  // 21
```

### Using 'this' Keyword
```javascript
let person = {
    name: "Alice",
    age: 25,
    
    introduce: function() {
        return `Hi, I'm ${this.name} and I'm ${this.age} years old.`;
    },
    
    haveBirthday: function() {
        this.age++;
        return `Happy birthday ${this.name}! You are now ${this.age}.`;
    }
};

console.log(person.introduce()); // Hi, I'm Alice and I'm 25 years old.
console.log(person.haveBirthday()); // Happy birthday Alice! You are now 26.
```

---

## JSON (JavaScript Object Notation)

JSON is a lightweight data interchange format that's easy for humans to read and write, and easy for machines to parse and generate.

### Stringify - Convert Object to JSON String
```javascript
let user = {
    name: "John Doe",
    age: 30,
    email: "john@example.com",
    isActive: true
};

let jsonString = JSON.stringify(user);
console.log(jsonString);
// '{"name":"John Doe","age":30,"email":"john@example.com","isActive":true}'
```

### Parse - Convert JSON String to Object
```javascript
let jsonString = '{"name":"Jane Smith","age":25,"city":"Boston"}';
let userObject = JSON.parse(jsonString);
console.log(userObject.name); // "Jane Smith"
```

---

## Practical Examples

### Example 1: Student Management System
```javascript
let students = [
    {
        id: 1,
        name: "Alice Johnson",
        grades: [85, 92, 78, 95],
        isActive: true
    },
    {
        id: 2,
        name: "Bob Smith",
        grades: [76, 88, 92, 84],
        isActive: true
    },
    {
        id: 3,
        name: "Charlie Brown",
        grades: [95, 98, 94, 97],
        isActive: false
    }
];

// Calculate average grade for each student
let studentsWithAverages = students.map(student => {
    let average = student.grades.reduce((sum, grade) => sum + grade, 0) / student.grades.length;
    return {
        ...student,
        averageGrade: Math.round(average * 100) / 100
    };
});

// Find active students with average above 85
let topActiveStudents = studentsWithAverages.filter(student => 
    student.isActive && student.averageGrade > 85
);

console.log(topActiveStudents);
```

### Example 2: Product Inventory
```javascript
let inventory = {
    products: [
        {id: 1, name: "Laptop", price: 999, stock: 10, category: "Electronics"},
        {id: 2, name: "Mouse", price: 25, stock: 50, category: "Electronics"},
        {id: 3, name: "Book", price: 15, stock: 30, category: "Books"},
        {id: 4, name: "Keyboard", price: 75, stock: 20, category: "Electronics"}
    ],
    
    getProductById: function(id) {
        return this.products.find(product => product.id === id);
    },
    
    getProductsByCategory: function(category) {
        return this.products.filter(product => product.category === category);
    },
    
    getTotalValue: function() {
        return this.products.reduce((total, product) => 
            total + (product.price * product.stock), 0
        );
    },
    
    addProduct: function(product) {
        this.products.push(product);
    }
};

console.log(inventory.getProductById(2));
console.log(inventory.getProductsByCategory("Electronics"));
console.log("Total inventory value:", inventory.getTotalValue());
```

### Example 3: To-Do List Manager
```javascript
let todoList = {
    tasks: [
        {id: 1, text: "Learn JavaScript", completed: true, priority: "high"},
        {id: 2, text: "Build a project", completed: false, priority: "medium"},
        {id: 3, text: "Review code", completed: false, priority: "low"}
    ],
    
    addTask: function(text, priority = "medium") {
        let newTask = {
            id: this.tasks.length + 1,
            text: text,
            completed: false,
            priority: priority
        };
        this.tasks.push(newTask);
        return newTask;
    },
    
    completeTask: function(id) {
        let task = this.tasks.find(t => t.id === id);
        if (task) {
            task.completed = true;
            return true;
        }
        return false;
    },
    
    getCompletedTasks: function() {
        return this.tasks.filter(task => task.completed);
    },
    
    getPendingTasks: function() {
        return this.tasks.filter(task => !task.completed);
    },
    
    getTasksByPriority: function(priority) {
        return this.tasks.filter(task => task.priority === priority);
    }
};

todoList.addTask("Practice arrays", "high");
todoList.completeTask(1);
console.log("Pending tasks:", todoList.getPendingTasks());
```

---

## Best Practices

### 1. Use Descriptive Property Names
```javascript
// Bad
let obj = {n: "John", a: 25, c: "NYC"};

// Good
let person = {name: "John", age: 25, city: "NYC"};
```

### 2. Keep Objects Focused
```javascript
// Bad - object does too much
let user = {
    name: "John",
    email: "john@example.com",
    saveToDatabase: function() { /* ... */ },
    sendEmail: function() { /* ... */ },
    validateInput: function() { /* ... */ }
};

// Good - separate concerns
let user = {name: "John", email: "john@example.com"};
let userService = {
    saveToDatabase: function(user) { /* ... */ },
    sendEmail: function(user) { /* ... */ }
};
```

### 3. Use Array Methods Appropriately
```javascript
// Bad - manual iteration
let doubled = [];
for (let i = 0; i < numbers.length; i++) {
    doubled.push(numbers[i] * 2);
}

// Good - use map
let doubled = numbers.map(num => num * 2);
```

### 4. Avoid Mutating Original Arrays
```javascript
// Bad - modifies original
function removeFirst(arr) {
    return arr.shift();
}

// Good - returns new array
function removeFirst(arr) {
    return arr.slice(1);
}
```

---

## Common Mistakes to Avoid

### 1. Confusing Arrays and Objects
```javascript
// Wrong
let person = ["John", 25, "NYC"]; // Array
console.log(person.name); // undefined

// Right
let person = {name: "John", age: 25, city: "NYC"}; // Object
console.log(person.name); // "John"
```

### 2. Using for...in on Arrays
```javascript
// Wrong - can include inherited properties
for (let index in array) { /* ... */ }

// Right - use forEach or for...of
array.forEach(item => { /* ... */ });
for (let item of array) { /* ... */ }
```

### 3. Modifying Arrays While Iterating
```javascript
// Wrong - can cause unexpected behavior
numbers.forEach((num, index) => {
    if (num % 2 === 0) {
        numbers.splice(index, 1); // Don't do this!
    }
});

// Right - use filter
let oddNumbers = numbers.filter(num => num % 2 !== 0);
```

---

## Practice Exercises

### Exercise 1: Array Operations
Create an array of numbers and:
- Find all even numbers
- Double each number
- Calculate the sum
- Find the largest number

### Exercise 2: Object Creation
Create an object representing a book with properties like title, author, year, and genres (array).

### Exercise 3: Array of Objects
Create an array of user objects and:
- Find users by age range
- Get all user emails
- Calculate average age

### Exercise 4: Data Transformation
Given an array of products, create a new array with only product names and prices.

### Exercise 5: Nested Structures
Create a complex data structure for a library system with books, authors, and categories.

---

## Daily Checklist

- [ ] **Create and manipulate arrays** using various methods
- [ ] **Use essential array methods**: map, filter, reduce, find
- [ ] **Create and work with objects** with properties and methods
- [ ] **Understand JSON** and how to parse/stringify data
- [ ] **Combine arrays and objects** for complex data structures
- [ ] **Use the 'this' keyword** correctly in object methods
- [ ] **Apply best practices** for clean, maintainable code
- [ ] **Complete all practice exercises** independently
- [ ] **Debug common array and object mistakes**
- [ ] **Build practical examples** that combine concepts

---

## Next Day Preview

Tomorrow we'll explore **DOM Basics** and learn how to:
- Understand the Document Object Model structure
- Select and manipulate HTML elements
- Handle user events like clicks and inputs
- Create dynamic, interactive web pages

This will bring together all your JavaScript knowledge to create real web interactions!
