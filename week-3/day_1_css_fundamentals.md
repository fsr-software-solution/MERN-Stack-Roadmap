# Day 1: CSS Fundamentals

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Understand CSS syntax and rule structure
- Use different types of selectors effectively
- Apply colors, fonts, and text properties
- Implement inline, internal, and external CSS
- Create basic styling with backgrounds, borders, and shadows

---

## 📚 What is CSS?

**CSS (Cascading Style Sheets)** is the language used to style and layout web pages. It works alongside HTML to control the visual presentation of your website.

### Why CSS Matters:
- **Separation of Concerns**: HTML handles structure, CSS handles presentation
- **Consistency**: Apply the same styles across multiple pages
- **Maintainability**: Update styles in one place to affect the entire site
- **User Experience**: Create visually appealing and user-friendly interfaces

---

## 🏗️ CSS Syntax and Rule Structure

### Basic CSS Rule Structure

```css
selector {
  property: value;
  property: value;
}
```

### Example:
```css
h1 {
  color: blue;
  font-size: 24px;
  text-align: center;
}
```

**Breakdown:**
- `h1` = **Selector** (targets HTML elements)
- `color` = **Property** (what you want to style)
- `blue` = **Value** (how you want to style it)
- `{}` = **Declaration block** (contains property-value pairs)
- `;` = **Separator** (ends each declaration)

---

## 🎯 CSS Selectors

Selectors are patterns used to select and style HTML elements.

### 1. Element Selectors
Target all elements of a specific type.

```css
p {
  color: #333;
  line-height: 1.6;
}

button {
  background-color: #007bff;
  border: none;
  padding: 10px 20px;
}
```

### 2. Class Selectors
Target elements with a specific class attribute. Use a dot (`.`) prefix.

```css
.highlight {
  background-color: yellow;
  font-weight: bold;
}

.btn-primary {
  background-color: #007bff;
  color: white;
}
```

**HTML Usage:**
```html
<p class="highlight">This text is highlighted!</p>
<button class="btn-primary">Click Me</button>
```

### 3. ID Selectors
Target a unique element with a specific ID. Use a hash (`#`) prefix.

```css
#header {
  background-color: #f8f9fa;
  padding: 20px;
}

#main-content {
  max-width: 1200px;
  margin: 0 auto;
}
```

**HTML Usage:**
```html
<header id="header">Welcome</header>
<main id="main-content">Main content here</main>
```

### 4. Attribute Selectors
Target elements based on their attributes.

```css
/* Elements with a specific attribute */
input[type="text"] {
  border: 1px solid #ccc;
  padding: 8px;
}

/* Elements with attribute starting with value */
a[href^="https"] {
  color: green;
}

/* Elements with attribute containing value */
[class*="btn"] {
  cursor: pointer;
}
```

### 5. Pseudo-classes
Target elements based on their state or position.

```css
/* Hover state */
button:hover {
  background-color: #0056b3;
}

/* First child */
li:first-child {
  font-weight: bold;
}

/* Focus state */
input:focus {
  outline: 2px solid #007bff;
  outline-offset: 2px;
}

/* Visited links */
a:visited {
  color: purple;
}
```

---

## 🎨 Colors, Fonts, and Text Properties

### Colors

```css
/* Color formats */
.text-primary {
  color: #007bff;        /* Hex */
  color: rgb(0, 123, 255); /* RGB */
  color: rgba(0, 123, 255, 0.5); /* RGBA with transparency */
  color: hsl(211, 98%, 48%); /* HSL */
  color: blue;           /* Named color */
}

/* Background colors */
.bg-light {
  background-color: #f8f9fa;
}

.bg-gradient {
  background: linear-gradient(45deg, #007bff, #6f42c1);
}
```

### Typography

```css
/* Font properties */
.heading {
  font-family: 'Arial', sans-serif;
  font-size: 32px;
  font-weight: bold;
  font-style: normal;
  line-height: 1.2;
}

/* Text properties */
.paragraph {
  color: #333;
  text-align: justify;
  text-decoration: none;
  text-transform: capitalize;
  letter-spacing: 1px;
  word-spacing: 2px;
  text-indent: 20px;
}

/* Web fonts (Google Fonts) */
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;700&display=swap');

body {
  font-family: 'Roboto', sans-serif;
}
```

---

## 🔗 Ways to Add CSS

### 1. Inline CSS
Apply styles directly to HTML elements using the `style` attribute.

```html
<p style="color: red; font-size: 18px;">This is inline CSS</p>
```

**Pros:**
- Quick for testing
- High specificity

**Cons:**
- Hard to maintain
- Mixes structure and presentation
- Not reusable

### 2. Internal CSS
Place CSS rules inside a `<style>` tag in the HTML `<head>` section.

```html
<!DOCTYPE html>
<html>
<head>
  <title>Internal CSS Example</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 20px;
    }
    
    .container {
      max-width: 1200px;
      margin: 0 auto;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Internal CSS Example</h1>
  </div>
</body>
</html>
```

**Pros:**
- Styles apply to the entire page
- Easier to maintain than inline styles

**Cons:**
- Not reusable across multiple pages
- Increases HTML file size

### 3. External CSS (Recommended)
Create a separate `.css` file and link it in your HTML.

**styles.css:**
```css
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 20px;
  background-color: #f5f5f5;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}
```

**index.html:**
```html
<!DOCTYPE html>
<html>
<head>
  <title>External CSS Example</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <div class="container">
    <h1>External CSS Example</h1>
    <p>This is the recommended approach for CSS!</p>
  </div>
</body>
</html>
```

**Pros:**
- Reusable across multiple pages
- Better organization
- Faster page load (cached by browser)
- Easier maintenance

**Cons:**
- Requires additional HTTP request (minor)

---

## 🎭 Basic Styling Properties

### Backgrounds

```css
.bg-example {
  /* Background color */
  background-color: #f0f0f0;
  
  /* Background image */
  background-image: url('pattern.jpg');
  
  /* Background repeat */
  background-repeat: no-repeat;
  
  /* Background position */
  background-position: center center;
  
  /* Background size */
  background-size: cover;
  
  /* Shorthand */
  background: #f0f0f0 url('pattern.jpg') no-repeat center center/cover;
}
```

### Borders

```css
.border-example {
  /* Border shorthand: width style color */
  border: 2px solid #007bff;
  
  /* Individual sides */
  border-top: 3px dashed red;
  border-right: 1px dotted green;
  border-bottom: 2px solid blue;
  border-left: 4px double purple;
  
  /* Border radius (rounded corners) */
  border-radius: 8px;
  border-radius: 50%; /* Makes a circle */
  
  /* Outline (different from border) */
  outline: 2px solid #333;
  outline-offset: 4px;
}
```

### Shadows

```css
.shadow-example {
  /* Box shadow: x-offset y-offset blur spread color */
  box-shadow: 2px 2px 4px rgba(0,0,0,0.2);
  
  /* Multiple shadows */
  box-shadow: 
    0 2px 4px rgba(0,0,0,0.1),
    0 4px 8px rgba(0,0,0,0.1);
  
  /* Text shadow */
  text-shadow: 1px 1px 2px rgba(0,0,0,0.3);
  
  /* Inset shadow (inner shadow) */
  box-shadow: inset 0 2px 4px rgba(0,0,0,0.2);
}
```

---

## 💡 Best Practices

### 1. Use External CSS
Always prefer external CSS files for better maintainability.

### 2. Follow Naming Conventions
Use meaningful, descriptive class names:
```css
/* Good */
.btn-primary, .card-container, .nav-item

/* Avoid */
.red-text, .big-font, .margin-10
```

### 3. Organize Your CSS
```css
/* Reset/Normalize */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

/* Base styles */
body {
  font-family: Arial, sans-serif;
  line-height: 1.6;
}

/* Layout components */
.container { ... }
.header { ... }

/* Components */
.btn { ... }
.card { ... }

/* Utility classes */
.text-center { ... }
.mt-20 { ... }
```

### 4. Use CSS Reset or Normalize
Consider using a CSS reset like Normalize.css to ensure consistent styling across browsers.

### 5. Mobile-First Approach
Design for mobile devices first, then scale up for larger screens.

---

## 🛠️ Practice Exercise

Create a styled webpage that demonstrates all the concepts learned:

1. **Create an HTML file** with various elements (headings, paragraphs, buttons, links)
2. **Create an external CSS file** with:
   - Different selector types (element, class, ID, attribute, pseudo-class)
   - Color variations using different color formats
   - Font styling with Google Fonts
   - Backgrounds, borders, and shadows
   - Hover effects and transitions

**Requirements:**
- Use external CSS (link a separate stylesheet)
- Include at least 5 different selector types
- Apply different color formats
- Use Google Fonts
- Add hover effects
- Include backgrounds, borders, and shadows

---

## ✅ Checklist

- [ ] Understand CSS syntax and rule structure
- [ ] Can use element, class, ID, attribute, and pseudo-class selectors
- [ ] Know how to apply colors using different formats (hex, RGB, HSL)
- [ ] Can style text with font properties
- [ ] Understand the three ways to add CSS (inline, internal, external)
- [ ] Can create backgrounds, borders, and shadows
- [ ] Know CSS best practices and organization
- [ ] Completed the practice exercise with all requirements

---

## 🚀 Next Up

Tomorrow we'll dive deeper into **CSS Layout & Positioning**, where you'll learn about the box model, flexbox, grid, and responsive design principles!
