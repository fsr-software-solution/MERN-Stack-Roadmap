# Lists & Conditional Rendering in React

## Rendering Lists with .map()

In React, you often need to render a list of items. The most common way is to use the JavaScript `.map()` method to transform an array of data into an array of JSX elements.

### Basic List Rendering

```javascript
import React from 'react';

function UserList() {
    const users = [
        { id: 1, name: 'Alice', email: 'alice@example.com' },
        { id: 2, name: 'Bob', email: 'bob@example.com' },
        { id: 3, name: 'Charlie', email: 'charlie@example.com' }
    ];

    return (
        <ul>
            {users.map(user => (
                <li key={user.id}>
                    {user.name} - {user.email}
                </li>
            ))}
        </ul>
    );
}
```

### The Importance of Keys

Keys help React identify which items have changed, been added, or removed. They should be:
- Unique among siblings
- Stable (don't change between renders)
- Predictable

```javascript
// ✅ Good: Using unique ID
{items.map(item => (
    <li key={item.id}>{item.name}</li>
))}

// ❌ Bad: Using array index (can cause issues with reordering)
{items.map((item, index) => (
    <li key={index}>{item.name}</li>
))}

// ❌ Bad: Using random values (creates new element each render)
{items.map(item => (
    <li key={Math.random()}>{item.name}</li>
))}
```

### Rendering Complex Components in Lists

```javascript
function ProductList({ products }) {
    return (
        <div className="product-grid">
            {products.map(product => (
                <ProductCard
                    key={product.id}
                    id={product.id}
                    name={product.name}
                    price={product.price}
                    image={product.image}
                />
            ))}
        </div>
    );
}

function ProductCard({ name, price, image }) {
    return (
        <div className="product-card">
            <img src={image} alt={name} />
            <h3>{name}</h3>
            <p>${price.toFixed(2)}</p>
        </div>
    );
}
```

### Extracting List Items to Separate Components

```javascript
// Good practice: Extract list item to its own component
function UserItem({ user }) {
    return (
        <li className="user-item">
            <span className="user-name">{user.name}</span>
            <span className="user-email">{user.email}</span>
        </li>
    );
}

function UserList({ users }) {
    return (
        <ul className="user-list">
            {users.map(user => (
                <UserItem key={user.id} user={user} />
            ))}
        </ul>
    );
}
```

## Conditional Rendering

Conditional rendering in React works the same way as conditions in JavaScript. Use JavaScript operators like `if`, `&&`, and the ternary operator to conditionally render elements.

### Using if Statements

```javascript
function UserGreeting({ isLoggedIn, userName }) {
    if (isLoggedIn) {
        return <h1>Welcome back, {userName}!</h1>;
    }
    return <h1>Please sign in.</h1>;
}
```

### Using Ternary Operator

The ternary operator is perfect for simple two-way conditions:

```javascript
function StatusMessage({ isLoading, error, data }) {
    if (isLoading) {
        return <div>Loading...</div>;
    }
    
    if (error) {
        return <div>Error: {error.message}</div>;
    }
    
    return (
        <div>
            {data.length > 0 ? (
                <ul>
                    {data.map(item => (
                        <li key={item.id}>{item.name}</li>
                    ))}
                </ul>
            ) : (
                <p>No items found.</p>
            )}
        </div>
    );
}
```

### Using && Operator

The `&&` operator is useful for rendering something only when a condition is true:

```javascript
function Notification({ message, unreadCount }) {
    return (
        <div className="notification">
            {message && (
                <div className="message">{message}</div>
            )}
            {unreadCount > 0 && (
                <span className="badge">{unreadCount}</span>
            )}
        </div>
    );
}
```

### Inline If-Else with Ternary

```javascript
function PriceDisplay({ price, isOnSale, discount }) {
    return (
        <div className="price">
            {isOnSale ? (
                <>
                    <span className="original-price">${price}</span>
                    <span className="sale-price">
                        ${(price * (1 - discount)).toFixed(2)}
                    </span>
                    <span className="discount-badge">{discount * 100}% OFF</span>
                </>
            ) : (
                <span>${price.toFixed(2)}</span>
            )}
        </div>
    );
}
```

## Combining Lists and Conditional Rendering

### Rendering Lists with Empty State

```javascript
function TaskList({ tasks }) {
    // Show empty state when no tasks
    if (!tasks || tasks.length === 0) {
        return (
            <div className="empty-state">
                <p>No tasks available.</p>
                <button>Add your first task</button>
            </div>
        );
    }

    // Show task list
    return (
        <ul className="task-list">
            {tasks.map(task => (
                <TaskItem
                    key={task.id}
                    task={task}
                />
            ))}
        </ul>
    );
}
```

### Filtering Lists Before Rendering

```javascript
function FilterableList({ items, filter }) {
    // Filter items based on selected filter
    const filteredItems = items.filter(item => {
        if (filter === 'active') return item.status === 'active';
        if (filter === 'completed') return item.status === 'completed';
        return true; // 'all' filter
    });

    return (
        <div>
            {filteredItems.length === 0 ? (
                <p>No items match the current filter.</p>
            ) : (
                <ul>
                    {filteredItems.map(item => (
                        <li key={item.id}>{item.name}</li>
                    ))}
                </ul>
            )}
        </div>
    );
}
```

### Multi-Condition Rendering

```javascript
function Dashboard({ user, posts, isLoading, error }) {
    // Loading state
    if (isLoading) {
        return <div className="spinner">Loading...</div>;
    }

    // Error state
    if (error) {
        return (
            <div className="error">
                <p>Something went wrong: {error.message}</p>
                <button onClick={() => window.location.reload()}>
                    Retry
                </button>
            </div>
        );
    }

    // Not authenticated
    if (!user) {
        return (
            <div className="auth-prompt">
                <p>Please log in to view your dashboard.</p>
                <button>Log In</button>
            </div>
        );
    }

    // Main content
    return (
        <div className="dashboard">
            <h1>Welcome, {user.name}!</h1>
            
            <section className="posts">
                <h2>Your Posts</h2>
                {posts.length > 0 ? (
                    <ul>
                        {posts.map(post => (
                            <li key={post.id}>{post.title}</li>
                        ))}
                    </ul>
                ) : (
                    <p>You haven't created any posts yet.</p>
                )}
            </section>
        </div>
    );
}
```

## Complete Example: Contact List with Filters

```javascript
import React, { useState } from 'react';

function ContactList() {
    const [filter, setFilter] = useState('all');
    
    const contacts = [
        { id: 1, name: 'Alice', email: 'alice@example.com', category: 'work' },
        { id: 2, name: 'Bob', email: 'bob@example.com', category: 'personal' },
        { id: 3, name: 'Charlie', email: 'charlie@example.com', category: 'work' },
        { id: 4, name: 'Diana', email: 'diana@example.com', category: 'family' },
    ];

    const filteredContacts = contacts.filter(contact => {
        if (filter === 'all') return true;
        return contact.category === filter;
    });

    const categories = ['all', 'work', 'personal', 'family'];

    return (
        <div className="contact-list">
            <h1>Contacts</h1>
            
            {/* Filter buttons */}
            <div className="filters">
                {categories.map(category => (
                    <button
                        key={category}
                        className={filter === category ? 'active' : ''}
                        onClick={() => setFilter(category)}
                    >
                        {category.charAt(0).toUpperCase() + category.slice(1)}
                    </button>
                ))}
            </div>

            {/* Contact list or empty state */}
            {filteredContacts.length === 0 ? (
                <div className="empty-state">
                    <p>No contacts found in this category.</p>
                </div>
            ) : (
                <ul className="contacts">
                    {filteredContacts.map(contact => (
                        <li key={contact.id} className="contact-item">
                            <div className="contact-info">
                                <h3>{contact.name}</h3>
                                <p>{contact.email}</p>
                            </div>
                            <span className="category-badge">
                                {contact.category}
                            </span>
                        </li>
                    ))}
                </ul>
            )}

            <p className="count">
                Showing {filteredContacts.length} of {contacts.length} contacts
            </p>
        </div>
    );
}

export default ContactList;
```

## Key Takeaways

- Use `.map()` to transform arrays into JSX elements
- Always provide a unique `key` prop to list items
- Keys should be stable and predictable (prefer IDs over indexes)
- Use `if` statements for complex conditional logic
- Use ternary operator `condition ? true : false` for simple two-way conditions
- Use `&&` operator for rendering only when condition is true
- Handle empty states gracefully with appropriate UI
- Filter data before rendering when needed
- Extract list items to separate components for cleaner code
- Combine multiple conditional rendering techniques for complex UIs