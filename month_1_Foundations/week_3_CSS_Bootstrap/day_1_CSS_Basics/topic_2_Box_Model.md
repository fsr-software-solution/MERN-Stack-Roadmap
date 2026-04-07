# Box Model and Layout

## What is the Box Model?

Every HTML element is a rectangular box. The CSS Box Model describes how these boxes are constructed and how they interact with each other.

## Box Model Components

```
┌─────────────────────────────────────────────────────┐
│                     Margin                          │
│  ┌───────────────────────────────────────────────┐  │
│  │                   Border                       │  │
│  │  ┌─────────────────────────────────────────┐  │  │
│  │  │               Padding                    │  │  │
│  │  │  ┌───────────────────────────────────┐  │  │  │
│  │  │  │            Content                │  │  │  │
│  │  │  │          (text, image)            │  │  │  │
│  │  │  └───────────────────────────────────┘  │  │  │
│  │  └─────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

### 1. Content
The actual content of the box (text, images, etc.).

```css
.box {
    width: 300px;    /* Width of content area */
    height: 200px;   /* Height of content area */
}
```

### 2. Padding
Space between content and border (inside the element).

```css
.box {
    padding: 20px;                    /* All sides */
    padding: 10px 20px;               /* top/bottom right/left */
    padding: 10px 20px 15px;          /* top right/left bottom */
    padding: 10px 20px 15px 5px;      /* top right bottom left (clockwise) */
    
    padding-top: 10px;
    padding-right: 20px;
    padding-bottom: 15px;
    padding-left: 5px;
}
```

### 3. Border
Goes around the padding and content.

```css
.box {
    border-width: 2px;
    border-style: solid;    /* solid, dashed, dotted, none */
    border-color: #333;
    
    /* Shorthand */
    border: 2px solid #333;
    
    /* Individual sides */
    border-top: 1px solid red;
    border-bottom: 2px dashed blue;
    
    /* Rounded corners */
    border-radius: 10px;
    border-radius: 50%;     /* Circle */
}
```

### 4. Margin
Space outside the border (between elements).

```css
.box {
    margin: 20px;                   /* All sides */
    margin: 10px auto;              /* top/bottom left/right (centers horizontally) */
    margin: 10px auto 20px;         /* top left/right bottom */
    margin: 10px 20px 15px 5px;     /* top right bottom left */
    
    margin-top: 10px;
    margin-right: 20px;
    margin-bottom: 15px;
    margin-left: 5px;
}
```

## Box Sizing

### Content-Box (Default)
Width and height only include content.

```css
.box {
    box-sizing: content-box;  /* Default */
    width: 300px;
    padding: 20px;
    border: 5px solid;
    /* Total width = 300 + 40 (padding) + 10 (border) = 350px */
}
```

### Border-Box (Recommended)
Width and height include content, padding, and border.

```css
.box {
    box-sizing: border-box;
    width: 300px;
    padding: 20px;
    border: 5px solid;
    /* Total width = 300px (content shrinks to fit) */
}
```

```css
/* Best practice: Apply to all elements */
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}
```

## Display Property

Controls how elements are displayed and interact.

### Block
Takes full width, starts on new line.

```css
div, p, h1-h6, ul, ol, section, article {
    display: block;
}
```

### Inline
Takes only needed width, doesn't start on new line.

```css
span, a, strong, em, img {
    display: inline;
}
```

### Inline-Block
Like inline but accepts width/height.

```css
.button {
    display: inline-block;
    padding: 10px 20px;
}
```

### None
Element is removed from document flow.

```css
.hidden {
    display: none;
}
```

### Flex
Enables flexbox layout.

```css
.container {
    display: flex;
}
```

### Grid
Enables CSS Grid layout.

```css
.container {
    display: grid;
}
```

## Flexbox Basics

Flexbox is a one-dimensional layout method.

```css
.container {
    display: flex;
    flex-direction: row;          /* row, column, row-reverse */
    justify-content: center;      /* main axis alignment */
    align-items: center;          /* cross axis alignment */
    flex-wrap: wrap;              /* allow wrapping */
    gap: 20px;                    /* space between items */
}

.item {
    flex: 1;                      /* grow equally */
    flex-basis: 200px;            /* base width */
}
```

### Flexbox Properties

| Property | Description |
|----------|-------------|
| `justify-content` | Aligns items on main axis |
| `align-items` | Aligns items on cross axis |
| `flex-direction` | Direction of flex items |
| `flex-wrap` | Whether items wrap |
| `gap` | Space between items |

## CSS Grid Basics

Grid is a two-dimensional layout system.

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;  /* 3 equal columns */
    grid-template-rows: auto 200px;      /* 2 rows */
    gap: 20px;                           /* spacing */
}

.item {
    grid-column: 1 / 3;                  /* span columns 1-3 */
    grid-row: 1 / 2;                     /* span row 1-2 */
}
```

## Position Property

Controls how elements are positioned.

### Static (Default)
Normal document flow.

```css
.element {
    position: static;  /* Default */
}
```

### Relative
Positioned relative to its normal position.

```css
.element {
    position: relative;
    top: 10px;
    left: 20px;
}
```

### Absolute
Positioned relative to nearest positioned ancestor.

```css
.element {
    position: absolute;
    top: 0;
    right: 0;
}
```

### Fixed
Positioned relative to viewport (stays on scroll).

```css
.element {
    position: fixed;
    bottom: 0;
    right: 0;
}
```

### Sticky
Toggles between relative and fixed based on scroll.

```css
.element {
    position: sticky;
    top: 0;
}
```

## Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Box Model and Layout</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            padding: 20px;
            background-color: #f4f4f4;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        /* Flexbox Navigation */
        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background-color: #333;
            color: white;
            padding: 15px 20px;
            border-radius: 5px;
            margin-bottom: 20px;
        }

        .navbar .logo {
            font-size: 1.5em;
            font-weight: bold;
        }

        .navbar ul {
            display: flex;
            list-style: none;
            gap: 20px;
        }

        .navbar a {
            color: white;
            text-decoration: none;
            padding: 5px 10px;
        }

        .navbar a:hover {
            background-color: #555;
            border-radius: 3px;
        }

        /* Grid Layout */
        .grid-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-bottom: 20px;
        }

        .card {
            background: white;
            padding: 20px;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        .card h3 {
            margin-bottom: 10px;
            color: #333;
        }

        /* Box Model Demo */
        .box-demo {
            background: #e8491d;
            color: white;
            padding: 30px;
            margin: 20px 0;
            border: 5px solid #333;
            border-radius: 10px;
        }

        .box-demo .content {
            background: #35424a;
            padding: 20px;
            border-radius: 5px;
        }

        /* Position Demo */
        .position-demo {
            position: relative;
            height: 300px;
            background: #ddd;
            margin: 20px 0;
        }

        .absolute-box {
            position: absolute;
            bottom: 10px;
            right: 10px;
            background: #e8491d;
            color: white;
            padding: 10px 20px;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .navbar {
                flex-direction: column;
                gap: 10px;
            }

            .navbar ul {
                flex-direction: column;
                gap: 5px;
            }

            .grid-container {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Flexbox Navigation -->
        <nav class="navbar">
            <div class="logo">BoxModel</div>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>

        <!-- Grid Layout -->
        <div class="grid-container">
            <div class="card">
                <h3>Box Model</h3>
                <p>Every element is a box with content, padding, border, and margin.</p>
            </div>
            <div class="card">
                <h3>Flexbox</h3>
                <p>One-dimensional layout for rows or columns.</p>
            </div>
            <div class="card">
                <h3>CSS Grid</h3>
                <p>Two-dimensional layout system for complex layouts.</p>
            </div>
        </div>

        <!-- Box Model Demo -->
        <div class="box-demo">
            <h2>Box Model Demonstration</h2>
            <p>This orange area represents the margin.</p>
            <div class="content">
                <p>This blue area represents the content with padding inside the border.</p>
            </div>
        </div>

        <!-- Position Demo -->
        <div class="position-demo">
            <p>Parent element with position: relative</p>
            <div class="absolute-box">
                Absolute Positioned Box
            </div>
        </div>
    </div>
</body>
</html>
```

## Key Takeaways

- Every element is a box with content, padding, border, and margin
- Use `box-sizing: border-box` for predictable sizing
- `display: flex` for one-dimensional layouts
- `display: grid` for two-dimensional layouts
- Position property controls element placement
- Use margin for space between elements
- Use padding for space inside elements