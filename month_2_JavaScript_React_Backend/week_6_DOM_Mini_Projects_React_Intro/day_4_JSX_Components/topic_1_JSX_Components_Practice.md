# JSX & Components Practice

## Creating Reusable Components

### Header Component

```javascript
function Header({ title, subtitle, showSubtitle = true }) {
    return (
        <header className="header">
            <h1>{title}</h1>
            {showSubtitle && subtitle && (
                <p className="subtitle">{subtitle}</p>
            )}
        </header>
    );
}

// Usage
<Header title="My Website" subtitle="Welcome to my site" />
<Header title="Dashboard" showSubtitle={false} />
```

### Button Component

```javascript
function Button({ 
    label, 
    onClick, 
    variant = 'primary', 
    size = 'medium',
    disabled = false,
    type = 'button'
}) {
    const classNames = {
        primary: 'btn-primary',
        secondary: 'btn-secondary',
        danger: 'btn-danger',
        success: 'btn-success'
    };

    const sizes = {
        small: 'btn-sm',
        medium: 'btn-md',
        large: 'btn-lg'
    };

    return (
        <button
            type={type}
            className={`btn ${classNames[variant]} ${sizes[size]}`}
            onClick={onClick}
            disabled={disabled}
        >
            {label}
        </button>
    );
}

// Usage
<Button label="Submit" variant="primary" onClick={handleSubmit} />
<Button label="Delete" variant="danger" size="small" />
<Button label="Cancel" variant="secondary" disabled />
```

### Card Component

```javascript
function Card({ title, children, footer, onAction, actionLabel }) {
    return (
        <div className="card">
            {title && <div className="card-header">{title}</div>}
            <div className="card-body">
                {children}
            </div>
            {footer && (
                <div className="card-footer">
                    {footer}
                    {actionLabel && (
                        <button onClick={onAction}>
                            {actionLabel}
                        </button>
                    )}
                </div>
            )}
        </div>
    );
}

// Usage
<Card title="User Profile">
    <p>Name: John Doe</p>
    <p>Email: john@example.com</p>
</Card>

<Card 
    title="Product" 
    footer="In Stock"
    actionLabel="Add to Cart"
    onAction={() => console.log('Added to cart')}
>
    <img src="product.jpg" alt="Product" />
    <p>Price: $29.99</p>
</Card>
```

## Conditional Rendering

### Using Ternary Operator

```javascript
function UserGreeting({ isLoggedIn, userName }) {
    return (
        <div>
            {isLoggedIn ? (
                <p>Welcome back, {userName}!</p>
            ) : (
                <p>Please log in to continue.</p>
            )}
        </div>
    );
}
```

### Using && Operator

```javascript
function Notification({ message, type = 'info' }) {
    return (
        <div className={`notification notification-${type}`}>
            {message && (
                <div className="notification-content">
                    <span className="icon">{type === 'error' ? '⚠️' : 'ℹ️'}</span>
                    <span>{message}</span>
                </div>
            )}
        </div>
    );
}
```

### Using Switch Statement

```javascript
function StatusBadge({ status }) {
    switch (status) {
        case 'pending':
            return <span className="badge badge-warning">Pending</span>;
        case 'active':
            return <span className="badge badge-success">Active</span>;
        case 'inactive':
            return <span className="badge badge-secondary">Inactive</span>;
        case 'error':
            return <span className="badge badge-danger">Error</span>;
        default:
            return <span className="badge badge-default">Unknown</span>;
    }
}
```

## Rendering Lists

### Basic List Rendering

```javascript
function UserList({ users }) {
    return (
        <ul className="user-list">
            {users.map((user) => (
                <li key={user.id} className="user-item">
                    <span className="user-name">{user.name}</span>
                    <span className="user-email">{user.email}</span>
                </li>
            ))}
        </ul>
    );
}

// Usage
const users = [
    { id: 1, name: 'Alice', email: 'alice@example.com' },
    { id: 2, name: 'Bob', email: 'bob@example.com' },
    { id: 3, name: 'Charlie', email: 'charlie@example.com' }
];

<UserList users={users} />
```

### Rendering with Empty State

```javascript
function ProductList({ products }) {
    if (products.length === 0) {
        return (
            <div className="empty-state">
                <p>No products found.</p>
                <button>Add your first product</button>
            </div>
        );
    }

    return (
        <div className="product-grid">
            {products.map((product) => (
                <ProductCard 
                    key={product.id}
                    product={product}
                />
            ))}
        </div>
    );
}
```

## Component Composition

### Layout Component

```javascript
function Layout({ header, sidebar, main, footer }) {
    return (
        <div className="layout">
            {header && <header className="layout-header">{header}</header>}
            <div className="layout-body">
                {sidebar && <aside className="layout-sidebar">{sidebar}</aside>}
                <main className="layout-main">{main}</main>
            </div>
            {footer && <footer className="layout-footer">{footer}</footer>}
        </div>
    );
}

// Usage
<Layout
    header={<Header title="My App" />}
    sidebar={<Sidebar items={menuItems} />}
    main={<Dashboard />}
    footer={<Footer />}
/>
```

### Compound Components

```javascript
// Modal components
function Modal({ isOpen, onClose, children }) {
    if (!isOpen) return null;

    return (
        <div className="modal-overlay" onClick={onClose}>
            <div className="modal-content" onClick={e => e.stopPropagation()}>
                {children}
            </div>
        </div>
    );
}

function ModalHeader({ title, onClose }) {
    return (
        <div className="modal-header">
            <h2>{title}</h2>
            <button onClick={onClose}>&times;</button>
        </div>
    );
}

function ModalBody({ children }) {
    return <div className="modal-body">{children}</div>;
}

function ModalFooter({ children }) {
    return <div className="modal-footer">{children}</div>;
}

// Attach sub-components to Modal
Modal.Header = ModalHeader;
Modal.Body = ModalBody;
Modal.Footer = ModalFooter;

// Usage
<Modal isOpen={isOpen} onClose={() => setIsOpen(false)}>
    <Modal.Header title="Confirm Action" onClose={() => setIsOpen(false)} />
    <Modal.Body>
        <p>Are you sure you want to delete this item?</p>
    </Modal.Body>
    <Modal.Footer>
        <Button label="Cancel" variant="secondary" onClick={() => setIsOpen(false)} />
        <Button label="Delete" variant="danger" onClick={handleDelete} />
    </Modal.Footer>
</Modal>
```

## Form Components

### Input Component

```javascript
function Input({
    label,
    type = 'text',
    value,
    onChange,
    placeholder,
    error,
    required = false,
    disabled = false
}) {
    const id = `input-${label.toLowerCase().replace(/\s+/g, '-')}`;

    return (
        <div className="input-group">
            {label && (
                <label htmlFor={id} className="input-label">
                    {label}
                    {required && <span className="required">*</span>}
                </label>
            )}
            <input
                id={id}
                type={type}
                value={value}
                onChange={onChange}
                placeholder={placeholder}
                disabled={disabled}
                className={`input ${error ? 'input-error' : ''}`}
            />
            {error && <span className="error-message">{error}</span>}
        </div>
    );
}

// Usage
<Input
    label="Email"
    type="email"
    value={email}
    onChange={(e) => setEmail(e.target.value)}
    placeholder="Enter your email"
    error={emailError}
    required
/>
```

### Select Component

```javascript
function Select({
    label,
    value,
    onChange,
    options = [],
    placeholder = 'Select an option',
    error,
    disabled = false
}) {
    return (
        <div className="select-group">
            {label && <label className="select-label">{label}</label>}
            <select
                value={value}
                onChange={onChange}
                disabled={disabled}
                className={`select ${error ? 'select-error' : ''}`}
            >
                <option value="">{placeholder}</option>
                {options.map((option) => (
                    <option key={option.value} value={option.value}>
                        {option.label}
                    </option>
                ))}
            </select>
            {error && <span className="error-message">{error}</span>}
        </div>
    );
}

// Usage
<Select
    label="Country"
    value={selectedCountry}
    onChange={(e) => setSelectedCountry(e.target.value)}
    options={[
        { value: 'us', label: 'United States' },
        { value: 'uk', label: 'United Kingdom' },
        { value: 'ca', label: 'Canada' }
    ]}
/>
```

## Complete Example: Task Manager

```javascript
import React from 'react';

// TaskItem component
function TaskItem({ task, onToggle, onDelete }) {
    return (
        <div className={`task-item ${task.completed ? 'completed' : ''}`}>
            <input
                type="checkbox"
                checked={task.completed}
                onChange={() => onToggle(task.id)}
            />
            <span className="task-text">{task.text}</span>
            <span className="task-priority">{task.priority}</span>
            <button 
                className="delete-btn"
                onClick={() => onDelete(task.id)}
            >
                Delete
            </button>
        </div>
    );
}

// TaskList component
function TaskList({ tasks, onToggle, onDelete }) {
    if (tasks.length === 0) {
        return (
            <div className="empty-state">
                <p>No tasks yet. Add one above!</p>
            </div>
        );
    }

    return (
        <div className="task-list">
            {tasks.map(task => (
                <TaskItem
                    key={task.id}
                    task={task}
                    onToggle={onToggle}
                    onDelete={onDelete}
                />
            ))}
        </div>
    );
}

// TaskForm component
function TaskForm({ onAdd }) {
    const [text, setText] = React.useState('');
    const [priority, setPriority] = React.useState('medium');

    const handleSubmit = (e) => {
        e.preventDefault();
        if (!text.trim()) return;

        onAdd({
            text: text.trim(),
            priority,
            completed: false
        });
        setText('');
        setPriority('medium');
    };

    return (
        <form onSubmit={handleSubmit} className="task-form">
            <input
                type="text"
                value={text}
                onChange={(e) => setText(e.target.value)}
                placeholder="Add a new task..."
            />
            <select value={priority} onChange={(e) => setPriority(e.target.value)}>
                <option value="low">Low</option>
                <option value="medium">Medium</option>
                <option value="high">High</option>
            </select>
            <button type="submit">Add Task</button>
        </form>
    );
}

// FilterBar component
function FilterBar({ filter, onFilterChange }) {
    return (
        <div className="filter-bar">
            {['all', 'active', 'completed'].map(f => (
                <button
                    key={f}
                    className={`filter-btn ${filter === f ? 'active' : ''}`}
                    onClick={() => onFilterChange(f)}
                >
                    {f.charAt(0).toUpperCase() + f.slice(1)}
                </button>
            ))}
        </div>
    );
}

// Main App component
function TaskManager() {
    const [tasks, setTasks] = React.useState([]);
    const [filter, setFilter] = React.useState('all');

    const addTask = (task) => {
        const newTask = {
            ...task,
            id: Date.now()
        };
        setTasks([newTask, ...tasks]);
    };

    const toggleTask = (id) => {
        setTasks(tasks.map(task =>
            task.id === id ? { ...task, completed: !task.completed } : task
        ));
    };

    const deleteTask = (id) => {
        setTasks(tasks.filter(task => task.id !== id));
    };

    const filteredTasks = tasks.filter(task => {
        if (filter === 'active') return !task.completed;
        if (filter === 'completed') return task.completed;
        return true;
    });

    return (
        <div className="task-manager">
            <h1>Task Manager</h1>
            <TaskForm onAdd={addTask} />
            <FilterBar filter={filter} onFilterChange={setFilter} />
            <TaskList
                tasks={filteredTasks}
                onToggle={toggleTask}
                onDelete={deleteTask}
            />
        </div>
    );
}

export default TaskManager;
```

## Key Takeaways

- Create small, focused components that do one thing well
- Use props to make components reusable and configurable
- Always provide default values for optional props
- Use conditional rendering for dynamic UIs
- Always include a `key` prop when rendering lists
- Compose components to build complex UIs from simple pieces
- Use compound components for flexible component APIs
- Extract form elements into reusable components
- Handle empty states gracefully
- Use descriptive component and prop names
- Keep components pure and predictable
- Separate presentation from logic when possible