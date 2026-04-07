# Practice Exercise: Create a Signup Form

## Objective

Create a complete signup form for a website. This exercise will help you practice all the form concepts you've learned including various input types, validation, and form structure.

## Requirements

Create an HTML file with a signup form that includes:

1. **Personal Information**
   - First name (text, required)
   - Last name (text, required)
   - Email (email type, required)
   - Password (password type, required, min 8 characters)
   - Confirm password (password type, required)

2. **Additional Details**
   - Phone number (tel type)
   - Date of birth (date type)
   - Gender (radio buttons)

3. **Preferences**
   - Country (dropdown select)
   - Interests (checkboxes)
   - How did you hear about us? (select dropdown)

4. **Terms and Submission**
   - Terms and conditions checkbox (required)
   - Newsletter subscription checkbox (optional)
   - Submit button
   - Reset button

## Step-by-Step Instructions

### Step 1: Create the Basic Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sign Up - MERN Stack Course</title>
</head>
<body>
    <h1>Create Your Account</h1>
    
    <form action="/signup" method="POST" id="signup-form">
        <!-- Form fields will go here -->
    </form>
</body>
</html>
```

### Step 2: Add Personal Information Fieldset

```html
<fieldset>
    <legend>Personal Information</legend>
    
    <label for="firstname">First Name:</label>
    <input type="text" id="firstname" name="firstname" required placeholder="John">
    
    <label for="lastname">Last Name:</label>
    <input type="text" id="lastname" name="lastname" required placeholder="Doe">
    
    <label for="email">Email Address:</label>
    <input type="email" id="email" name="email" required placeholder="john@example.com">
    
    <label for="password">Password:</label>
    <input type="password" id="password" name="password" required minlength="8" placeholder="Minimum 8 characters">
    
    <label for="confirm-password">Confirm Password:</label>
    <input type="password" id="confirm-password" name="confirm-password" required placeholder="Re-enter password">
</fieldset>
```

### Step 3: Add Additional Details Fieldset

```html
<fieldset>
    <legend>Additional Details</legend>
    
    <label for="phone">Phone Number:</label>
    <input type="tel" id="phone" name="phone" placeholder="+1 (555) 123-4567">
    
    <label for="dob">Date of Birth:</label>
    <input type="date" id="dob" name="dob">
    
    <p>Gender:</p>
    <input type="radio" id="male" name="gender" value="male">
    <label for="male">Male</label>
    
    <input type="radio" id="female" name="gender" value="female">
    <label for="female">Female</label>
    
    <input type="radio" id="other" name="gender" value="other">
    <label for="other">Other</label>
    
    <input type="radio" id="prefer-not" name="gender" value="prefer-not-to-say">
    <label for="prefer-not">Prefer not to say</label>
</fieldset>
```

### Step 4: Add Preferences Fieldset

```html
<fieldset>
    <legend>Preferences</legend>
    
    <label for="country">Country:</label>
    <select id="country" name="country" required>
        <option value="">Select your country</option>
        <option value="us">United States</option>
        <option value="uk">United Kingdom</option>
        <option value="ca">Canada</option>
        <option value="au">Australia</option>
        <option value="in">India</option>
        <option value="other">Other</option>
    </select>
    
    <p>Interests (select all that apply):</p>
    <input type="checkbox" id="webdev" name="interests" value="webdev">
    <label for="webdev">Web Development</label>
    
    <input type="checkbox" id="mobiledev" name="interests" value="mobiledev">
    <label for="mobiledev">Mobile Development</label>
    
    <input type="checkbox" id="data" name="interests" value="data">
    <label for="data">Data Science</label>
    
    <input type="checkbox" id="ai" name="interests" value="ai">
    <label for="ai">Artificial Intelligence</label>
    
    <input type="checkbox" id="cloud" name="interests" value="cloud">
    <label for="cloud">Cloud Computing</label>
    
    <label for="source">How did you hear about us?</label>
    <select id="source" name="source">
        <option value="">Select an option</option>
        <option value="google">Google Search</option>
        <option value="social">Social Media</option>
        <option value="friend">Friend/Colleague</option>
        <option value="blog">Tech Blog</option>
        <option value="youtube">YouTube</option>
        <option value="other">Other</option>
    </select>
</fieldset>
```

### Step 5: Add Terms and Submit Section

```html
<div class="terms">
    <input type="checkbox" id="terms" name="terms" required>
    <label for="terms">I agree to the <a href="/terms">Terms and Conditions</a> and <a href="/privacy">Privacy Policy</a></label>
</div>

<div class="newsletter">
    <input type="checkbox" id="newsletter" name="newsletter">
    <label for="newsletter">Subscribe to our newsletter for updates and tips</label>
</div>

<div class="buttons">
    <button type="submit">Create Account</button>
    <button type="reset">Clear Form</button>
</div>
```

## Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sign Up - MERN Stack Course</title>
</head>
<body>
    <h1>Create Your Account</h1>
    <p>Join our MERN Stack development course and start building amazing web applications!</p>
    
    <form action="/signup" method="POST" id="signup-form">
        
        <!-- Personal Information -->
        <fieldset>
            <legend>Personal Information</legend>
            
            <div class="form-group">
                <label for="firstname">First Name: *</label>
                <input type="text" id="firstname" name="firstname" required placeholder="John" autocomplete="given-name">
            </div>
            
            <div class="form-group">
                <label for="lastname">Last Name: *</label>
                <input type="text" id="lastname" name="lastname" required placeholder="Doe" autocomplete="family-name">
            </div>
            
            <div class="form-group">
                <label for="email">Email Address: *</label>
                <input type="email" id="email" name="email" required placeholder="john@example.com" autocomplete="email">
            </div>
            
            <div class="form-group">
                <label for="password">Password: *</label>
                <input type="password" id="password" name="password" required minlength="8" placeholder="Minimum 8 characters">
                <small>Password must be at least 8 characters long</small>
            </div>
            
            <div class="form-group">
                <label for="confirm-password">Confirm Password: *</label>
                <input type="password" id="confirm-password" name="confirm-password" required placeholder="Re-enter your password">
            </div>
        </fieldset>
        
        <!-- Additional Details -->
        <fieldset>
            <legend>Additional Details</legend>
            
            <div class="form-group">
                <label for="phone">Phone Number:</label>
                <input type="tel" id="phone" name="phone" placeholder="+1 (555) 123-4567" autocomplete="tel">
            </div>
            
            <div class="form-group">
                <label for="dob">Date of Birth:</label>
                <input type="date" id="dob" name="dob">
            </div>
            
            <div class="form-group">
                <p>Gender:</p>
                <input type="radio" id="male" name="gender" value="male">
                <label for="male">Male</label>
                
                <input type="radio" id="female" name="gender" value="female">
                <label for="female">Female</label>
                
                <input type="radio" id="other" name="gender" value="other">
                <label for="other">Other</label>
                
                <input type="radio" id="prefer-not" name="gender" value="prefer-not-to-say">
                <label for="prefer-not">Prefer not to say</label>
            </div>
        </fieldset>
        
        <!-- Preferences -->
        <fieldset>
            <legend>Preferences</legend>
            
            <div class="form-group">
                <label for="country">Country: *</label>
                <select id="country" name="country" required>
                    <option value="">-- Select your country --</option>
                    <option value="us">United States</option>
                    <option value="uk">United Kingdom</option>
                    <option value="ca">Canada</option>
                    <option value="au">Australia</option>
                    <option value="in">India</option>
                    <option value="de">Germany</option>
                    <option value="fr">France</option>
                    <option value="other">Other</option>
                </select>
            </div>
            
            <div class="form-group">
                <p>Interests (select all that apply):</p>
                <input type="checkbox" id="webdev" name="interests" value="webdev">
                <label for="webdev">Web Development</label>
                
                <input type="checkbox" id="mobiledev" name="interests" value="mobiledev">
                <label for="mobiledev">Mobile Development</label>
                
                <input type="checkbox" id="data" name="interests" value="data">
                <label for="data">Data Science</label>
                
                <input type="checkbox" id="ai" name="interests" value="ai">
                <label for="ai">Artificial Intelligence</label>
                
                <input type="checkbox" id="cloud" name="interests" value="cloud">
                <label for="cloud">Cloud Computing</label>
                
                <input type="checkbox" id="devops" name="interests" value="devops">
                <label for="devops">DevOps</label>
            </div>
            
            <div class="form-group">
                <label for="source">How did you hear about us?</label>
                <select id="source" name="source">
                    <option value="">-- Select an option --</option>
                    <option value="google">Google Search</option>
                    <option value="social">Social Media</option>
                    <option value="friend">Friend/Colleague</option>
                    <option value="blog">Tech Blog</option>
                    <option value="youtube">YouTube</option>
                    <option value="course">Online Course Platform</option>
                    <option value="other">Other</option>
                </select>
            </div>
            
            <div class="form-group">
                <label for="experience">Programming Experience:</label>
                <select id="experience" name="experience">
                    <option value="">-- Select experience level --</option>
                    <option value="beginner">Beginner (no experience)</option>
                    <option value="basic">Basic (some experience)</option>
                    <option value="intermediate">Intermediate</option>
                    <option value="advanced">Advanced</option>
                    <option value="professional">Professional developer</option>
                </select>
            </div>
        </fieldset>
        
        <!-- Terms and Submission -->
        <div class="terms-section">
            <div class="form-group terms">
                <input type="checkbox" id="terms" name="terms" required>
                <label for="terms">
                    I agree to the <a href="/terms" target="_blank">Terms and Conditions</a> and 
                    <a href="/privacy" target="_blank">Privacy Policy</a> *
                </label>
            </div>
            
            <div class="form-group newsletter">
                <input type="checkbox" id="newsletter" name="newsletter">
                <label for="newsletter">
                    Subscribe to our newsletter for updates, tips, and special offers
                </label>
            </div>
        </div>
        
        <!-- Form Buttons -->
        <div class="form-buttons">
            <button type="submit">Create Account</button>
            <button type="reset">Clear Form</button>
        </div>
        
        <p class="login-link">
            Already have an account? <a href="/login">Login here</a>
        </p>
        
    </form>
</body>
</html>
```

## Checklist

Before you finish, verify:

- [ ] Proper HTML document structure
- [ ] Form with `action` and `method` attributes
- [ ] Fieldsets grouping related fields
- [ ] Legends for each fieldset
- [ ] Labels for all inputs
- [ ] Text inputs for name fields
- [ ] Email input with validation
- [ ] Password inputs (hidden characters)
- [ ] At least one `required` field
- [ ] Radio buttons for single choice
- [ ] Checkboxes for multiple choices
- [ ] Select dropdown for country
- [ ] Date input for birth date
- [ ] Terms checkbox (required)
- [ ] Submit button
- [ ] Reset button
- [ ] Placeholder text where appropriate

## Extension Challenges

1. **Add more validation** - Use `pattern` attribute for phone number format
2. **Add a profile picture upload** - Use `type="file"` with accept for images
3. **Create a login form** - Simpler form with just email and password
4. **Add a contact form** - Include textarea for message
5. **Style the form** - Add basic CSS to make it look better
6. **Add autocomplete** - Use `autocomplete` attributes for better UX
7. **Create a multi-step form** - Split into multiple pages/sections

## Key Takeaways

- Forms collect user input
- Use appropriate input types for validation
- Group related fields with fieldset
- Always use labels for accessibility
- Mark required fields clearly
- Use placeholders for hints
- Include both submit and reset buttons
- Test form validation in browser