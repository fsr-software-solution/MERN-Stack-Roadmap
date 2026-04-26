# Day 1: HTML Basics

## Introduction to HTML

HTML (HyperText Markup Language) is the foundation of web development. It's the standard markup language used to create web pages and describes the structure and content of a webpage.

### What is HTML?

- **HTML** stands for HyperText Markup Language
- It's the **skeleton** of every webpage
- HTML uses **tags** to define different elements
- It's **not** a programming language, but a **markup language**

### Why is HTML Important?

- **Structure**: Provides the basic structure of web pages
- **Accessibility**: Helps screen readers and assistive technologies understand content
- **SEO**: Search engines use HTML structure to understand and rank content
- **Foundation**: Required before learning CSS and JavaScript

---

## HTML Document Structure

Every HTML document follows a standard structure:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Web Page</title>
</head>
<body>
    <!-- Your content goes here -->
</body>
</html>
```

### Breaking Down the Structure

#### `<!DOCTYPE html>`
- Declares the document type
- Tells the browser this is an HTML5 document
- Must be the very first line in your HTML file

#### `<html>` Tag
- The root element of an HTML page
- Contains all other HTML elements
- `lang="en"` attribute specifies the language (important for accessibility)

#### `<head>` Section
- Contains meta-information about the document
- Content here is **not** displayed on the page
- Includes:
  - `<meta>` tags for character encoding and viewport
  - `<title>` for the browser tab title
  - Links to CSS files
  - Scripts and other metadata

#### `<body>` Section
- Contains the visible content of the webpage
- Everything you see on the page goes here
- Text, images, links, forms, etc.

---

## Essential HTML Tags

### Headings

HTML provides six levels of headings, from `<h1>` to `<h6>`:

```html
<h1>Main Heading (Most Important)</h1>
<h2>Subheading</h2>
<h3>Sub-subheading</h3>
<h4>Minor Heading</h4>
<h5>Smaller Heading</h5>
<h6>Smallest Heading</h6>
```

**Best Practices:**
- Use only **one `<h1>`** per page
- Don't skip heading levels (don't jump from `<h2>` to `<h4>`)
- Use headings hierarchically to structure content

### Paragraphs

The `<p>` tag defines a paragraph:

```html
<p>This is a paragraph of text. Browsers automatically add some space before and after paragraphs.</p>
<p>This is another paragraph. Each paragraph starts on a new line.</p>
```

### Text Formatting

HTML provides various tags for text formatting:

#### Bold and Strong
```html
<b>This text is bold (visual only)</b>
<strong>This text is strong (semantic importance)</strong>
```

#### Italic and Emphasis
```html
<i>This text is italic (visual only)</i>
<em>This text is emphasized (semantic importance)</em>
```

#### Underline
```html
<u>This text is underlined</u>
```

#### Other Text Formatting
```html
<mark>This text is highlighted</mark>
<small>This text is smaller</small>
<del>This text is deleted</del>
<ins>This text is inserted</ins>
<sub>Subscript</sub>
<sup>Superscript</sup>
```

### Line Breaks and Horizontal Rules

#### Line Breaks
The `<br>` tag creates a line break:

```html
<p>First line<br>Second line<br>Third line</p>
```

#### Horizontal Rules
The `<hr>` tag creates a horizontal line:

```html
<p>Content above the line</p>
<hr>
<p>Content below the line</p>
```

---

## HTML Attributes

Attributes provide additional information about HTML elements:

### Common Attributes

#### `id` Attribute
- Unique identifier for an element
- Used for CSS styling and JavaScript manipulation

```html
<p id="introduction">This paragraph has a unique ID</p>
```

#### `class` Attribute
- Specifies one or more class names for an element
- Used for CSS styling and JavaScript selection

```html
<p class="highlight important">This paragraph has multiple classes</p>
```

#### `style` Attribute
- Adds CSS styling directly to an element
- Generally not recommended (use external CSS instead)

```html
<p style="color: blue; font-size: 16px;">This paragraph has inline styles</p>
```

#### `title` Attribute
- Provides additional information that appears as a tooltip

```html
<p title="This is a tooltip">Hover over this text</p>
```

---

## HTML Comments

Comments are used to leave notes in your code and are ignored by browsers:

```html
<!-- This is a comment -->
<p>This is visible content</p>
<!-- 
    This is a multi-line comment
    that can span multiple lines
-->
```

**Why use comments?**
- Explain your code
- Temporarily disable code
- Leave reminders for yourself or other developers

---

## Creating Your First HTML Page

Let's create a complete HTML page with what we've learned:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Learning Journey</title>
</head>
<body>
    <h1>Welcome to My Web Development Journey</h1>
    
    <h2>About This Page</h2>
    <p>This is my first HTML page as I learn web development. I'm excited to build amazing things!</p>
    
    <h3>What I'm Learning</h3>
    <p>I'm currently learning <strong>HTML</strong>, which is the foundation of web development.</p>
    <p>HTML stands for <em>HyperText Markup Language</em> and it's used to structure web pages.</p>
    
    <hr>
    
    <h3>Key Concepts</h3>
    <p>Some important HTML concepts I've learned:</p>
    <p>• HTML provides the <mark>structure</mark> of web pages</p>
    <p>• HTML uses <u>tags</u> to define different elements</p>
    <p>• HTML is <strong>not</strong> a programming language</p>
    
    <h4>Next Steps</h4>
    <p>After mastering HTML basics, I'll move on to learning about links, images, and lists.</p>
    
    <!-- This page was created on my first day of learning HTML -->
</body>
</html>
```

---

## Best Practices for HTML

### 1. Use Semantic HTML
- Choose tags based on meaning, not appearance
- `<strong>` instead of `<b>` for important text
- `<em>` instead of `<i>` for emphasis

### 2. Keep Your Code Clean
- Use proper indentation
- Write comments when necessary
- Organize your code logically

### 3. Validate Your HTML
- Use proper closing tags
- Nest elements correctly
- Use the HTML5 doctype

### 4. Think About Accessibility
- Always include the `lang` attribute
- Use proper heading hierarchy
- Provide alternative text for images (we'll learn this tomorrow)

---

## Common Mistakes to Avoid

1. **Forgetting closing tags**: Always close your tags properly
2. **Improper nesting**: Tags must be properly nested inside each other
3. **Skipping heading levels**: Don't jump from `<h2>` to `<h4>`
4. **Using inline styles**: Prefer external CSS files
5. **Forgetting the DOCTYPE**: Always include `<!DOCTYPE html>`

---

## Practice Exercise

Create an HTML page about your favorite hobby. Include:
- A main title (`<h1>`)
- At least 2 subheadings (`<h2>`)
- Multiple paragraphs with different text formatting
- A horizontal rule to separate sections
- Proper comments explaining your code

---

## Daily Checklist

- [ ] I understand what HTML is and why it's important
- [ ] I can create a basic HTML document structure
- [ ] I know how to use headings (`<h1>` through `<h6>`)
- [ ] I can create and format paragraphs
- [ ] I understand the difference between `<b>`/`<strong>` and `<i>`/`<em>`
- [ ] I can add line breaks and horizontal rules
- [ ] I know how to use HTML attributes like `id`, `class`, and `title`
- [ ] I can write HTML comments
- [ ] I created my first complete HTML page
- [ ] I understand HTML best practices and common mistakes

---

## Tomorrow's Preview

Tomorrow we'll learn about:
- Creating links with `<a>` tags
- Adding images with `<img>` tags
- Creating ordered and unordered lists
- Using `<span>` and `<div>` for grouping content
- Creating basic tables

Get ready to make your pages more interactive and visually interesting!
