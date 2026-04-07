# Headings and Paragraphs

## Headings

Headings define the hierarchy and structure of your content. HTML provides six levels of headings, from `<h1>` (most important) to `<h6>` (least important).

### Heading Levels

```html
<h1>Main Heading - Most Important</h1>
<h2>Subheading</h2>
<h3>Section Heading</h3>
<h4>Subsection Heading</h4>
<h5>Minor Heading</h5>
<h6>Least Important Heading</h6>
```

### Visual Hierarchy

```
H1 - Largest, main title of the page
H2 - Major sections
H3 - Subsections within H2
H4 - Subsections within H3
H5 - Minor sections
H6 - Smallest, least important
```

### Best Practices for Headings

1. **Use one `<h1>` per page** - Usually the page title
2. **Follow hierarchical order** - Don't skip levels
3. **Be descriptive** - Headings should describe content
4. **Important for SEO** - Search engines use headings to understand content

### Example

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Blog</title>
</head>
<body>
    <h1>My Travel Blog</h1>
    
    <h2>Recent Posts</h2>
    
    <h3>Trip to Paris</h3>
    <p>Content about Paris...</p>
    
    <h3>Adventure in Tokyo</h3>
    <p>Content about Tokyo...</p>
    
    <h2>About Me</h2>
    <p>Information about the blogger...</p>
</body>
</html>
```

## Paragraphs

The `<p>` tag defines a paragraph of text. It's one of the most commonly used HTML elements.

### Basic Paragraph

```html
<p>This is a paragraph of text. It can contain multiple sentences and will be displayed as a block of text with space before and after.</p>

<p>This is another paragraph. Each paragraph starts on a new line.</p>
```

### Paragraph Formatting

```html
<p>This is a paragraph with <strong>bold text</strong> and <em>italic text</em>.</p>

<p>This paragraph has a <mark>highlighted</mark> section.</p>

<p>This text has a <del>deleted</del> section and an <ins>inserted</ins> section.</p>

<p>This is <sub>subscript</sub> and this is <sup>superscript</sup>.</p>
```

### Text Formatting Elements

| Tag | Description | Example |
|-----|-------------|---------|
| `<strong>` | Important/bold text | `<strong>Critical</strong>` |
| `<em>` | Emphasized/italic text | `<em>emphasis</em>` |
| `<mark>` | Highlighted text | `<mark>highlight</mark>` |
| `<del>` | Deleted/strikethrough | `<del>removed</del>` |
| `<ins>` | Inserted/underlined | `<ins>added</ins>` |
| `<sub>` | Subscript | `H<sub>2</sub>O` |
| `<sup>` | Superscript | `E=mc<sup>2</sup>` |
| `<small>` | Smaller text | `<small>fine print</small>` |

## Line Breaks and Horizontal Rules

### Line Break (`<br>`)

Forces a line break without starting a new paragraph:

```html
<p>This is line 1.<br>
This is line 2.<br>
This is line 3.</p>
```

### Horizontal Rule (`<hr>`)

Creates a thematic break or horizontal line:

```html
<p>End of section.</p>
<hr>
<p>Start of new section.</p>
```

## Preformatted Text

The `<pre>` tag preserves whitespace and formatting:

```html
<pre>
    This text is
        preformatted.
    Spaces and line breaks
    are preserved.
</pre>
```

Useful for displaying code:

```html
<pre>
<code>
function greet(name) {
    console.log("Hello, " + name);
}
</code>
</pre>
```

## Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Headings and Paragraphs</title>
</head>
<body>
    <h1>Welcome to HTML Basics</h1>
    
    <p>This is an introduction to <strong>HTML headings</strong> and <strong>paragraphs</strong>.</p>
    
    <h2>What are Headings?</h2>
    <p>Headings define the structure of your content. There are <em>six levels</em> of headings in HTML.</p>
    
    <h3>Heading Levels</h3>
    <p>Use <code><h1></code> for the main title, <code><h2></code> for sections, and so on.</p>
    
    <hr>
    
    <h2>Paragraphs</h2>
    <p>Paragraphs contain your main content. They can include <mark>formatted text</mark> like <strong>bold</strong>, <em>italic</em>, and more.</p>
    
    <h3>Text Formatting</h3>
    <p>You can use <del>strikethrough</del> for deleted text and <ins>underline</ins> for inserted text.</p>
    
    <h2>Conclusion</h2>
    <p>Now you understand the basics of headings and paragraphs in HTML!</p>
</body>
</html>
```

## Accessibility Tips

1. **Use headings in order** - Screen readers rely on proper heading structure
2. **Don't use headings for styling** - Use CSS for visual appearance
3. **Keep paragraphs short** - Easier to read on screens
4. **Use semantic markup** - `<strong>` for importance, not just bold

## Key Takeaways

- Headings (`<h1>` to `<h6>`) create content hierarchy
- Use one `<h1>` per page for the main title
- Paragraphs (`<p>`) contain blocks of text
- Text formatting tags add emphasis and style
- `<br>` creates line breaks, `<hr>` creates horizontal lines
- `<pre>` preserves formatting for code display