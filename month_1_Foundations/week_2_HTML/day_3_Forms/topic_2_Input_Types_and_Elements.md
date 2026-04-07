# Input Types and Form Elements

## Text Input Types

### Text
Basic single-line text input:
```html
<label for="username">Username:</label>
<input type="text" id="username" name="username" placeholder="Enter username">
```

### Email
Validates email format:
```html
<label for="email">Email:</label>
<input type="email" id="email" name="email" placeholder="user@example.com">
```

### Password
Hides entered characters:
```html
<label for="password">Password:</label>
<input type="password" id="password" name="password">
```

### Search
Styled for search queries:
```html
<label for="search">Search:</label>
<input type="search" id="search" name="search" placeholder="Search...">
```

### URL
Validates URL format:
```html
<label for="website">Website:</label>
<input type="url" id="website" name="website" placeholder="https://example.com">
```

### Tel
For phone numbers:
```html
<label for="phone">Phone:</label>
<input type="tel" id="phone" name="phone" placeholder="+1 (555) 123-4567">
```

## Number and Range Inputs

### Number
Accepts numeric values:
```html
<label for="quantity">Quantity:</label>
<input type="number" id="quantity" name="quantity" min="1" max="100" value="1">
```

### Range
Slider for selecting a number:
```html
<label for="volume">Volume:</label>
<input type="range" id="volume" name="volume" min="0" max="100" value="50">
```

## Date and Time Inputs

### Date
Date picker:
```html
<label for="birthdate">Birth Date:</label>
<input type="date" id="birthdate" name="birthdate">
```

### Time
Time picker:
```html
<label for="meeting-time">Meeting Time:</label>
<input type="time" id="meeting-time" name="meeting-time">
```

### Datetime-local
Date and time together:
```html
<label for="event">Event DateTime:</label>
<input type="datetime-local" id="event" name="event">
```

### Month
Month selector:
```html
<label for="month">Month:</label>
<input type="month" id="month" name="month">
```

### Week
Week selector:
```html
<label for="week">Week:</label>
<input type="week" id="week" name="week">
```

## Selection Inputs

### Checkbox
Multiple selections:
```html
<p>Choose your favorite colors:</p>

<input type="checkbox" id="red" name="color" value="red">
<label for="red">Red</label>

<input type="checkbox" id="blue" name="color" value="blue">
<label for="blue">Blue</label>

<input type="checkbox" id="green" id="green" name="color" value="green">
<label for="green">Green</label>
```

### Radio Buttons
Single selection from options:
```html
<p>Select your favorite fruit:</p>

<input type="radio" id="apple" name="fruit" value="apple">
<label for="apple">Apple</label>

<input type="radio" id="banana" name="fruit" value="banana">
<label for="banana">Banana</label>

<input type="radio" id="orange" name="fruit" value="orange">
<label for="orange">Orange</label>
```

**Important:** Radio buttons with the same `name` attribute are mutually exclusive.

### Checked Attribute
Pre-select options:
```html
<input type="checkbox" id="subscribe" name="subscribe" checked>
<label for="subscribe">Subscribe to newsletter</label>

<input type="radio" id="option1" name="choice" value="1" checked>
<label for="option1">Option 1 (selected)</label>
```

## Dropdown and List Selections

### Select (Dropdown)
```html
<label for="country">Country:</label>
<select id="country" name="country">
    <option value="">Select a country</option>
    <option value="us">United States</option>
    <option value="uk">United Kingdom</option>
    <option value="ca">Canada</option>
    <option value="au">Australia</option>
</select>
```

### Selected Attribute
Pre-select an option:
```html
<select id="color" name="color">
    <option value="red">Red</option>
    <option value="blue" selected>Blue</option>
    <option value="green">Green</option>
</select>
```

### Multiple Selection
Allow multiple selections:
```html
<label for="skills">Skills (hold Ctrl to select multiple):</label>
<select id="skills" name="skills" multiple size="4">
    <option value="html">HTML</option>
    <option value="css">CSS</option>
    <option value="javascript">JavaScript</option>
    <option value="react">React</option>
</select>
```

### Optgroup
Group related options:
```html
<label for="cars">Cars:</label>
<select id="cars" name="cars">
    <optgroup label="German">
        <option value="bmw">BMW</option>
        <option value="mercedes">Mercedes</option>
        <option value="audi">Audi</option>
    </optgroup>
    <optgroup label="Japanese">
        <option value="toyota">Toyota</option>
        <option value="honda">Honda</option>
        <option value="nissan">Nissan</option>
    </optgroup>
</select>
```

## Textarea

Multi-line text input:
```html
<label for="message">Message:</label>
<textarea id="message" name="message" rows="5" cols="40" placeholder="Type your message here..."></textarea>
```

### Textarea Attributes

| Attribute | Description | Example |
|-----------|-------------|---------|
| `rows` | Visible lines | `rows="5"` |
| `cols` | Visible width | `cols="40"` |
| `maxlength` | Max characters | `maxlength="500"` |
| `wrap` | Text wrapping | `wrap="soft"` |

## Buttons

### Submit Button
```html
<button type="submit">Submit Form</button>
<!-- or -->
<input type="submit" value="Submit">
```

### Reset Button
Clears all form fields:
```html
<button type="reset">Clear Form</button>
<!-- or -->
<input type="reset" value="Reset">
```

### Regular Button
No default behavior:
```html
<button type="button" onclick="doSomething()">Click Me</button>
```

## File Upload

```html
<label for="avatar">Upload Avatar:</label>
<input type="file" id="avatar" name="avatar" accept="image/*">

<!-- Multiple files -->
<input type="file" id="photos" name="photos" multiple accept="image/*,.pdf">
```

## Hidden Input

Stores data not visible to users:
```html
<input type="hidden" name="user_id" value="12345">
```

## Fieldset and Legend

Group related form elements:
```html
<fieldset>
    <legend>Personal Information</legend>
    
    <label for="fname">First Name:</label>
    <input type="text" id="fname" name="fname">
    
    <label for="lname">Last Name:</label>
    <input type="text" id="lname" name="lname">
</fieldset>

<fieldset>
    <legend>Contact Information</legend>
    
    <label for="email">Email:</label>
    <input type="email" id="email" name="email">
    
    <label for="phone">Phone:</label>
    <input type="tel" id="phone" name="phone">
</fieldset>
```

## Datalist (Autocomplete)

Provides autocomplete suggestions:
```html
<label for="browser">Choose a browser:</label>
<input list="browsers" id="browser" name="browser">

<datalist id="browsers">
    <option value="Chrome">
    <option value="Firefox">
    <option value="Safari">
    <option value="Edge">
    <option value="Opera">
</datalist>
```

## Complete Form Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Registration Form</title>
</head>
<body>
    <h1>User Registration</h1>
    
    <form action="/register" method="POST">
        <!-- Personal Info -->
        <fieldset>
            <legend>Personal Information</legend>
            
            <label for="firstname">First Name:</label>
            <input type="text" id="firstname" name="firstname" required>
            
            <label for="lastname">Last Name:</label>
            <input type="text" id="lastname" name="lastname" required>
            
            <label for="email">Email:</label>
            <input type="email" id="email" name="email" required>
            
            <label for="password">Password:</label>
            <input type="password" id="password" name="password" minlength="8" required>
            
            <label for="birthdate">Birth Date:</label>
            <input type="date" id="birthdate" name="birthdate">
        </fieldset>
        
        <!-- Preferences -->
        <fieldset>
            <legend>Preferences</legend>
            
            <p>Favorite Color:</p>
            <input type="radio" id="red" name="color" value="red">
            <label for="red">Red</label>
            
            <input type="radio" id="blue" name="color" value="blue">
            <label for="blue">Blue</label>
            
            <input type="radio" id="green" name="color" value="green">
            <label for="green">Green</label>
            
            <p>Interests (select all that apply):</p>
            <input type="checkbox" id="coding" name="interest" value="coding">
            <label for="coding">Coding</label>
            
            <input type="checkbox" id="design" name="interest" value="design">
            <label for="design">Design</label>
            
            <input type="checkbox" id="music" name="interest" value="music">
            <label for="music">Music</label>
            
            <label for="country">Country:</label>
            <select id="country" name="country">
                <option value="">Select...</option>
                <option value="us">United States</option>
                <option value="uk">United Kingdom</option>
                <option value="other">Other</option>
            </select>
        </fieldset>
        
        <!-- Bio -->
        <label for="bio">Bio:</label>
        <textarea id="bio" name="bio" rows="4" placeholder="Tell us about yourself..."></textarea>
        
        <!-- Submit -->
        <button type="submit">Register</button>
        <button type="reset">Clear</button>
    </form>
</body>
</html>
```

## Key Takeaways

- Use appropriate input types for better UX
- Checkboxes for multiple selections
- Radio buttons for single selection
- Select for dropdowns
- Textarea for multi-line text
- Fieldset groups related fields
- Always use labels for accessibility
- Validate with required, min, max attributes