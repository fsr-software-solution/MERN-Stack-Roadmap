# Form Basics

## What are HTML Forms?

Forms are used to collect user input on websites. They allow users to submit data such as text, selections, and files to a server for processing. Forms are essential for login pages, registration, contact forms, surveys, and more.

## Basic Form Structure

```html
<form action="/submit" method="POST">
    <!-- Form elements go here -->
    <input type="text" name="username">
    <button type="submit">Submit</button>
</form>
```

### Form Attributes

| Attribute | Description | Example |
|-----------|-------------|---------|
| `action` | URL where form data is sent | `action="/api/register"` |
| `method` | HTTP method (GET or POST) | `method="POST"` |
| `id` | Unique identifier | `id="login-form"` |
| `name` | Name for the form | `name="registration"` |
| `autocomplete` | Enable/disable autocomplete | `autocomplete="on"` |
| `novalidate` | Skip validation | `novalidate` |
| `target` | Where to display response | `target="_blank"` |

## The `<form>` Tag

The `<form>` element wraps all form controls and defines the form's behavior.

```html
<form action="/submit-form" method="POST" id="myForm" name="myForm">
    <!-- Input fields, buttons, etc. -->
</form>
```

### Action Attribute

Specifies where to send form data when submitted:

```html
<!-- Send to a specific URL -->
<form action="/api/contact">

<!-- Send to same page -->
<form action="">

<!-- Send to different page -->
<form action="thank-you.html">
```

### Method Attribute

Defines how data is sent:

**GET Method:**
- Appends data to URL
- Visible in address bar
- Limited data size
- Used for searches, filters

```html
<form method="GET" action="/search">
    <input type="text" name="query">
    <button>Search</button>
</form>
<!-- Result: /search?query=userinput -->
```

**POST Method:**
- Sends data in request body
- Not visible in URL
- No data size limit
- Used for sensitive data, file uploads

```html
<form method="POST" action="/login">
    <input type="text" name="username">
    <input type="password" name="password">
    <button>Login</button>
</form>
```

## Input Elements

### Text Input

```html
<label for="name">Name:</label>
<input type="text" id="name" name="name" placeholder="Enter your name">
```

### Email Input

```html
<label for="email">Email:</label>
<input type="email" id="email" name="email" placeholder="your@email.com">
```

### Password Input

```html
<label for="password">Password:</label>
<input type="password" id="password" name="password">
```

### Number Input

```html
<label for="age">Age:</label>
<input type="number" id="age" name="age" min="18" max="100">
```

### Submit Button

```html
<button type="submit">Submit</button>
<!-- or -->
<input type="submit" value="Submit">
```

## Common Input Types

| Type | Description | Example |
|------|-------------|---------|
| `text` | Single line text | `<input type="text">` |
| `email` | Email address | `<input type="email">` |
| `password` | Hidden password | `<input type="password">` |
| `number` | Numeric input | `<input type="number">` |
| `tel` | Phone number | `<input type="tel">` |
| `url` | URL input | `<input type="url">` |
| `date` | Date picker | `<input type="date">` |
| `checkbox` | Checkbox | `<input type="checkbox">` |
| `radio` | Radio button | `<input type="radio">` |
| `file` | File upload | `<input type="file">` |
| `hidden` | Hidden field | `<input type="hidden">` |
| `submit` | Submit button | `<input type="submit">` |

## Label Element

The `<label>` element associates text with form controls:

```html
<!-- Explicit association (recommended) -->
<label for="username">Username:</label>
<input type="text" id="username" name="username">

<!-- Implicit association -->
<label>
    Username:
    <input type="text" name="username">
</label>
```

## Placeholder and Value

```html
<!-- Placeholder shows hint text -->
<input type="text" placeholder="Enter your name">

<!-- Value sets initial value -->
<input type="text" value="Default text">

<!-- Both together -->
<input type="text" placeholder="Enter name" value="John">
```

## Required Fields

```html
<!-- Field must be filled before submission -->
<input type="text" name="name" required>

<!-- Optional field -->
<input type="text" name="nickname">
```

## Disabled and Readonly

```html
<!-- Disabled: cannot interact, not submitted -->
<input type="text" name="disabled" disabled>

<!-- Readonly: can see but not edit, is submitted -->
<input type="text" name="readonly" value="Cannot edit" readonly>
```

## Complete Form Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact Form</title>
</head>
<body>
    <h1>Contact Us</h1>
    
    <form action="/submit-contact" method="POST">
        <div>
            <label for="name">Full Name:</label>
            <input type="text" id="name" name="name" required placeholder="John Doe">
        </div>
        
        <div>
            <label for="email">Email Address:</label>
            <input type="email" id="email" name="email" required placeholder="john@example.com">
        </div>
        
        <div>
            <label for="subject">Subject:</label>
            <input type="text" id="subject" name="subject" placeholder="What is this about?">
        </div>
        
        <div>
            <label for="message">Message:</label>
            <textarea id="message" name="message" rows="5" placeholder="Type your message here..."></textarea>
        </div>
        
        <button type="submit">Send Message</button>
    </form>
</body>
</html>
```

## Form Validation Attributes

| Attribute | Description | Example |
|-----------|-------------|---------|
| `required` | Field must be filled | `required` |
| `minlength` | Minimum characters | `minlength="3"` |
| `maxlength` | Maximum characters | `maxlength="50"` |
| `min` | Minimum value | `min="1"` |
| `max` | Maximum value | `max="100"` |
| `pattern` | Regex pattern | `pattern="[A-Za-z]+"` |

## Best Practices

1. **Always use labels** - Improves accessibility
2. **Group related fields** - Use fieldset and legend
3. **Provide clear placeholders** - Help users understand what to enter
4. **Mark required fields** - Use `required` attribute
5. **Use appropriate input types** - Better UX and validation
6. **Include submit button** - Make it clear how to submit

## Key Takeaways

- Forms collect user input
- Use `<form>` to wrap form elements
- `action` specifies where data is sent
- `method` defines GET or POST
- Use `<label>` for accessibility
- Various input types for different data
- Use `required` for mandatory fields
- Always include a submit button