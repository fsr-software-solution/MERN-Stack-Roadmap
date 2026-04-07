# Lists

## What are HTML Lists?

Lists are used to group related items together. HTML supports three types of lists:
1. **Unordered lists** - Bulleted list
2. **Ordered lists** - Numbered list
3. **Description lists** - Terms with descriptions

## Unordered Lists (`<ul>`)

Used when the order of items doesn't matter. Each item is marked with a bullet point.

### Basic Syntax

```html
<ul>
    <li>First item</li>
    <li>Second item</li>
    <li>Third item</li>
</ul>
```

### Example

```html
<h3>Shopping List</h3>
<ul>
    <li>Milk</li>
    <li>Eggs</li>
    <li>Bread</li>
    <li>Butter</li>
    <li>Cheese</li>
</ul>
```

### Bullet Styles (via CSS)

```css
/* Default: disc (filled circle) */
ul { list-style-type: disc; }

/* Circle (hollow) */
ul { list-style-type: circle; }

/* Square */
ul { list-style-type: square; }

/* No bullet */
ul { list-style-type: none; }
```

## Ordered Lists (`<ol>`)

Used when the order of items matters. Items are numbered automatically.

### Basic Syntax

```html
<ol>
    <li>First step</li>
    <li>Second step</li>
    <li>Third step</li>
</ol>
```

### Example

```html
<h3>How to Make Tea</h3>
<ol>
    <li>Boil water in a kettle</li>
    <li>Place tea bag in a cup</li>
    <li>Pour hot water over tea bag</li>
    <li>Let it steep for 3-5 minutes</li>
    <li>Remove tea bag and add sugar if desired</li>
</ol>
```

### Numbering Styles (via CSS)

```css
/* Default: decimal (1, 2, 3...) */
ol { list-style-type: decimal; }

/* Lowercase letters (a, b, c...) */
ol { list-style-type: lower-alpha; }

/* Uppercase letters (A, B, C...) */
ol { list-style-type: upper-alpha; }

/* Lowercase roman (i, ii, iii...) */
ol { list-style-type: lower-roman; }

/* Uppercase roman (I, II, III...) */
ol { list-style-type: upper-roman; }
```

### Starting Number

```html
<!-- Start from number 5 -->
<ol start="5">
    <li>Fifth item</li>
    <li>Sixth item</li>
    <li>Seventh item</li>
</ol>
```

### Reversed Order

```html
<!-- Count down from 10 -->
<ol reversed start="10">
    <li>Ten</li>
    <li>Nine</li>
    <li>Eight</li>
</ol>
```

## Description Lists (`<dl>`)

Used to display terms with their descriptions, like a dictionary or glossary.

### Basic Syntax

```html
<dl>
    <dt>Term 1</dt>
    <dd>Description of term 1</dd>
    
    <dt>Term 2</dt>
    <dd>Description of term 2</dd>
</dl>
```

### Example

```html
<h3>Web Development Glossary</h3>
<dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language - the standard language for web pages</dd>
    
    <dt>CSS</dt>
    <dd>Cascading Style Sheets - used for styling web pages</dd>
    
    <dt>JavaScript</dt>
    <dd>Programming language for web interactivity</dd>
    
    <dt>React</dt>
    <dd>A JavaScript library for building user interfaces</dd>
</dl>
```

### Multiple Descriptions

```html
<dl>
    <dt>Frontend</dt>
    <dd>Client-side development</dd>
    <dd>User interface and experience</dd>
    <dd>HTML, CSS, JavaScript</dd>
    
    <dt>Backend</dt>
    <dd>Server-side development</dd>
    <dd>Database and API management</dd>
    <dd>Node.js, Python, Java</dd>
</dl>
```

## Nested Lists

Lists can be nested inside other lists to create hierarchical structures.

### Example

```html
<h3>Website Navigation</h3>
<ul>
    <li>Home</li>
    <li>About
        <ul>
            <li>Our Team</li>
            <li>Our Mission</li>
            <li>Our History</li>
        </ul>
    </li>
    <li>Services
        <ul>
            <li>Web Development</li>
            <li>Mobile Apps</li>
            <li>UI/UX Design</li>
        </ul>
    </li>
    <li>Contact</li>
</ul>
```

### Multi-Level Nested List

```html
<h3>Course Outline</h3>
<ol>
    <li>Introduction
        <ul>
            <li>What is Web Development?</li>
            <li>Tools and Setup</li>
        </ul>
    </li>
    <li>HTML Basics
        <ul>
            <li>Structure and Tags</li>
            <li>Forms and Input</li>
            <li>Semantic HTML</li>
        </ul>
    </li>
    <li>CSS
        <ul>
            <li>Selectors</li>
            <li>Layout</li>
            <li>Responsive Design</li>
        </ul>
    </li>
</ol>
```

## Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lists Example</title>
</head>
<body>
    <h1>HTML Lists Examples</h1>
    
    <hr>
    
    <!-- Unordered List -->
    <h2>Unordered List (Bulleted)</h2>
    <h3>My Favorite Fruits</h3>
    <ul>
        <li>Apples</li>
        <li>Bananas</li>
        <li>Oranges</li>
        <li>Grapes</li>
        <li>Mangoes</li>
    </ul>
    
    <hr>
    
    <!-- Ordered List -->
    <h2>Ordered List (Numbered)</h2>
    <h3>Top 5 Programming Languages (2024)</h3>
    <ol>
        <li>JavaScript</li>
        <li>Python</li>
        <li>TypeScript</li>
        <li>Java</li>
        <li>C#</li>
    </ol>
    
    <hr>
    
    <!-- Description List -->
    <h2>Description List</h2>
    <h3>MERN Stack Components</h3>
    <dl>
        <dt>MongoDB</dt>
        <dd>A NoSQL database that stores data in flexible, JSON-like documents</dd>
        
        <dt>Express.js</dt>
        <dd>A minimalist web framework for Node.js</dd>
        
        <dt>React</dt>
        <dd>A JavaScript library for building user interfaces</dd>
        
        <dt>Node.js</dt>
        <dd>A JavaScript runtime built on Chrome's V8 engine</dd>
    </dl>
    
    <hr>
    
    <!-- Nested List -->
    <h2>Nested List</h2>
    <h3>Project Structure</h3>
    <ul>
        <li>my-project/
            <ul>
                <li>node_modules/</li>
                <li>public/
                    <ul>
                        <li>index.html</li>
                        <li>favicon.ico</li>
                    </ul>
                </li>
                <li>src/
                    <ul>
                        <li>components/</li>
                        <li>pages/</li>
                        <li>App.js</li>
                        <li>index.js</li>
                    </ul>
                </li>
                <li>package.json</li>
                <li>README.md</li>
            </ul>
        </li>
    </ul>
    
    <hr>
    
    <!-- Mixed List -->
    <h2>Mixed List Example</h2>
    <h3>Weekly Tasks</h3>
    <ol>
        <li>Monday
            <ul>
                <li>Team meeting</li>
                <li>Code review</li>
                <li>Documentation</li>
            </ul>
        </li>
        <li>Tuesday
            <ul>
                <li>Sprint planning</li>
                <li>Feature development</li>
            </ul>
        </li>
        <li>Wednesday
            <ul>
                <li>Testing</li>
                <li>Bug fixes</li>
                <li>Client demo</li>
            </ul>
        </li>
    </ol>
    
</body>
</html>
```

## List Attributes

### `type` Attribute (HTML4 - Use CSS Instead)

```html
<!-- Deprecated but still works -->
<ul type="circle">
    <li>Item</li>
</ul>

<ol type="A">
    <li>Item</li>
</ol>
```

### `start` Attribute

```html
<ol start="10">
    <li>Tenth item</li>
    <li>Eleventh item</li>
</ol>
```

## Best Practices

1. **Use the right list type**
   - `<ul>` for items without order
   - `<ol>` for sequential items
   - `<dl>` for definitions

2. **Keep lists semantic**
   - Don't use lists just for layout
   - Use CSS for visual styling

3. **Limit nesting depth**
   - Too many levels become hard to read
   - Consider restructuring if more than 3 levels

4. **Use for accessibility**
   - Screen readers announce list structure
   - Helps users understand content organization

## Key Takeaways

- `<ul>` creates bulleted (unordered) lists
- `<ol>` creates numbered (ordered) lists
- `<dl>` creates description lists (terms and definitions)
- `<li>` defines list items
- `<dt>` defines terms, `<dd>` defines descriptions
- Lists can be nested for hierarchical structures
- Use CSS to style list appearance
- Choose the right list type for your content