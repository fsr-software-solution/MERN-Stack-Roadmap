# ES6 Practice Exercises

## Exercise 1: Variable Scope

### Problem
Predict the output of the following code:

```javascript
for (var i = 0; i < 3; i++) {
    setTimeout(() => {
        console.log(i);
    }, 100);
}

for (let j = 0; j < 3; j++) {
    setTimeout(() => {
        console.log(j);
    }, 100);
}
```

### Solution
```javascript
// First loop output: 3, 3, 3
// Second loop output: 0, 1, 2
```

### Explanation
- `var` is function-scoped, so `i` is shared across all iterations
- By the time the callbacks execute, the loop has finished and `i = 3`
- `let` is block-scoped, creating a new `j` for each iteration

## Exercise 2: Arrow Function `this`

### Problem
Fix the following code to correctly log the user's name:

```javascript
const user = {
    name: 'Alice',
    hobbies: ['reading', 'coding'],
    printHobbies: function() {
        this.hobbies.forEach(function(hobby) {
            console.log(this.name + ' likes ' + hobby);
        });
    }
};
```

### Solution
```javascript
const user = {
    name: 'Alice',
    hobbies: ['reading', 'coding'],
    printHobbies: function() {
        this.hobbies.forEach((hobby) => {
            console.log(this.name + ' likes ' + hobby);
        });
    }
};

user.printHobbies();
// "Alice likes reading"
// "Alice likes coding"
```

### Explanation
- The inner function's `this` refers to the wrong context
- Arrow functions inherit `this` from the enclosing scope
- Using an arrow function preserves the `this` reference to `user`

## Exercise 3: Template Literals

### Problem
Create a function that generates an HTML card component using template literals:

```javascript
function createCard(title, description, imageUrl) {
    // Your code here
}
```

### Solution
```javascript
function createCard(title, description, imageUrl) {
    return `
        <div class="card">
            <img src="${imageUrl}" alt="${title}" class="card-image">
            <div class="card-content">
                <h3 class="card-title">${title}</h3>
                <p class="card-description">${description}</p>
            </div>
        </div>
    `;
}

const card = createCard(
    'Learn JavaScript',
    'A comprehensive guide to mastering JS',
    'https://example.com/js-book.jpg'
);
console.log(card);
```

## Exercise 4: Refactoring to ES6

### Problem
Refactor the following ES5 code to use ES6 features:

```javascript
var multiply = function(a, b) {
    if (b === undefined) {
        b = 1;
    }
    return a * b;
};

var greeting = function(name) {
    if (name === undefined) {
        name = 'Guest';
    }
    return 'Hello, ' + name + '! Welcome to our platform.';
};
```

### Solution
```javascript
const multiply = (a, b = 1) => a * b;

const greeting = (name = 'Guest') => 
    `Hello, ${name}! Welcome to our platform.`;

console.log(multiply(5, 3)); // 15
console.log(multiply(5)); // 5
console.log(greeting('Alice')); // "Hello, Alice! Welcome to our platform."
console.log(greeting()); // "Hello, Guest! Welcome to our platform."
```

## Exercise 5: Arrow Function Patterns

### Problem
Convert these array methods to use arrow functions:

```javascript
var numbers = [1, 2, 3, 4, 5];

var doubled = numbers.map(function(num) {
    return num * 2;
});

var evens = numbers.filter(function(num) {
    return num % 2 === 0;
});

var sum = numbers.reduce(function(acc, num) {
    return acc + num;
}, 0);
```

### Solution
```javascript
const numbers = [1, 2, 3, 4, 5];

const doubled = numbers.map(num => num * 2);
// [2, 4, 6, 8, 10]

const evens = numbers.filter(num => num % 2 === 0);
// [2, 4]

const sum = numbers.reduce((acc, num) => acc + num, 0);
// 15
```

## Practice Challenges

### Challenge 1: Create a Template Literal Email
Write a function that takes user data and creates a formatted email:

```javascript
const createEmail = (user, subject, body) => {
    return `
To: ${user.email}
From: support@example.com
Subject: ${subject}

Dear ${user.name},

${body}

Best regards,
The Team
    `.trim();
};

const user = { name: 'John', email: 'john@example.com' };
console.log(createEmail(user, 'Welcome!', 'Thanks for joining us.'));
```

### Challenge 2: Scope Detective
Identify and fix the scope issues:

```javascript
// Bug: All buttons show "Button 3"
for (var i = 0; i < 3; i++) {
    const button = document.createElement('button');
    button.textContent = `Button ${i}`;
    button.addEventListener('click', () => {
        console.log(`Clicked Button ${i}`);
    });
    document.body.appendChild(button);
}

// Fix: Use let instead of var
for (let i = 0; i < 3; i++) {
    const button = document.createElement('button');
    button.textContent = `Button ${i}`;
    button.addEventListener('click', () => {
        console.log(`Clicked Button ${i}`);
    });
    document.body.appendChild(button);
}
```

## Key Takeaways

- `let` and `const` are block-scoped; `var` is function-scoped
- Arrow functions inherit `this` from their enclosing scope
- Template literals enable multi-line strings and easy interpolation
- Default parameters simplify function definitions
- ES6 features lead to more concise and readable code
- Practice refactoring old code to build muscle memory