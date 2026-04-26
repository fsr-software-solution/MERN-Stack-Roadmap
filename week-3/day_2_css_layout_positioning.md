# Day 2: CSS Layout & Positioning

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Master the CSS Box Model (margin, padding, border, content)
- Understand and use display properties effectively
- Position elements using different positioning schemes
- Create flexible layouts with Flexbox
- Build grid-based layouts with CSS Grid
- Implement responsive design with media queries
- Control element stacking with z-index

---

## 📦 The CSS Box Model

Every HTML element is essentially a rectangular box. Understanding the box model is fundamental to CSS layout.

### Box Model Components

```
┌─────────────── margin ───────────────┐
│  ┌─────────── border ────────────┐  │
│  │  ┌─── padding ────┐  │  │
│  │  │   content    │  │  │
│  │  │               │  │  │
│  │  │               │  │  │
│  │  └───────────────┘  │  │
│  └─────────────────────┘  │
└───────────────────────────┘
```

### Content Area
The actual content of the element (text, images, etc.)

```css
.content-box {
  width: 300px;
  height: 200px;
  padding: 20px;
  border: 2px solid #333;
  margin: 10px;
}
```

### Padding
Space between the content and the border.

```css
.padding-example {
  /* All sides */
  padding: 20px;
  
  /* Individual sides */
  padding-top: 10px;
  padding-right: 15px;
  padding-bottom: 10px;
  padding-left: 15px;
  
  /* Shorthand: top/bottom left/right */
  padding: 10px 15px;
  
  /* Shorthand: top right bottom left */
  padding: 5px 10px 15px 20px;
}
```

### Border
The border surrounding the padding.

```css
.border-example {
  border-width: 2px;
  border-style: solid;
  border-color: #007bff;
  
  /* Shorthand */
  border: 2px solid #007bff;
  
  /* Individual sides */
  border-top: 3px dashed red;
  border-right: 1px dotted blue;
}
```

### Margin
Space outside the border, creating separation between elements.

```css
.margin-example {
  /* All sides */
  margin: 20px;
  
  /* Individual sides */
  margin-top: 10px;
  margin-right: auto;
  margin-bottom: 10px;
  margin-left: auto;
  
  /* Center horizontally */
  margin: 0 auto;
  
  /* Shorthand variations */
  margin: 10px 20px;    /* top/bottom left/right */
  margin: 5px 10px 15px 20px; /* top right bottom left */
}
```

### Box Sizing
Control how the box model calculates total width and height.

```css
/* Default: content-box */
.default-box {
  box-sizing: content-box;
  width: 300px;
  padding: 20px;
  border: 2px solid #333;
  /* Total width = 300 + 40 + 4 = 344px */
}

/* Recommended: border-box */
.better-box {
  box-sizing: border-box;
  width: 300px;
  padding: 20px;
  border: 2px solid #333;
  /* Total width = 300px (padding and border included) */
}

/* Apply to all elements (best practice) */
* {
  box-sizing: border-box;
}
```

---

## 🎭 Display Properties

The `display` property determines how an element is displayed and how it interacts with other elements.

### Common Display Values

```css
/* Block-level elements */
.block-element {
  display: block;
  /* Takes full width available */
  /* Starts on new line */
  /* Can have width/height set */
}

/* Inline elements */
.inline-element {
  display: inline;
  /* Takes only necessary width */
  /* Flows with text */
  /* Cannot have width/height set */
  /* Vertical margins ignored */
}

/* Inline-block elements */
.inline-block-element {
  display: inline-block;
  /* Flows like inline but can have width/height */
  /* Respects top/bottom margins */
  /* Perfect for buttons, navigation items */
}

/* Hide element completely */
.hidden {
  display: none;
  /* Element removed from document flow */
  /* Takes up no space */
}

/* Modern display values */
.flex-container {
  display: flex;
}

.grid-container {
  display: grid;
}
```

### Practical Examples

```css
/* Navigation with inline-block */
.nav-item {
  display: inline-block;
  padding: 10px 15px;
  margin-right: 5px;
  background-color: #007bff;
  color: white;
  text-decoration: none;
}

/* Card layout */
.card {
  display: inline-block;
  width: 300px;
  margin: 10px;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 8px;
}
```

---

## 📍 CSS Positioning

Positioning allows you to control the exact placement of elements on the page.

### Position Values

#### 1. Static (Default)
```css
.static-position {
  position: static;
  /* Normal document flow */
  /* top, right, bottom, left have no effect */
}
```

#### 2. Relative
```css
.relative-position {
  position: relative;
  top: 10px;    /* Move down 10px from original position */
  left: 20px;   /* Move right 20px from original position */
  /* Element remains in document flow */
  /* Space reserved for original position */
}
```

#### 3. Absolute
```css
.absolute-position {
  position: absolute;
  top: 50px;
  right: 20px;
  /* Removed from document flow */
  /* Positioned relative to nearest positioned ancestor */
  /* If no positioned ancestor, relative to body */
}
```

#### 4. Fixed
```css
.fixed-position {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  /* Removed from document flow */
  /* Positioned relative to viewport */
  /* Stays in place when scrolling */
  /* Perfect for headers, footers, modals */
}
```

#### 5. Sticky
```css
.sticky-position {
  position: sticky;
  top: 0;
  /* Behaves like relative until scroll position */
  /* Then becomes fixed */
  /* Great for table headers, navigation */
}
```

### Positioning Context

```css
/* Parent container */
.container {
  position: relative; /* Creates positioning context */
  width: 500px;
  height: 300px;
  margin: 50px auto;
  border: 2px solid #333;
}

/* Absolutely positioned child */
.child {
  position: absolute;
  top: 20px;
  right: 20px;
  /* Positioned relative to .container */
}
```

---

## 🔄 Flexbox Fundamentals

Flexbox is a one-dimensional layout method for arranging items in rows or columns.

### Flex Container Properties

```css
.flex-container {
  display: flex;
  
  /* Direction: row (default) or column */
  flex-direction: row;        /* row | row-reverse | column | column-reverse */
  
  /* Wrapping: nowrap (default) or wrap */
  flex-wrap: wrap;            /* nowrap | wrap | wrap-reverse */
  
  /* Shorthand for direction + wrap */
  flex-flow: row wrap;
  
  /* Main axis alignment */
  justify-content: center;    /* flex-start | flex-end | center | space-between | space-around | space-evenly */
  
  /* Cross axis alignment */
  align-items: center;        /* flex-start | flex-end | center | stretch | baseline */
  
  /* Multi-line alignment */
  align-content: center;      /* flex-start | flex-end | center | stretch | space-between | space-around */
  
  /* Gap between items */
  gap: 20px;                  /* row-gap column-gap */
}
```

### Flex Item Properties

```css
.flex-item {
  /* Order: default 0 */
  order: 1;                   /* Change visual order */
  
  /* Flex grow: how much to grow */
  flex-grow: 1;               /* 0 = don't grow, 1 = grow equally */
  
  /* Flex shrink: how much to shrink */
  flex-shrink: 1;             /* 0 = don't shrink, 1 = shrink equally */
  
  /* Flex basis: initial size */
  flex-basis: auto;           /* auto | width value */
  
  /* Shorthand for grow + shrink + basis */
  flex: 1 1 auto;             /* grow shrink basis */
  
  /* Individual alignment */
  align-self: flex-start;     /* Override container's align-items */
}
```

### Common Flexbox Patterns

```css
/* Horizontal navigation */
.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* Vertical centering */
.center-vertical {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100vh;
}

/* Card grid */
.card-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.card-grid .card {
  flex: 1 1 300px; /* Grow, shrink, basis */
}

/* Holy Grail Layout */
.holy-grail {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.holy-grail header,
.holy-grail footer {
  flex: 0 0 auto;
}

.holy-grail main {
  flex: 1 1 auto;
  display: flex;
}

.holy-grail nav,
.holy-grail aside {
  flex: 0 0 200px;
}

.holy-grail article {
  flex: 1 1 auto;
}
```

---

## 🏗️ CSS Grid Basics

CSS Grid is a two-dimensional layout system for creating complex grid-based layouts.

### Grid Container Properties

```css
.grid-container {
  display: grid;
  
  /* Define columns */
  grid-template-columns: 1fr 2fr 1fr;  /* Fractional units */
  grid-template-columns: repeat(3, 1fr); /* Repeat 3 times */
  grid-template-columns: 200px 1fr 100px; /* Mixed units */
  grid-template-columns: auto 1fr auto; /* Auto sizing */
  
  /* Define rows */
  grid-template-rows: 100px 1fr 50px;
  grid-template-rows: repeat(2, minmax(100px, auto));
  
  /* Define areas */
  grid-template-areas:
    "header header header"
    "sidebar main aside"
    "footer footer footer";
  
  /* Gap between grid items */
  gap: 20px;
  grid-gap: 20px; /* Older syntax */
  
  /* Alignment */
  justify-items: center;      /* Horizontal alignment of items */
  align-items: center;        /* Vertical alignment of items */
  justify-content: center;    /* Horizontal alignment of grid */
  align-content: center;      /* Vertical alignment of grid */
}
```

### Grid Item Properties

```css
.grid-item {
  /* Column placement */
  grid-column: 1 / 3;         /* From line 1 to line 3 */
  grid-column: span 2;        /* Span 2 columns */
  
  /* Row placement */
  grid-row: 1 / 3;            /* From line 1 to line 3 */
  grid-row: span 2;           /* Span 2 rows */
  
  /* Area placement */
  grid-area: header;          /* Named area */
  
  /* Justification */
  justify-self: center;       /* Horizontal alignment */
  align-self: center;         /* Vertical alignment */
}
```

### Common Grid Patterns

```css
/* 12-column grid system */
.grid-12 {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: 20px;
}

.col-6 { grid-column: span 6; }
.col-4 { grid-column: span 4; }
.col-3 { grid-column: span 3; }

/* Responsive grid */
.responsive-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 20px;
}

/* Magazine layout */
.magazine {
  display: grid;
  grid-template-columns: 2fr 1fr;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header header"
    "main sidebar"
    "footer footer";
  gap: 20px;
  min-height: 100vh;
}

.magazine header { grid-area: header; }
.magazine main { grid-area: main; }
.magazine sidebar { grid-area: sidebar; }
.magazine footer { grid-area: footer; }
```

---

## 📱 Media Queries and Responsive Design

Media queries allow you to apply different styles based on device characteristics.

### Media Query Syntax

```css
/* Basic media query */
@media (max-width: 768px) {
  /* Styles for screens 768px and smaller */
  body {
    font-size: 14px;
  }
}

/* Minimum width */
@media (min-width: 1200px) {
  /* Styles for screens 1200px and larger */
  .container {
    max-width: 1140px;
  }
}

/* Range between */
@media (min-width: 768px) and (max-width: 1024px) {
  /* Styles for tablets */
}

/* Device orientation */
@media (orientation: landscape) {
  /* Landscape orientation styles */
}

/* High DPI displays */
@media (-webkit-min-device-pixel-ratio: 2), (min-resolution: 192dpi) {
  /* Retina display styles */
}
```

### Common Breakpoints

```css
/* Mobile First Approach */

/* Base styles (mobile) */
.container {
  padding: 10px;
}

/* Tablets */
@media (min-width: 768px) {
  .container {
    padding: 20px;
    max-width: 750px;
    margin: 0 auto;
  }
}

/* Desktops */
@media (min-width: 1024px) {
  .container {
    max-width: 970px;
  }
}

/* Large desktops */
@media (min-width: 1200px) {
  .container {
    max-width: 1140px;
  }
}
```

### Responsive Layout Examples

```css
/* Responsive navigation */
.nav {
  display: flex;
  flex-direction: column;
}

@media (min-width: 768px) {
  .nav {
    flex-direction: row;
    justify-content: space-between;
  }
}

/* Responsive grid */
.card-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
}

@media (min-width: 768px) {
  .card-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .card-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

/* Responsive typography */
body {
  font-size: 16px;
  line-height: 1.5;
}

h1 {
  font-size: 2rem; /* 32px */
}

@media (min-width: 768px) {
  body {
    font-size: 18px;
  }
  
  h1 {
    font-size: 2.5rem; /* 40px */
  }
}

@media (min-width: 1200px) {
  body {
    font-size: 20px;
  }
  
  h1 {
    font-size: 3rem; /* 48px */
  }
}
```

---

## 🎯 Z-Index and Stacking Context

Z-index controls the vertical stacking order of positioned elements.

### Z-Index Basics

```css
.element-1 {
  position: absolute;
  top: 10px;
  left: 10px;
  z-index: 1;
}

.element-2 {
  position: absolute;
  top: 20px;
  left: 20px;
  z-index: 2;
  /* This element appears above element-1 */
}

.element-3 {
  position: absolute;
  top: 30px;
  left: 30px;
  z-index: 3;
  /* This element appears above both */
}
```

### Stacking Context Rules

```css
/* Creating a new stacking context */
.stack-context {
  position: relative;
  z-index: 1; /* Any non-auto z-index creates context */
  /* or */
  opacity: 0.9; /* Opacity < 1 creates context */
  /* or */
  transform: translateZ(0); /* Transform creates context */
}

/* Child elements are stacked within their context */
.parent {
  position: relative;
  z-index: 10;
}

.child {
  position: absolute;
  z-index: 1000;
  /* Still stacked below other elements at z-index 11+ */
}
```

---

## 🛠️ Practice Exercise

Create a responsive layout that demonstrates all positioning and layout concepts:

### Requirements:
1. **Box Model**: Create cards with proper padding, margins, and borders
2. **Display Properties**: Use inline-block for navigation items
3. **Positioning**: Create a fixed header and sticky sidebar
4. **Flexbox**: Build a responsive navigation and card layout
5. **CSS Grid**: Create a magazine-style layout
6. **Media Queries**: Make everything responsive across devices
7. **Z-Index**: Implement overlapping elements with proper stacking

### Layout Structure:
- Fixed header with navigation
- Main content area with grid layout
- Sticky sidebar
- Footer
- Responsive design for mobile, tablet, and desktop

---

## ✅ Checklist

- [ ] Understand the CSS Box Model (content, padding, border, margin)
- [ ] Can use box-sizing: border-box effectively
- [ ] Know different display values (block, inline, inline-block, none)
- [ ] Can position elements using static, relative, absolute, fixed, sticky
- [ ] Understand positioning context and parent-child relationships
- [ ] Can create flexible layouts with Flexbox
- [ ] Can build grid-based layouts with CSS Grid
- [ ] Can implement responsive design with media queries
- [ ] Understand z-index and stacking context
- [ ] Completed the responsive layout practice exercise

---

## 🚀 Next Up

Tomorrow we'll explore **Bootstrap Introduction & Grid**, where you'll learn how to use Bootstrap's powerful CSS framework to rapidly build responsive, professional-looking websites!
