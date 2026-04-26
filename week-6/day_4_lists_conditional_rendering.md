# Day 4: Lists + Conditional Rendering

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Render lists of data using the `.map()` method
- Understand the importance of keys in React lists
- Implement various conditional rendering techniques
- Work with mock data for development
- Build dynamic, data-driven components
- Handle empty states and loading states
- Create filterable and searchable lists

---

## 📋 Rendering Lists with .map()

### Basic List Rendering

The most common way to render lists in React is by using the JavaScript `.map()` method to transform an array of data into an array of JSX elements.

```jsx
import { useState } from 'react';

function BasicList() {
  const fruits = ['Apple', 'Banana', 'Orange', 'Grape', 'Mango'];

  return (
    <div>
      <h2>Fruit List</h2>
      <ul>
        {fruits.map((fruit, index) => (
          <li key={index}>{fruit}</li>
        ))}
      </ul>
    </div>
  );
}
```

### Rendering Objects Array

```jsx
function UserList() {
  const users = [
    { id: 1, name: 'John Doe', email: 'john@example.com', age: 25 },
    { id: 2, name: 'Jane Smith', email: 'jane@example.com', age: 30 },
    { id: 3, name: 'Bob Johnson', email: 'bob@example.com', age: 35 }
  ];

  return (
    <div>
      <h2>User List</h2>
      {users.map(user => (
        <div key={user.id} className="user-card">
          <h3>{user.name}</h3>
          <p>Email: {user.email}</p>
          <p>Age: {user.age}</p>
        </div>
      ))}
    </div>
  );
}
```

### Extracting List Components

For better organization, extract list items into separate components:

```jsx
// UserCard.jsx
import './UserCard.css';

function UserCard({ user }) {
  return (
    <div className="user-card">
      <div className="user-avatar">
        {user.name.charAt(0).toUpperCase()}
      </div>
      <div className="user-info">
        <h3>{user.name}</h3>
        <p className="user-email">{user.email}</p>
        <p className="user-age">Age: {user.age}</p>
      </div>
    </div>
  );
}

export default UserCard;
```

```css
/* UserCard.css */
.user-card {
  display: flex;
  align-items: center;
  padding: 1rem;
  border: 1px solid #ddd;
  border-radius: 8px;
  margin-bottom: 1rem;
  background-color: #f9f9f9;
}

.user-avatar {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background-color: #007bff;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  margin-right: 1rem;
}

.user-info h3 {
  margin: 0 0 0.5rem 0;
}

.user-email {
  color: #666;
  margin: 0.25rem 0;
}

.user-age {
  color: #888;
  margin: 0.25rem 0;
  font-size: 0.9rem;
}
```

```jsx
// UserList.jsx
import UserCard from './UserCard';

function UserList({ users }) {
  return (
    <div className="user-list">
      <h2>Users ({users.length})</h2>
      {users.map(user => (
        <UserCard key={user.id} user={user} />
      ))}
    </div>
  );
}

export default UserList;
```

---

## 🔑 Understanding Keys

### What are Keys?

Keys help React identify which items have changed, are added, or are removed, improving performance and preventing bugs.

### Why Keys are Important

Without proper keys, React may:
- Re-render the entire list unnecessarily
- Lose component state when items are reordered
- Create bugs with form inputs and focus

### Good vs Bad Keys

```jsx
// ❌ Bad: Using array index as key (problematic for dynamic lists)
{items.map((item, index) => (
  <ListItem key={index} item={item} />
))}

// ❌ Bad: Using random numbers
{items.map(item => (
  <ListItem key={Math.random()} item={item} />
))}

// ✅ Good: Using unique, stable IDs
{items.map(item => (
  <ListItem key={item.id} item={item} />
))}

// ✅ Good: Using combination of properties for uniqueness
{items.map(item => (
  <ListItem key={`${item.id}-${item.type}`} item={item} />
))}
```

### Key Example - The Problem

```jsx
function TodoListBad() {
  const [todos, setTodos] = useState([
    { id: 1, text: 'Learn React', completed: false },
    { id: 2, text: 'Build App', completed: false },
    { id: 3, text: 'Deploy App', completed: false }
  ]);

  const addTodo = () => {
    const newTodo = {
      id: Date.now(),
      text: `New Task ${todos.length + 1}`,
      completed: false
    };
    setTodos([newTodo, ...todos]);
  };

  return (
    <div>
      <button onClick={addTodo}>Add Todo</button>
      {todos.map((todo, index) => (
        <TodoItem key={index} todo={todo} />
      ))}
    </div>
  );
}

function TodoItem({ todo }) {
  const [completed, setCompleted] = useState(todo.completed);

  return (
    <div>
      <input
        type="checkbox"
        checked={completed}
        onChange={(e) => setCompleted(e.target.checked)}
      />
      <span style={{ textDecoration: completed ? 'line-through' : 'none' }}>
        {todo.text}
      </span>
    </div>
  );
}
```

### Key Example - The Solution

```jsx
function TodoListGood() {
  const [todos, setTodos] = useState([
    { id: 1, text: 'Learn React', completed: false },
    { id: 2, text: 'Build App', completed: false },
    { id: 3, text: 'Deploy App', completed: false }
  ]);

  const addTodo = () => {
    const newTodo = {
      id: Date.now(),
      text: `New Task ${todos.length + 1}`,
      completed: false
    };
    setTodos([newTodo, ...todos]);
  };

  return (
    <div>
      <button onClick={addTodo}>Add Todo</button>
      {todos.map(todo => (
        <TodoItem key={todo.id} todo={todo} />
      ))}
    </div>
  );
}
```

---

## 🎭 Conditional Rendering

### 1. Ternary Operator

Perfect for simple if-else conditions:

```jsx
function ConditionalExample() {
  const [isLoggedIn, setIsLoggedIn] = useState(false);

  return (
    <div>
      {isLoggedIn ? (
        <button onClick={() => setIsLoggedIn(false)}>
          Logout
        </button>
      ) : (
        <button onClick={() => setIsLoggedIn(true)}>
          Login
        </button>
      )}
    </div>
  );
}
```

### 2. Logical AND (&&)

Great for showing something only when a condition is true:

```jsx
function LogicalAndExample() {
  const [showDetails, setShowDetails] = useState(false);
  const user = { name: 'John', email: 'john@example.com' };

  return (
    <div>
      <h2>{user.name}</h2>
      <button onClick={() => setShowDetails(!showDetails)}>
        {showDetails ? 'Hide' : 'Show'} Details
      </button>
      
      {showDetails && (
        <div className="user-details">
          <p>Email: {user.email}</p>
          <p>Member since: 2023</p>
        </div>
      )}
    </div>
  );
}
```

### 3. Multiple Conditions

```jsx
function MultipleConditions() {
  const [userRole, setUserRole] = useState('guest');
  const [isLoggedIn, setIsLoggedIn] = useState(false);

  const renderContent = () => {
    if (!isLoggedIn) {
      return <p>Please login to continue</p>;
    }

    switch (userRole) {
      case 'admin':
        return <AdminDashboard />;
      case 'editor':
        return <EditorDashboard />;
      case 'user':
        return <UserDashboard />;
      default:
        return <p>Unknown role</p>;
    }
  };

  return (
    <div>
      {renderContent()}
    </div>
  );
}
```

### 4. Element Variables

Store JSX elements in variables for cleaner code:

```jsx
function ElementVariables() {
  const [status, setStatus] = useState('loading');
  const [data, setData] = useState(null);

  let content;
  
  if (status === 'loading') {
    content = <div className="spinner">Loading...</div>;
  } else if (status === 'error') {
    content = <div className="error">Failed to load data</div>;
  } else if (status === 'success' && data) {
    content = <DataDisplay data={data} />;
  } else {
    content = <div>No data available</div>;
  }

  return (
    <div className="container">
      <h2>Data Dashboard</h2>
      {content}
    </div>
  );
}
```

---

## 🎭 Advanced Conditional Rendering Patterns

### 1. Conditional Component Wrapper

```jsx
// ConditionalWrapper.jsx
function ConditionalWrapper({ condition, wrapper, children }) {
  return condition ? wrapper(children) : children;
}

// Usage
function ConditionalWrapperExample() {
  const [isLink, setIsLink] = useState(false);

  return (
    <ConditionalWrapper
      condition={isLink}
      wrapper={children => <a href="/profile">{children}</a>}
    >
      <span>John Doe</span>
    </ConditionalWrapper>
  );
}
```

### 2. Higher-Order Component for Conditional Rendering

```jsx
// withLoading.jsx
function withLoading(Component) {
  return function WithLoadingComponent({ isLoading, ...props }) {
    if (isLoading) {
      return <div className="loading-spinner">Loading...</div>;
    }
    return <Component {...props} />;
  };
}

// Usage
const UserListWithLoading = withLoading(UserList);

function App() {
  const [isLoading, setIsLoading] = useState(true);
  const [users, setUsers] = useState([]);

  return (
    <UserListWithLoading 
      isLoading={isLoading} 
      users={users} 
    />
  );
}
```

---

## 📊 Working with Mock Data

### What is Mock Data?

Mock data is fake data used during development to test and visualize components before connecting to real APIs.

### Creating Mock Data

```jsx
// data/mockUsers.js
export const mockUsers = [
  {
    id: 1,
    name: 'Alice Johnson',
    email: 'alice@example.com',
    avatar: 'https://i.pravatar.cc/150?img=1',
    role: 'developer',
    department: 'Engineering',
    joinDate: '2022-01-15',
    skills: ['JavaScript', 'React', 'Node.js', 'Python'],
    isActive: true,
    projects: [
      { id: 1, name: 'E-commerce Platform', status: 'active' },
      { id: 2, name: 'Mobile App', status: 'completed' }
    ]
  },
  {
    id: 2,
    name: 'Bob Smith',
    email: 'bob@example.com',
    avatar: 'https://i.pravatar.cc/150?img=2',
    role: 'designer',
    department: 'Design',
    joinDate: '2021-06-20',
    skills: ['Figma', 'Sketch', 'Adobe XD', 'CSS'],
    isActive: true,
    projects: [
      { id: 3, name: 'Brand Redesign', status: 'active' },
      { id: 4, name: 'UI Kit', status: 'completed' }
    ]
  },
  {
    id: 3,
    name: 'Carol Williams',
    email: 'carol@example.com',
    avatar: 'https://i.pravatar.cc/150?img=3',
    role: 'manager',
    department: 'Product',
    joinDate: '2020-03-10',
    skills: ['Product Management', 'Agile', 'Scrum', 'Analytics'],
    isActive: false,
    projects: [
      { id: 5, name: 'Product Launch', status: 'planning' }
    ]
  }
];
```

### Mock Data Generator

```jsx
// utils/mockDataGenerator.js
export const generateMockUsers = (count = 10) => {
  const firstNames = ['John', 'Jane', 'Bob', 'Alice', 'Charlie', 'Diana', 'Eve', 'Frank'];
  const lastNames = ['Smith', 'Johnson', 'Williams', 'Brown', 'Jones', 'Garcia', 'Miller', 'Davis'];
  const departments = ['Engineering', 'Design', 'Product', 'Marketing', 'Sales'];
  const roles = ['developer', 'designer', 'manager', 'analyst', 'specialist'];
  const skills = {
    developer: ['JavaScript', 'React', 'Node.js', 'Python', 'Java', 'TypeScript'],
    designer: ['Figma', 'Sketch', 'Adobe XD', 'CSS', 'Photoshop', 'Illustrator'],
    manager: ['Product Management', 'Agile', 'Scrum', 'Analytics', 'Leadership'],
    analyst: ['Data Analysis', 'SQL', 'Excel', 'Tableau', 'Python', 'R'],
    specialist: ['Communication', 'Writing', 'Research', 'Planning', 'Coordination']
  };

  return Array.from({ length: count }, (_, index) => {
    const firstName = firstNames[Math.floor(Math.random() * firstNames.length)];
    const lastName = lastNames[Math.floor(Math.random() * lastNames.length)];
    const role = roles[Math.floor(Math.random() * roles.length)];
    const department = departments[Math.floor(Math.random() * departments.length)];
    
    return {
      id: index + 1,
      name: `${firstName} ${lastName}`,
      email: `${firstName.toLowerCase()}.${lastName.toLowerCase()}@example.com`,
      avatar: `https://i.pravatar.cc/150?img=${index + 1}`,
      role,
      department,
      joinDate: new Date(2020 + Math.floor(Math.random() * 4), Math.floor(Math.random() * 12), Math.floor(Math.random() * 28) + 1).toISOString().split('T')[0],
      skills: skills[role].slice(0, Math.floor(Math.random() * 4) + 2),
      isActive: Math.random() > 0.2,
      projects: Array.from({ length: Math.floor(Math.random() * 3) + 1 }, (_, projIndex) => ({
        id: projIndex + 1,
        name: `Project ${index + 1}-${projIndex + 1}`,
        status: ['active', 'completed', 'planning'][Math.floor(Math.random() * 3)]
      }))
    };
  });
};
```

---

## 🔍 Filterable and Searchable Lists

### 1. Search Functionality

```jsx
import { useState, useMemo } from 'react';
import { mockUsers } from '../data/mockUsers';

function SearchableUserList() {
  const [searchTerm, setSearchTerm] = useState('');
  const [users] = useState(mockUsers);

  const filteredUsers = useMemo(() => {
    return users.filter(user => 
      user.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
      user.email.toLowerCase().includes(searchTerm.toLowerCase()) ||
      user.department.toLowerCase().includes(searchTerm.toLowerCase())
    );
  }, [users, searchTerm]);

  return (
    <div className="searchable-list">
      <div className="search-container">
        <input
          type="text"
          placeholder="Search users by name, email, or department..."
          value={searchTerm}
          onChange={(e) => setSearchTerm(e.target.value)}
          className="search-input"
        />
        <p className="search-results">
          Found {filteredUsers.length} of {users.length} users
        </p>
      </div>
      
      <div className="user-grid">
        {filteredUsers.map(user => (
          <UserCard key={user.id} user={user} />
        ))}
      </div>
      
      {filteredUsers.length === 0 && (
        <div className="no-results">
          <p>No users found matching "{searchTerm}"</p>
        </div>
      )}
    </div>
  );
}

export default SearchableUserList;
```

### 2. Multi-Filter Functionality

```jsx
function FilterableUserList() {
  const [users] = useState(mockUsers);
  const [filters, setFilters] = useState({
    search: '',
    department: 'all',
    role: 'all',
    isActive: 'all'
  });

  const filteredUsers = useMemo(() => {
    return users.filter(user => {
      // Search filter
      if (filters.search && 
          !user.name.toLowerCase().includes(filters.search.toLowerCase()) &&
          !user.email.toLowerCase().includes(filters.search.toLowerCase())) {
        return false;
      }
      
      // Department filter
      if (filters.department !== 'all' && user.department !== filters.department) {
        return false;
      }
      
      // Role filter
      if (filters.role !== 'all' && user.role !== filters.role) {
        return false;
      }
      
      // Active status filter
      if (filters.isActive !== 'all') {
        const isActiveFilter = filters.isActive === 'active';
        if (user.isActive !== isActiveFilter) {
          return false;
        }
      }
      
      return true;
    });
  }, [users, filters]);

  const handleFilterChange = (filterName, value) => {
    setFilters(prev => ({
      ...prev,
      [filterName]: value
    }));
  };

  const clearFilters = () => {
    setFilters({
      search: '',
      department: 'all',
      role: 'all',
      isActive: 'all'
    });
  };

  const departments = [...new Set(users.map(user => user.department))];
  const roles = [...new Set(users.map(user => user.role))];

  return (
    <div className="filterable-list">
      <div className="filters">
        <h3>Filters</h3>
        
        <div className="filter-group">
          <label>Search:</label>
          <input
            type="text"
            value={filters.search}
            onChange={(e) => handleFilterChange('search', e.target.value)}
            placeholder="Search users..."
          />
        </div>
        
        <div className="filter-group">
          <label>Department:</label>
          <select
            value={filters.department}
            onChange={(e) => handleFilterChange('department', e.target.value)}
          >
            <option value="all">All Departments</option>
            {departments.map(dept => (
              <option key={dept} value={dept}>{dept}</option>
            ))}
          </select>
        </div>
        
        <div className="filter-group">
          <label>Role:</label>
          <select
            value={filters.role}
            onChange={(e) => handleFilterChange('role', e.target.value)}
          >
            <option value="all">All Roles</option>
            {roles.map(role => (
              <option key={role} value={role}>{role}</option>
            ))}
          </select>
        </div>
        
        <div className="filter-group">
          <label>Status:</label>
          <select
            value={filters.isActive}
            onChange={(e) => handleFilterChange('isActive', e.target.value)}
          >
            <option value="all">All Status</option>
            <option value="active">Active</option>
            <option value="inactive">Inactive</option>
          </select>
        </div>
        
        <button onClick={clearFilters} className="clear-filters">
          Clear Filters
        </button>
      </div>
      
      <div className="results">
        <h3>Results ({filteredUsers.length} users)</h3>
        <div className="user-grid">
          {filteredUsers.map(user => (
            <UserCard key={user.id} user={user} />
          ))}
        </div>
        
        {filteredUsers.length === 0 && (
          <div className="no-results">
            <p>No users found matching the current filters</p>
            <button onClick={clearFilters}>Clear all filters</button>
          </div>
        )}
      </div>
    </div>
  );
}
```

---

## 🎯 Complete Example: Dynamic Dashboard

### Dashboard Component with Lists and Conditional Rendering

```jsx
// Dashboard.jsx
import { useState, useMemo } from 'react';
import { mockUsers } from '../data/mockUsers';
import UserCard from './UserCard';
import './Dashboard.css';

function Dashboard() {
  const [users] = useState(mockUsers);
  const [selectedDepartment, setSelectedDepartment] = useState('all');
  const [searchTerm, setSearchTerm] = useState('');
  const [showInactive, setShowInactive] = useState(false);
  const [sortBy, setSortBy] = useState('name');

  // Calculate statistics
  const statistics = useMemo(() => {
    const totalUsers = users.length;
    const activeUsers = users.filter(user => user.isActive).length;
    const departments = [...new Set(users.map(user => user.department))];
    const roles = [...new Set(users.map(user => user.role))];
    
    const deptCounts = departments.reduce((acc, dept) => {
      acc[dept] = users.filter(user => user.department === dept).length;
      return acc;
    }, {});

    return {
      totalUsers,
      activeUsers,
      inactiveUsers: totalUsers - activeUsers,
      departments,
      roles,
      deptCounts
    };
  }, [users]);

  // Filter and sort users
  const filteredAndSortedUsers = useMemo(() => {
    let filtered = users.filter(user => {
      // Department filter
      if (selectedDepartment !== 'all' && user.department !== selectedDepartment) {
        return false;
      }
      
      // Search filter
      if (searchTerm && !user.name.toLowerCase().includes(searchTerm.toLowerCase())) {
        return false;
      }
      
      // Active status filter
      if (!showInactive && !user.isActive) {
        return false;
      }
      
      return true;
    });

    // Sort users
    return filtered.sort((a, b) => {
      switch (sortBy) {
        case 'name':
          return a.name.localeCompare(b.name);
        case 'department':
          return a.department.localeCompare(b.department);
        case 'joinDate':
          return new Date(b.joinDate) - new Date(a.joinDate);
        default:
          return 0;
      }
    });
  }, [users, selectedDepartment, searchTerm, showInactive, sortBy]);

  return (
    <div className="dashboard">
      <header className="dashboard-header">
        <h1>User Management Dashboard</h1>
        <p>Manage and view all users in the system</p>
      </header>

      {/* Statistics Cards */}
      <section className="statistics">
        <div className="stat-card">
          <h3>Total Users</h3>
          <p className="stat-number">{statistics.totalUsers}</p>
        </div>
        <div className="stat-card">
          <h3>Active Users</h3>
          <p className="stat-number active">{statistics.activeUsers}</p>
        </div>
        <div className="stat-card">
          <h3>Inactive Users</h3>
          <p className="stat-number inactive">{statistics.inactiveUsers}</p>
        </div>
        <div className="stat-card">
          <h3>Departments</h3>
          <p className="stat-number">{statistics.departments.length}</p>
        </div>
      </section>

      {/* Filters */}
      <section className="filters">
        <h2>Filters & Search</h2>
        <div className="filter-controls">
          <div className="filter-group">
            <label>Search:</label>
            <input
              type="text"
              placeholder="Search by name..."
              value={searchTerm}
              onChange={(e) => setSearchTerm(e.target.value)}
              className="search-input"
            />
          </div>
          
          <div className="filter-group">
            <label>Department:</label>
            <select
              value={selectedDepartment}
              onChange={(e) => setSelectedDepartment(e.target.value)}
            >
              <option value="all">All Departments</option>
              {statistics.departments.map(dept => (
                <option key={dept} value={dept}>
                  {dept} ({statistics.deptCounts[dept]})
                </option>
              ))}
            </select>
          </div>
          
          <div className="filter-group">
            <label>Sort by:</label>
            <select
              value={sortBy}
              onChange={(e) => setSortBy(e.target.value)}
            >
              <option value="name">Name</option>
              <option value="department">Department</option>
              <option value="joinDate">Join Date</option>
            </select>
          </div>
          
          <div className="filter-group">
            <label>
              <input
                type="checkbox"
                checked={showInactive}
                onChange={(e) => setShowInactive(e.target.checked)}
              />
              Show inactive users
            </label>
          </div>
        </div>
      </section>

      {/* Results */}
      <section className="results">
        <div className="results-header">
          <h2>
            Users ({filteredAndSortedUsers.length} of {statistics.totalUsers})
          </h2>
          {filteredAndSortedUsers.length !== statistics.totalUsers && (
            <button 
              onClick={() => {
                setSelectedDepartment('all');
                setSearchTerm('');
                setShowInactive(false);
                setSortBy('name');
              }}
              className="clear-filters"
            >
              Clear all filters
            </button>
          )}
        </div>
        
        {filteredAndSortedUsers.length > 0 ? (
          <div className="user-grid">
            {filteredAndSortedUsers.map(user => (
              <UserCard key={user.id} user={user} />
            ))}
          </div>
        ) : (
          <div className="no-results">
            <h3>No users found</h3>
            <p>Try adjusting your filters or search criteria</p>
            <button 
              onClick={() => {
                setSelectedDepartment('all');
                setSearchTerm('');
                setShowInactive(false);
              }}
              className="reset-button"
            >
              Reset filters
            </button>
          </div>
        )}
      </section>
    </div>
  );
}

export default Dashboard;
```

```css
/* Dashboard.css */
.dashboard {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

.dashboard-header {
  text-align: center;
  margin-bottom: 2rem;
}

.dashboard-header h1 {
  color: #2c3e50;
  margin-bottom: 0.5rem;
}

.dashboard-header p {
  color: #7f8c8d;
  font-size: 1.1rem;
}

/* Statistics */
.statistics {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
  margin-bottom: 2rem;
}

.stat-card {
  background: white;
  padding: 1.5rem;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  text-align: center;
}

.stat-card h3 {
  margin: 0 0 0.5rem 0;
  color: #7f8c8d;
  font-size: 0.9rem;
  text-transform: uppercase;
}

.stat-number {
  font-size: 2rem;
  font-weight: bold;
  margin: 0;
}

.stat-number.active {
  color: #27ae60;
}

.stat-number.inactive {
  color: #e74c3c;
}

/* Filters */
.filters {
  background: #f8f9fa;
  padding: 1.5rem;
  border-radius: 8px;
  margin-bottom: 2rem;
}

.filters h2 {
  margin-top: 0;
  margin-bottom: 1rem;
  color: #2c3e50;
}

.filter-controls {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
  align-items: end;
}

.filter-group {
  display: flex;
  flex-direction: column;
}

.filter-group label {
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #495057;
}

.filter-group input,
.filter-group select {
  padding: 0.5rem;
  border: 1px solid #ced4da;
  border-radius: 4px;
  font-size: 1rem;
}

.search-input {
  width: 100%;
}

.clear-filters {
  background: #6c757d;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.9rem;
}

.clear-filters:hover {
  background: #5a6268;
}

/* Results */
.results-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.results-header h2 {
  margin: 0;
  color: #2c3e50;
}

.user-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1rem;
}

.no-results {
  text-align: center;
  padding: 3rem;
  background: #f8f9fa;
  border-radius: 8px;
}

.no-results h3 {
  margin: 0 0 1rem 0;
  color: #6c757d;
}

.no-results p {
  margin: 0 0 1.5rem 0;
  color: #868e96;
}

.reset-button {
  background: #007bff;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
}

.reset-button:hover {
  background: #0056b3;
}
```

---

## 💡 Best Practices

### 1. List Rendering

- Always use unique, stable keys
- Extract list items into separate components
- Use `useMemo` for expensive filtering/sorting operations
- Handle empty states gracefully

### 2. Conditional Rendering

- Choose the right pattern for your use case
- Keep conditional logic simple and readable
- Avoid deeply nested conditions
- Use early returns to reduce nesting

### 3. Performance

- Use `useMemo` for expensive calculations
- Avoid inline functions in render when possible
- Use `React.memo` for components that re-render unnecessarily
- Implement proper loading and error states

### 4. Accessibility

- Use semantic HTML elements
- Provide alternative text for images
- Ensure keyboard navigation works
- Use ARIA attributes when needed

---

## 🎯 Summary

Today you learned:
- **List Rendering**: Using `.map()` to transform data arrays into JSX
- **Keys**: Understanding why proper keys are crucial for performance and correctness
- **Conditional Rendering**: Multiple techniques for showing/hiding content
- **Mock Data**: Creating and using fake data for development
- **Search & Filter**: Building dynamic, filterable lists
- **Complete Dashboard**: Combining all concepts into a real-world application

---

## ✅ Checklists

- [ ] I can render lists using the `.map()` method
- [ ] I understand why keys are important in React lists
- [ ] I know the difference between good and bad keys
- [ ] I can implement different conditional rendering techniques
- [ ] I can use ternary operators for simple conditions
- [ ] I can use logical AND (&&) for conditional rendering
- [ ] I can handle multiple conditions with switch statements
- [ ] I can create and use mock data for development
- [ ] I can implement search functionality for lists
- [ ] I can create multi-filter systems
- [ ] I can handle empty states and loading states
- [ ] I can sort and filter data efficiently
- [ ] I can build a complete dynamic dashboard
- [ ] I understand performance considerations for lists
- [ ] I'm ready to build real React applications!

---

## 🚀 Next Up

Congratulations! You've completed Week 6 of React Fundamentals. You now have a solid foundation in:

✅ **React Introduction** - Understanding React, SPAs, and Virtual DOM  
✅ **JSX + Components** - Building reusable UI components  
✅ **State + Events** - Making components interactive  
✅ **Lists + Conditional Rendering** - Displaying dynamic data

**Next Week**: We'll dive into **React Core + API Integration** where you'll learn:
- React Router for navigation
- Forms and controlled components
- API integration with useEffect and axios
- Building a complete portfolio website

You're on your way to becoming a React developer! 🎉
