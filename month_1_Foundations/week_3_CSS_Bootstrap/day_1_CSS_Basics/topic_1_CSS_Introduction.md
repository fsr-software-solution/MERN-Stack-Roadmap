# CSS Introduction

## What is CSS?

CSS (Cascading Style Sheets) is a stylesheet language used to describe the presentation of HTML documents. It controls layout, colors, fonts, spacing, and overall visual appearance.

## Why Use CSS?

- **Separation of concerns** - Content (HTML) separate from presentation (CSS)
- **Consistency** - Apply styles across multiple pages
- **Maintainability** - Change design in one place
- **Accessibility** - Improve readability and user experience
- **Responsive design** - Adapt to different screen sizes

## Three Ways to Add CSS

### 1. Inline CSS
Styles applied directly to HTML elements using the `style` attribute.

```html
<p style="color: red; font-size: 16px;">This is red text.</p>

<h1 style="text-align: center; color: blue;">Centered Blue Heading</h1>
```

**Pros:** Quick, specific
**Cons:** Not reusable, hard to maintain

### 2. Internal CSS
Styles defined in the `<style>` element within the `<head>` section.

```html
<!DOCTYPE html>
<html>
<head>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f0f0;
        }
        h1 {
            color: navy;
            text-align: center;
        }
        p {
            color: #333;
            line-height: 1.6;
        }
    </style>
</head>
<body>
    <h1>Welcome</h1>
    <p>This page uses internal CSS.</p>
</body>
</html>
```

**Pros:** Good for single pages
**Cons:** Not reusable across pages

### 3. External CSS (Recommended)
Styles defined in a separate `.css` file linked to HTML.

```html
<!-- HTML file -->
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <h1>Welcome</h1>
    <p>This page uses external CSS.</p>
</body>
</html>
```

```css
/* styles.css */
body {
    font-family: Arial, sans-serif;
    background-color: #f0f0f0;
    margin: 0;
    padding: 20px;
}

h1 {
    color: navy;
    text-align: center;
}

p {
    color: #333;
    line-height: 1.6;
}
```

**Pros:** Reusable, maintainable, separates content from design
**Cons:** Requires additional file

## CSS Syntax

```css
selector {
    property: value;
    property: value;
}
```

- **Selector** - HTML element to style
- **Property** - Aspect to change (color, font-size, etc.)
- **Value** - Setting for the property
- **Declaration** - Property + Value pair

### Example

```css
h1 {
    color: blue;
    font-size: 24px;
    text-align: center;
}

p {
    color: #333333;
    line-height: 1.5;
    margin-bottom: 16px;
}
```

## CSS Selectors

### Element Selector
Selects all elements of a given type.

```css
p {
    color: blue;
}

h1 {
    font-size: 2em;
}
```

### Class Selector
Selects elements with a specific class attribute (`.classname`).

```css
.highlight {
    background-color: yellow;
}

.btn {
    padding: 10px 20px;
    border-radius: 5px;
}
```

```html
<p class="highlight">This text has a yellow background.</p>
<button class="btn">Click Me</button>
```

### ID Selector
Selects a single element with a specific ID (`#idname`).

```css
#header {
    background-color: #333;
    color: white;
    padding: 20px;
}

#main-title {
    font-size: 36px;
    color: gold;
}
```

```html
<div id="header">
    <h1 id="main-title">My Website</h1>
</div>
```

### Universal Selector
Selects all elements (`*`).

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

## Common CSS Properties

### Text Properties

```css
p {
    color: #333333;           /* Text color */
    font-size: 16px;          /* Size of text */
    font-family: Arial, sans-serif; /* Font type */
    font-weight: bold;        /* Bold, normal, lighter */
    text-align: center;       /* left, right, center, justify */
    text-decoration: none;    /* underline, overline, line-through */
    line-height: 1.5;         /* Space between lines */
    letter-spacing: 1px;      /* Space between letters */
}
```

### Box Properties

```css
.box {
    width: 300px;             /* Width of element */
    height: 200px;            /* Height of element */
    margin: 20px;             /* Space outside border */
    padding: 15px;            /* Space inside border */
    border: 2px solid black;  /* Border style */
    border-radius: 10px;      /* Rounded corners */
}
```

### Background Properties

```css
.element {
    background-color: #f0f0f0;    /* Background color */
    background-image: url('image.jpg'); /* Background image */
    background-repeat: no-repeat; /* How image repeats */
    background-size: cover;       /* Size of background */
    background-position: center;  /* Position of background */
}
```

## Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSS Basics</title>
    <style>
        /* Reset */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        /* Body styles */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f4f4f4;
            padding: 20px;
        }

        /* Header */
        header {
            background-color: #35424a;
            color: #ffffff;
            padding: 20px;
            text-align: center;
            border-radius: 5px;
            margin-bottom: 20px;
        }

        header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
        }

        /* Navigation */
        nav {
            background-color: #e8491d;
            padding: 10px;
            border-radius: 5px;
            margin-bottom: 20px;
        }

        nav ul {
            list-style: none;
            text-align: center;
        }

        nav ul li {
            display: inline;
            margin: 0 15px;
        }

        nav ul li a {
            color: #ffffff;
            text-decoration: none;
            font-weight: bold;
        }

        nav ul li a:hover {
            color: #35424a;
        }

        /* Main content */
        main {
            background-color: #ffffff;
            padding: 20px;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        .highlight {
            background-color: #fff3cd;
            padding: 15px;
            border-left: 4px solid #ffc107;
            margin: 20px 0;
        }

        .btn {
            display: inline-block;
            background-color: #e8491d;
            color: #ffffff;
            padding: 10px 20px;
            text-decoration: none;
            border-radius: 5px;
            margin-top: 10px;
        }

        .btn:hover {
            background-color: #35424a;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 20px;
            margin-top: 20px;
            color: #666;
            font-size: 0.9em;
        }
    </style>
</head>
<body>
    <header>
        <h1>Welcome to CSS Basics</h1>
        <p>Learn how to style your web pages</p>
    </header>

    <nav>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <main>
        <h2>Introduction to CSS</h2>
        <p>CSS (Cascading Style Sheets) is used to style and layout web pages. It controls colors, fonts, spacing, and overall visual appearance.</p>

        <div class="highlight">
            <strong>Tip:</strong> Always use external CSS files for better organization and reusability!
        </div>

        <h3>Why Learn CSS?</h3>
        <p>CSS is essential for creating visually appealing websites. Without CSS, web pages would be plain and uninteresting.</p>

        <a href="#" class="btn">Learn More</a>
    </main>

    <footer>
        <p>&copy; 2024 CSS Basics Tutorial. All rights reserved.</p>
    </footer>
</body>
</html>
```

## Key Takeaways

- CSS styles HTML elements
- Three ways to add CSS: inline, internal, external
- External CSS is recommended for maintainability
- Selectors target elements to style
- Properties define what to change
- Values define how to change them
- Classes are reusable, IDs are unique