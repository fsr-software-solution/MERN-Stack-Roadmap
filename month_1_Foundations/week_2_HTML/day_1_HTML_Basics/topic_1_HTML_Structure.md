# HTML Structure

## What is HTML?

HTML (HyperText Markup Language) is the standard language for creating web pages. It describes the structure of a web page using markup elements (tags).

## Basic HTML Document Structure

Every HTML document follows this basic structure:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Page Title</title>
</head>
<body>
    <!-- Content goes here -->
</body>
</html>
```

## Understanding Each Part

### `<!DOCTYPE html>`

- Declares the document type and HTML version
- Tells the browser to use HTML5
- Must be the first thing in your HTML file

### `<html>` Tag

- Root element of the HTML page
- Contains all other HTML elements
- Opening tag: `<html>`
- Closing tag: `</html>`

### `<head>` Tag

- Contains meta-information about the document
- Not displayed directly on the page
- Includes:
  - Page title
  - Character encoding
  - Stylesheets (CSS)
  - Scripts (JavaScript)
  - Meta tags for SEO

### `<title>` Tag

- Sets the title of the document
- Displayed in browser tab
- Used in bookmarks
- Important for SEO

### `<body>` Tag

- Contains all visible content
- Text, images, links, videos, etc.
- Everything users see on the page

## Complete HTML Template

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Web Page</title>
</head>
<body>
    <h1>Welcome to My Website</h1>
    <p>This is my first web page.</p>
</body>
</html>
```

## HTML Elements and Tags

### What are Tags?

Tags are keywords surrounded by angle brackets that define HTML elements.

```html
<tagname>Content goes here</tagname>
```

### Opening and Closing Tags

- **Opening tag:** `<p>` - Starts an element
- **Closing tag:** `</p>` - Ends an element (note the forward slash)
- **Content:** Text or other elements between tags

### Self-Closing Tags

Some elements don't have closing tags:

```html
<br>      <!-- Line break -->
<img>     <!-- Image -->
<input>   <!-- Input field -->
<hr>      <!-- Horizontal line -->
```

## HTML Attributes

Attributes provide additional information about elements:

```html
<a href="https://example.com">Visit Example</a>
<img src="image.jpg" alt="Description">
<input type="text" placeholder="Enter name">
```

### Common Attributes

| Attribute | Description | Example |
|-----------|-------------|---------|
| `id` | Unique identifier | `<div id="header">` |
| `class` | Class name for styling | `<div class="container">` |
| `src` | Source URL | `<img src="photo.jpg">` |
| `href` | Hyperlink reference | `<a href="page.html">` |
| `alt` | Alternative text | `<img alt="Logo">` |
| `style` | Inline CSS | `<p style="color:red">` |

## Nesting Elements

Elements can contain other elements:

```html
<div>
    <h1>Title</h1>
    <p>This is a <strong>paragraph</strong> with bold text.</p>
    <ul>
        <li>Item 1</li>
        <li>Item 2</li>
    </ul>
</div>
```

## HTML Comments

Comments are ignored by the browser but useful for developers:

```html
<!-- This is a comment -->
<p>This is visible</p>
<!-- 
  Multi-line
  comment
-->
```

## Best Practices

1. **Always use `<!DOCTYPE html>`** - Ensures proper rendering
2. **Close all tags** - Prevents rendering issues
3. **Use lowercase for tags** - HTML5 convention
4. **Indent properly** - Improves readability
5. **Use semantic tags** - Better for accessibility and SEO

## Key Takeaways

- HTML is the structure of web pages
- Every page needs `<!DOCTYPE>`, `<html>`, `<head>`, and `<body>`
- Tags come in pairs (opening and closing)
- Attributes provide extra information
- Elements can be nested inside each other
- Comments help document your code