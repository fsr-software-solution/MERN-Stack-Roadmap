# Practice Exercise: Style Your HTML Page

## Objective

Apply CSS styling to the personal page you created in Week 2. This exercise will help you practice CSS selectors, colors, fonts, and the box model.

## Requirements

1. **Create an external CSS file** linked to your HTML
2. **Style text elements** - headings, paragraphs, links
3. **Apply colors** - background, text, links
4. **Add spacing** - margins and padding
5. **Style the layout** - center content, add borders

## Step-by-Step Instructions

### Step 1: Create CSS File

```bash
# In your project folder
touch styles.css
```

### Step 2: Link CSS to HTML

```html
<head>
    <link rel="stylesheet" href="styles.css">
</head>
```

### Step 3: Add Basic Styles

```css
/* Reset */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Body */
body {
    font-family: Arial, sans-serif;
    line-height: 1.6;
    color: #333;
    background-color: #f4f4f4;
    padding: 20px;
}

/* Header */
h1 {
    color: #2c3e50;
    text-align: center;
    margin-bottom: 20px;
}

h2 {
    color: #34495e;
    border-bottom: 2px solid #3498db;
    padding-bottom: 5px;
}

/* Paragraphs */
p {
    margin-bottom: 15px;
}

/* Links */
a {
    color: #3498db;
    text-decoration: none;
}

a:hover {
    text-decoration: underline;
}

/* Container */
.container {
    max-width: 800px;
    margin: 0 auto;
    background: white;
    padding: 30px;
    border-radius: 5px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}
```

## Checklist

- [ ] External CSS file created
- [ ] CSS linked to HTML
- [ ] Body has background color
- [ ] Headings styled with color
- [ ] Paragraphs have line-height
- [ ] Links have hover effect
- [ ] Container is centered
- [ ] Spacing applied with margin/padding

## Key Takeaways

- Use external CSS for maintainability
- Apply box-sizing: border-box globally
- Use classes for reusable styles
- Center containers with margin: 0 auto
- Add hover effects for interactivity