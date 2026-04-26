# Day 2: Forms + Controlled Components

## Introduction to Forms in React

Forms are essential for collecting user input in web applications. In React, we handle forms differently than in traditional HTML because React maintains its own state. Understanding controlled vs uncontrolled components is crucial for effective form handling.

## Controlled vs Uncontrolled Components

### Controlled Components
A controlled component is an input form element whose value is controlled by React state.

```jsx
import { useState } from 'react';

function ControlledInput() {
  const [value, setValue] = useState('');

  const handleChange = (e) => {
    setValue(e.target.value);
  };

  return (
    <input
      type="text"
      value={value}
      onChange={handleChange}
      placeholder="Enter your name"
    />
  );
}
```

**Key characteristics:**
- React state is the single source of truth
- Input value is controlled by React state
- Changes are handled through event handlers
- Validation and formatting can be applied in real-time

### Uncontrolled Components
An uncontrolled component maintains its own internal state.

```jsx
import { useRef } from 'react';

function UncontrolledInput() {
  const inputRef = useRef(null);

  const handleSubmit = (e) => {
    e.preventDefault();
    alert('Name: ' + inputRef.current.value);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        ref={inputRef}
        defaultValue="Default value"
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

**Key characteristics:**
- Uses refs to access DOM values
- Maintains its own internal state
- Less code for simple forms
- Harder to implement real-time validation

## Building a Complete Form

Let's create a comprehensive registration form using controlled components:

```jsx
import { useState } from 'react';

function RegistrationForm() {
  const [formData, setFormData] = useState({
    username: '',
    email: '',
    password: '',
    confirmPassword: '',
    age: '',
    gender: '',
    interests: [],
    newsletter: false
  });

  const [errors, setErrors] = useState({});

  const handleChange = (e) => {
    const { name, value, type, checked } = e.target;
    
    if (type === 'checkbox') {
      setFormData(prev => ({
        ...prev,
        [name]: checked
      }));
    } else {
      setFormData(prev => ({
        ...prev,
        [name]: value
      }));
    }
  };

  const handleInterestChange = (e) => {
    const { value, checked } = e.target;
    
    if (checked) {
      setFormData(prev => ({
        ...prev,
        interests: [...prev.interests, value]
      }));
    } else {
      setFormData(prev => ({
        ...prev,
        interests: prev.interests.filter(interest => interest !== value)
      }));
    }
  };

  const validateForm = () => {
    const newErrors = {};
    
    if (!formData.username.trim()) {
      newErrors.username = 'Username is required';
    } else if (formData.username.length < 3) {
      newErrors.username = 'Username must be at least 3 characters';
    }
    
    if (!formData.email.trim()) {
      newErrors.email = 'Email is required';
    } else if (!/\S+@\S+\.\S+/.test(formData.email)) {
      newErrors.email = 'Email is invalid';
    }
    
    if (!formData.password) {
      newErrors.password = 'Password is required';
    } else if (formData.password.length < 6) {
      newErrors.password = 'Password must be at least 6 characters';
    }
    
    if (formData.password !== formData.confirmPassword) {
      newErrors.confirmPassword = 'Passwords do not match';
    }
    
    if (!formData.age || formData.age < 18) {
      newErrors.age = 'You must be at least 18 years old';
    }
    
    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    
    if (validateForm()) {
      console.log('Form submitted:', formData);
      alert('Registration successful!');
      // Reset form
      setFormData({
        username: '',
        email: '',
        password: '',
        confirmPassword: '',
        age: '',
        gender: '',
        interests: [],
        newsletter: false
      });
    }
  };

  return (
    <div style={{ maxWidth: '500px', margin: '0 auto', padding: '20px' }}>
      <h2>Registration Form</h2>
      
      <form onSubmit={handleSubmit}>
        {/* Username */}
        <div style={{ marginBottom: '15px' }}>
          <label htmlFor="username">Username:</label>
          <input
            type="text"
            id="username"
            name="username"
            value={formData.username}
            onChange={handleChange}
            style={{ 
              width: '100%', 
              padding: '8px',
              border: errors.username ? '1px solid red' : '1px solid #ccc'
            }}
          />
          {errors.username && <p style={{ color: 'red', fontSize: '12px' }}>{errors.username}</p>}
        </div>

        {/* Email */}
        <div style={{ marginBottom: '15px' }}>
          <label htmlFor="email">Email:</label>
          <input
            type="email"
            id="email"
            name="email"
            value={formData.email}
            onChange={handleChange}
            style={{ 
              width: '100%', 
              padding: '8px',
              border: errors.email ? '1px solid red' : '1px solid #ccc'
            }}
          />
          {errors.email && <p style={{ color: 'red', fontSize: '12px' }}>{errors.email}</p>}
        </div>

        {/* Password */}
        <div style={{ marginBottom: '15px' }}>
          <label htmlFor="password">Password:</label>
          <input
            type="password"
            id="password"
            name="password"
            value={formData.password}
            onChange={handleChange}
            style={{ 
              width: '100%', 
              padding: '8px',
              border: errors.password ? '1px solid red' : '1px solid #ccc'
            }}
          />
          {errors.password && <p style={{ color: 'red', fontSize: '12px' }}>{errors.password}</p>}
        </div>

        {/* Confirm Password */}
        <div style={{ marginBottom: '15px' }}>
          <label htmlFor="confirmPassword">Confirm Password:</label>
          <input
            type="password"
            id="confirmPassword"
            name="confirmPassword"
            value={formData.confirmPassword}
            onChange={handleChange}
            style={{ 
              width: '100%', 
              padding: '8px',
              border: errors.confirmPassword ? '1px solid red' : '1px solid #ccc'
            }}
          />
          {errors.confirmPassword && <p style={{ color: 'red', fontSize: '12px' }}>{errors.confirmPassword}</p>}
        </div>

        {/* Age */}
        <div style={{ marginBottom: '15px' }}>
          <label htmlFor="age">Age:</label>
          <input
            type="number"
            id="age"
            name="age"
            value={formData.age}
            onChange={handleChange}
            min="18"
            style={{ 
              width: '100%', 
              padding: '8px',
              border: errors.age ? '1px solid red' : '1px solid #ccc'
            }}
          />
          {errors.age && <p style={{ color: 'red', fontSize: '12px' }}>{errors.age}</p>}
        </div>

        {/* Gender */}
        <div style={{ marginBottom: '15px' }}>
          <label>Gender:</label>
          <div>
            <label>
              <input
                type="radio"
                name="gender"
                value="male"
                checked={formData.gender === 'male'}
                onChange={handleChange}
              /> Male
            </label>
            <label style={{ marginLeft: '10px' }}>
              <input
                type="radio"
                name="gender"
                value="female"
                checked={formData.gender === 'female'}
                onChange={handleChange}
              /> Female
            </label>
            <label style={{ marginLeft: '10px' }}>
              <input
                type="radio"
                name="gender"
                value="other"
                checked={formData.gender === 'other'}
                onChange={handleChange}
              /> Other
            </label>
          </div>
        </div>

        {/* Interests */}
        <div style={{ marginBottom: '15px' }}>
          <label>Interests:</label>
          <div>
            <label>
              <input
                type="checkbox"
                value="coding"
                checked={formData.interests.includes('coding')}
                onChange={handleInterestChange}
              /> Coding
            </label>
            <label style={{ marginLeft: '10px' }}>
              <input
                type="checkbox"
                value="design"
                checked={formData.interests.includes('design')}
                onChange={handleInterestChange}
              /> Design
            </label>
            <label style={{ marginLeft: '10px' }}>
              <input
                type="checkbox"
                value="music"
                checked={formData.interests.includes('music')}
                onChange={handleInterestChange}
              /> Music
            </label>
          </div>
        </div>

        {/* Newsletter */}
        <div style={{ marginBottom: '15px' }}>
          <label>
            <input
              type="checkbox"
              name="newsletter"
              checked={formData.newsletter}
              onChange={handleChange}
            /> Subscribe to newsletter
          </label>
        </div>

        {/* Submit Button */}
        <button 
          type="submit" 
          style={{ 
            padding: '10px 20px', 
            backgroundColor: '#007bff', 
            color: 'white', 
            border: 'none', 
            borderRadius: '4px',
            cursor: 'pointer'
          }}
        >
          Register
        </button>
      </form>
    </div>
  );
}

export default RegistrationForm;
```

## Form Validation Techniques

### Real-time Validation
```jsx
function RealTimeValidation() {
  const [email, setEmail] = useState('');
  const [emailError, setEmailError] = useState('');

  const validateEmail = (value) => {
    if (!value) {
      setEmailError('Email is required');
    } else if (!/\S+@\S+\.\S+/.test(value)) {
      setEmailError('Email is invalid');
    } else {
      setEmailError('');
    }
  };

  const handleEmailChange = (e) => {
    const value = e.target.value;
    setEmail(value);
    validateEmail(value);
  };

  return (
    <div>
      <input
        type="email"
        value={email}
        onChange={handleEmailChange}
        style={{ borderColor: emailError ? 'red' : 'green' }}
      />
      {emailError && <p style={{ color: 'red' }}>{emailError}</p>}
    </div>
  );
}
```

### Custom Validation Hook
```jsx
function useFormValidation(initialState, validate) {
  const [values, setValues] = useState(initialState);
  const [errors, setErrors] = useState({});
  const [isSubmitting, setIsSubmitting] = useState(false);

  const handleChange = (e) => {
    const { name, value, type, checked } = e.target;
    
    setValues(prev => ({
      ...prev,
      [name]: type === 'checkbox' ? checked : value
    }));
  };

  const handleSubmit = (callback) => (e) => {
    e.preventDefault();
    const validationErrors = validate(values);
    setErrors(validationErrors);
    
    if (Object.keys(validationErrors).length === 0) {
      setIsSubmitting(true);
      callback(values);
    }
  };

  return {
    values,
    errors,
    isSubmitting,
    handleChange,
    handleSubmit
  };
}

// Usage:
const validate = (values) => {
  const errors = {};
  if (!values.email) errors.email = 'Email is required';
  if (!values.password) errors.password = 'Password is required';
  return errors;
};

function MyForm() {
  const { values, errors, handleChange, handleSubmit } = useFormValidation(
    { email: '', password: '' },
    validate
  );

  const submitForm = (formData) => {
    console.log('Form submitted:', formData);
  };

  return (
    <form onSubmit={handleSubmit(submitForm)}>
      <input
        type="email"
        name="email"
        value={values.email}
        onChange={handleChange}
      />
      {errors.email && <span>{errors.email}</span>}
      
      <input
        type="password"
        name="password"
        value={values.password}
        onChange={handleChange}
      />
      {errors.password && <span>{errors.password}</span>}
      
      <button type="submit">Submit</button>
    </form>
  );
}
```

## Working with Different Input Types

### Select Dropdown
```jsx
function SelectExample() {
  const [selectedCountry, setSelectedCountry] = useState('');

  return (
    <select
      value={selectedCountry}
      onChange={(e) => setSelectedCountry(e.target.value)}
    >
      <option value="">Select a country</option>
      <option value="usa">United States</option>
      <option value="canada">Canada</option>
      <option value="uk">United Kingdom</option>
    </select>
  );
}
```

### Textarea
```jsx
function TextareaExample() {
  const [message, setMessage] = useState('');

  return (
    <textarea
      value={message}
      onChange={(e) => setMessage(e.target.value)}
      placeholder="Type your message here..."
      rows={4}
      cols={50}
    />
  );
}
```

### File Input
```jsx
function FileInputExample() {
  const [selectedFile, setSelectedFile] = useState(null);

  const handleFileChange = (e) => {
    const file = e.target.files[0];
    setSelectedFile(file);
  };

  return (
    <div>
      <input
        type="file"
        onChange={handleFileChange}
        accept="image/*"
      />
      {selectedFile && <p>Selected: {selectedFile.name}</p>}
    </div>
  );
}
```

## Form Libraries

While you can build forms from scratch, libraries can simplify complex form handling:

### React Hook Form
```jsx
import { useForm } from 'react-hook-form';

function ReactHookFormExample() {
  const { register, handleSubmit, formState: { errors } } = useForm();

  const onSubmit = (data) => {
    console.log(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input
        {...register('email', { 
          required: 'Email is required',
          pattern: {
            value: /\S+@\S+\.\S+/,
            message: 'Invalid email format'
          }
        })}
      />
      {errors.email && <p>{errors.email.message}</p>}
      
      <button type="submit">Submit</button>
    </form>
  );
}
```

## Best Practices

1. **Use controlled components** for better control and validation
2. **Implement proper validation** with clear error messages
3. **Provide immediate feedback** to users
4. **Handle form state properly** to avoid unexpected behavior
5. **Use semantic HTML** for accessibility
6. **Test form functionality** thoroughly
7. **Consider using form libraries** for complex forms

## Common Pitfalls

1. **Not updating state properly** - Always use the functional update form when depending on previous state
2. **Missing key prop** in dynamic form fields
3. **Not preventing default form submission** with `e.preventDefault()`
4. **Forgetting to reset form** after successful submission
5. **Not handling edge cases** in validation

## Practice Exercise

Create a contact form with the following fields:
- Name (text input, required)
- Email (email input, required, valid email format)
- Phone (tel input, optional)
- Subject (select dropdown)
- Message (textarea, required, min 10 characters)
- Terms acceptance (checkbox, required)

Add real-time validation and display appropriate error messages.

## Summary

Forms in React require understanding of:
- Controlled vs uncontrolled components
- State management for form data
- Event handling for user input
- Validation techniques
- Different input types and their handling
- Best practices for user experience

Mastering forms will enable you to create interactive applications that effectively collect and process user input.

## Checklists

- [ ] Understand the difference between controlled and uncontrolled components
- [ ] Create a basic controlled form with useState
- [ ] Implement form validation with error messages
- [ ] Handle different input types (text, email, password, checkbox, radio)
- [ ] Use select dropdowns and textareas
- [ ] Implement real-time validation
- [ ] Create custom validation hooks
- [ ] Handle form submission properly
- [ ] Reset form after successful submission
- [ ] Practice building complex forms with multiple field types
- [ ] Explore form libraries like React Hook Form
- [ ] Test form accessibility and usability
