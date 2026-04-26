# Day 3: Bootstrap Introduction & Grid

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Install and set up Bootstrap in your projects
- Understand Bootstrap's utility class system
- Work with responsive breakpoints and containers
- Master Bootstrap's powerful grid system
- Use Flexbox utilities for layout
- Implement responsive design with Bootstrap classes
- Understand and use basic Bootstrap components

---

## 🚀 What is Bootstrap?

**Bootstrap** is the world's most popular front-end framework for building responsive, mobile-first websites. It provides:

- **Pre-built CSS classes** for rapid development
- **Responsive grid system** for flexible layouts
- **Reusable components** (buttons, cards, modals, etc.)
- **Utility classes** for common styling needs
- **JavaScript plugins** for interactive components
- **Cross-browser compatibility**

### Why Use Bootstrap?

✅ **Speed**: Develop websites faster with pre-built classes  
✅ **Responsive**: Mobile-first design out of the box  
✅ **Consistent**: Professional, consistent design patterns  
✅ **Customizable**: Easy to customize and extend  
✅ **Community**: Large community and extensive documentation  

---

## 📦 Bootstrap Installation

### Method 1: CDN (Quickest Start)
Add these links to your HTML `<head>` section:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bootstrap Example</title>
    
    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    
    <!-- Bootstrap Bundle JS (includes Popper) -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</head>
<body>
    <!-- Your content here -->
</body>
</html>
```

### Method 2: Download (Offline Development)
1. Download Bootstrap from [getbootstrap.com](https://getbootstrap.com/)
2. Extract and include the files in your project

```html
<link href="css/bootstrap.min.css" rel="stylesheet">
<script src="js/bootstrap.bundle.min.js"></script>
```

### Method 3: Package Manager (Advanced)
```bash
# npm
npm install bootstrap

# yarn
yarn add bootstrap
```

---

## 🎨 Bootstrap Utility Classes

Bootstrap's utility classes are single-purpose classes that do one job well. They're the building blocks of Bootstrap.

### Color Utilities

```html
<!-- Text colors -->
<p class="text-primary">Primary text</p>
<p class="text-secondary">Secondary text</p>
<p class="text-success">Success text</p>
<p class="text-danger">Danger text</p>
<p class="text-warning">Warning text</p>
<p class="text-info">Info text</p>
<p class="text-light bg-dark">Light text on dark</p>
<p class="text-dark">Dark text</p>
<p class="text-muted">Muted text</p>

<!-- Background colors -->
<div class="bg-primary text-white p-3">Primary background</div>
<div class="bg-secondary text-white p-3">Secondary background</div>
<div class="bg-success text-white p-3">Success background</div>
<div class="bg-danger text-white p-3">Danger background</div>
<div class="bg-warning text-dark p-3">Warning background</div>
<div class="bg-info text-white p-3">Info background</div>
<div class="bg-light text-dark p-3">Light background</div>
<div class="bg-dark text-white p-3">Dark background</div>
```

### Spacing Utilities

Bootstrap uses a 6-point spacing scale (0-5) where 1 unit = 0.25rem (4px by default).

```html
<!-- Margin utilities -->
<div class="m-0">No margin</div>
<div class="m-1">Margin 1 (0.25rem)</div>
<div class="m-2">Margin 2 (0.5rem)</div>
<div class="m-3">Margin 3 (1rem)</div>
<div class="m-4">Margin 4 (1.5rem)</div>
<div class="m-5">Margin 5 (3rem)</div>
<div class="m-auto">Auto margin (centers horizontally)</div>

<!-- Direction-specific margins -->
<div class="mt-3">Margin top</div>
<div class="mb-3">Margin bottom</div>
<div class="ms-3">Margin start (left)</div>
<div class="me-3">Margin end (right)</div>
<div class="mx-3">Margin horizontal (left & right)</div>
<div class="my-3">Margin vertical (top & bottom)</div>

<!-- Padding utilities (same pattern as margin) -->
<div class="p-3">Padding all sides</div>
<div class="pt-3">Padding top</div>
<div class="pb-3">Padding bottom</div>
<div class="ps-3">Padding start (left)</div>
<div class="pe-3">Padding end (right)</div>
<div class="px-3">Padding horizontal</div>
<div class="py-3">Padding vertical</div>
```

### Typography Utilities

```html
<!-- Font sizes -->
<h1 class="h1">Heading 1</h1>
<p class="fs-1">Font size 1</p>
<p class="fs-2">Font size 2</p>
<p class="fs-3">Font size 3</p>
<p class="fs-4">Font size 4</p>
<p class="fs-5">Font size 5</p>
<p class="fs-6">Font size 6</p>

<!-- Font weights -->
<p class="fw-bold">Bold text</p>
<p class="fw-bolder">Bolder text</p>
<p class="fw-normal">Normal text</p>
<p class="fw-light">Light text</p>
<p class="fw-lighter">Lighter text</p>

<!-- Text alignment -->
<p class="text-start">Left aligned text</p>
<p class="text-center">Center aligned text</p>
<p class="text-end">Right aligned text</p>

<!-- Text transformation -->
<p class="text-lowercase">lowercase text</p>
<p class="text-uppercase">UPPERCASE TEXT</p>
<p class="text-capitalize">Capitalized text</p>

<!-- Text decoration -->
<p class="text-decoration-none">No underline</p>
<p class="text-decoration-underline">Underlined text</p>
<p class="text-decoration-line-through">Line through text</p>
```

### Display Utilities

```html
<!-- Display properties -->
<div class="d-block">Block element</div>
<div class="d-inline">Inline element</div>
<div class="d-inline-block">Inline-block element</div>
<div class="d-none">Hidden element</div>

<!-- Responsive display -->
<div class="d-none d-md-block">Hidden on mobile, visible on medium+</div>
<div class="d-block d-md-none">Visible on mobile, hidden on medium+</div>
```

---

## 📱 Responsive Breakpoints and Containers

Bootstrap uses mobile-first responsive breakpoints to create fluid layouts.

### Breakpoint System

| Breakpoint | Class infix | Dimensions | Target devices |
|------------|-------------|------------|----------------|
| X-Small | None | <576px | Portrait phones |
| Small | `sm` | ≥576px | Landscape phones |
| Medium | `md` | ≥768px | Tablets |
| Large | `lg` | ≥992px | Desktops |
| Extra Large | `xl` | ≥1200px | Large desktops |
| Extra Extra Large | `xxl` | ≥1400px | Extra large desktops |

### Containers

Containers provide a responsive, fixed-width container for your content.

```html
<!-- Default container (responsive) -->
<div class="container">
  <!-- Content here -->
</div>

<!-- Fluid container (100% width) -->
<div class="container-fluid">
  <!-- Content here -->
</div>

<!-- Responsive containers -->
<div class="container-sm">100% wide until small breakpoint</div>
<div class="container-md">100% wide until medium breakpoint</div>
<div class="container-lg">100% wide until large breakpoint</div>
<div class="container-xl">100% wide until extra large breakpoint</div>
<div class="container-xxl">100% wide until extra extra large breakpoint</div>
```

### Container Examples

```html
<!-- Basic responsive container -->
<div class="container bg-light p-4 my-4">
  <h2>Responsive Container</h2>
  <p>This container changes width based on viewport size:</p>
  <ul>
    <li>100% width on mobile (<576px)</li>
    <li>540px on small devices (≥576px)</li>
    <li>720px on medium devices (≥768px)</li>
    <li>960px on large devices (≥992px)</li>
    <li>1140px on extra large devices (≥1200px)</li>
    <li>1320px on extra extra large devices (≥1400px)</li>
  </ul>
</div>

<!-- Fluid container for full-width layouts -->
<div class="container-fluid bg-dark text-white p-4">
  <h2>Fluid Container</h2>
  <p>This container is always 100% width, perfect for full-width sections.</p>
</div>
```

---

## 🏗️ Bootstrap Grid System

The Bootstrap grid system uses a series of containers, rows, and columns to layout and align content.

### Grid Basics

```html
<div class="container">
  <div class="row">
    <div class="col">
      Column 1
    </div>
    <div class="col">
      Column 2
    </div>
    <div class="col">
      Column 3
    </div>
  </div>
</div>
```

### Key Concepts

1. **Rows** are wrappers for columns
2. **Columns** must be immediate children of rows
3. **Content** should be placed within columns
4. **Padding** (gutters) create space between columns
5. **12-column system** - columns add up to 12

### Column Examples

```html
<!-- Equal width columns -->
<div class="row">
  <div class="col">Column 1</div>
  <div class="col">Column 2</div>
  <div class="col">Column 3</div>
</div>

<!-- Specific column widths -->
<div class="row">
  <div class="col-4">Column 4/12</div>
  <div class="col-8">Column 8/12</div>
</div>

<!-- Mixed widths -->
<div class="row">
  <div class="col-2">2</div>
  <div class="col-6">6</div>
  <div class="col-4">4</div>
</div>

<!-- Auto-width columns -->
<div class="row">
  <div class="col">Auto width</div>
  <div class="col-6">Fixed width 6</div>
  <div class="col">Auto width</div>
</div>
```

### Responsive Grid

```html
<!-- Stack on mobile, side-by-side on larger screens -->
<div class="row">
  <div class="col-12 col-md-6 col-lg-4">
    Mobile: 12 columns<br>
    Tablet: 6 columns<br>
    Desktop: 4 columns
  </div>
  <div class="col-12 col-md-6 col-lg-4">
    Mobile: 12 columns<br>
    Tablet: 6 columns<br>
    Desktop: 4 columns
  </div>
  <div class="col-12 col-md-12 col-lg-4">
    Mobile: 12 columns<br>
    Tablet: 12 columns<br>
    Desktop: 4 columns
  </div>
</div>

<!-- More complex responsive layout -->
<div class="row">
  <div class="col-12 col-lg-8">
    Main content (8 columns on desktop)
  </div>
  <div class="col-6 col-md-3 col-lg-2">
    Sidebar 1 (2 columns on desktop)
  </div>
  <div class="col-6 col-md-3 col-lg-2">
    Sidebar 2 (2 columns on desktop)
  </div>
</div>
```

### Row Columns

Quick way to create equal-width columns that wrap automatically.

```html
<!-- 2 columns per row -->
<div class="row row-cols-2">
  <div class="col">Column</div>
  <div class="col">Column</div>
  <div class="col">Column</div>
  <div class="col">Column</div>
</div>

<!-- Responsive row columns -->
<div class="row row-cols-1 row-cols-sm-2 row-cols-md-3 row-cols-lg-4">
  <div class="col">Column</div>
  <div class="col">Column</div>
  <div class="col">Column</div>
  <div class="col">Column</div>
  <div class="col">Column</div>
  <div class="col">Column</div>
</div>
```

### Offsets and Alignment

```html
<!-- Offset columns -->
<div class="row">
  <div class="col-4">Column 1</div>
  <div class="col-4 offset-4">Column 2 (offset by 4)</div>
</div>

<!-- Horizontal alignment -->
<div class="row justify-content-start">
  <div class="col-4">Left aligned</div>
</div>

<div class="row justify-content-center">
  <div class="col-4">Center aligned</div>
</div>

<div class="row justify-content-end">
  <div class="col-4">Right aligned</div>
</div>

<div class="row justify-content-between">
  <div class="col-4">Left</div>
  <div class="col-4">Right</div>
</div>

<!-- Vertical alignment -->
<div class="row align-items-start" style="height: 200px;">
  <div class="col">Top aligned</div>
  <div class="col">Top aligned</div>
</div>

<div class="row align-items-center" style="height: 200px;">
  <div class="col">Center aligned</div>
  <div class="col">Center aligned</div>
</div>

<div class="row align-items-end" style="height: 200px;">
  <div class="col">Bottom aligned</div>
  <div class="col">Bottom aligned</div>
</div>
```

---

## 🔄 Flexbox Utilities

Bootstrap provides extensive Flexbox utilities for creating flexible layouts.

### Flex Container Utilities

```html
<!-- Enable flexbox -->
<div class="d-flex">
  <div>Flex item 1</div>
  <div>Flex item 2</div>
  <div>Flex item 3</div>
</div>

<!-- Direction -->
<div class="d-flex flex-row">
  <div>Row direction (default)</div>
</div>

<div class="d-flex flex-row-reverse">
  <div>Row reverse</div>
</div>

<div class="d-flex flex-column">
  <div>Column direction</div>
</div>

<div class="d-flex flex-column-reverse">
  <div>Column reverse</div>
</div>

<!-- Wrap -->
<div class="d-flex flex-wrap">
  <div>Wrapping flex items</div>
</div>

<div class="d-flex flex-nowrap">
  <div>No wrapping</div>
</div>
```

### Justify Content (Main Axis)

```html
<!-- Horizontal alignment for row direction -->
<div class="d-flex justify-content-start">
  <div>Start</div>
</div>

<div class="d-flex justify-content-end">
  <div>End</div>
</div>

<div class="d-flex justify-content-center">
  <div>Center</div>
</div>

<div class="d-flex justify-content-between">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>

<div class="d-flex justify-content-around">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>

<div class="d-flex justify-content-evenly">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>
```

### Align Items (Cross Axis)

```html
<!-- Vertical alignment for row direction -->
<div class="d-flex align-items-start" style="height: 100px;">
  <div>Start</div>
</div>

<div class="d-flex align-items-end" style="height: 100px;">
  <div>End</div>
</div>

<div class="d-flex align-items-center" style="height: 100px;">
  <div>Center</div>
</div>

<div class="d-flex align-items-baseline" style="height: 100px;">
  <div>Baseline</div>
</div>

<div class="d-flex align-items-stretch" style="height: 100px;">
  <div>Stretch</div>
</div>
```

### Flex Item Utilities

```html
<!-- Flex grow and shrink -->
<div class="d-flex">
  <div class="flex-grow-1">This will grow</div>
  <div>Fixed</div>
  <div>Fixed</div>
</div>

<div class="d-flex">
  <div class="flex-shrink-0">This won't shrink</div>
  <div class="flex-grow-1">This will grow and shrink</div>
</div>

<!-- Align self -->
<div class="d-flex" style="height: 100px;">
  <div class="align-self-start">Start</div>
  <div class="align-self-center">Center</div>
  <div class="align-self-end">End</div>
</div>

<!-- Fill available space -->
<div class="d-flex">
  <div class="flex-fill">Fill 1</div>
  <div class="flex-fill">Fill 2</div>
  <div class="flex-fill">Fill 3</div>
</div>
```

---

## 📐 Responsive Design with Bootstrap

Bootstrap makes responsive design easy with breakpoint-specific classes.

### Responsive Utilities

```html
<!-- Responsive display -->
<div class="d-none d-sm-block d-md-none d-lg-block">
  Visible only on small and large screens
</div>

<!-- Responsive flexbox -->
<div class="d-flex flex-column flex-md-row">
  <div>Column on mobile, row on desktop</div>
</div>

<!-- Responsive text alignment -->
<p class="text-center text-md-start text-lg-end">
  Center on mobile, left on tablet, right on desktop
</p>

<!-- Responsive spacing -->
<div class="mt-3 mt-sm-4 mt-md-5">
  Different margins on different screen sizes
</div>
```

### Common Responsive Patterns

```html
<!-- Responsive navigation -->
<nav class="navbar navbar-expand-lg navbar-light bg-light">
  <div class="container">
    <a class="navbar-brand" href="#">Logo</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarNav">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item">
          <a class="nav-link" href="#">Home</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="#">About</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="#">Contact</a>
        </li>
      </ul>
    </div>
  </div>
</nav>

<!-- Responsive card grid -->
<div class="container">
  <div class="row g-4">
    <div class="col-12 col-sm-6 col-lg-4 col-xl-3">
      <div class="card h-100">
        <div class="card-body">
          <h5 class="card-title">Card 1</h5>
          <p class="card-text">Responsive card content</p>
        </div>
      </div>
    </div>
    <div class="col-12 col-sm-6 col-lg-4 col-xl-3">
      <div class="card h-100">
        <div class="card-body">
          <h5 class="card-title">Card 2</h5>
          <p class="card-text">Responsive card content</p>
        </div>
      </div>
    </div>
    <!-- More cards... -->
  </div>
</div>
```

---

## 🧩 Basic Bootstrap Components

Bootstrap comes with many pre-built components. Here are some essentials:

### Buttons

```html
<!-- Button styles -->
<button type="button" class="btn btn-primary">Primary</button>
<button type="button" class="btn btn-secondary">Secondary</button>
<button type="button" class="btn btn-success">Success</button>
<button type="button" class="btn btn-danger">Danger</button>
<button type="button" class="btn btn-warning">Warning</button>
<button type="button" class="btn btn-info">Info</button>
<button type="button" class="btn btn-light">Light</button>
<button type="button" class="btn btn-dark">Dark</button>

<!-- Button sizes -->
<button type="button" class="btn btn-primary btn-lg">Large button</button>
<button type="button" class="btn btn-primary">Default button</button>
<button type="button" class="btn btn-primary btn-sm">Small button</button>

<!-- Outline buttons -->
<button type="button" class="btn btn-outline-primary">Primary outline</button>
<button type="button" class="btn btn-outline-success">Success outline</button>
```

### Alerts

```html
<div class="alert alert-primary" role="alert">
  A simple primary alert—check it out!
</div>

<div class="alert alert-success" role="alert">
  A simple success alert—check it out!
</div>

<div class="alert alert-danger" role="alert">
  A simple danger alert—check it out!
</div>

<div class="alert alert-warning alert-dismissible fade show" role="alert">
  <strong>Warning!</strong> This alert can be dismissed.
  <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
</div>
```

### Cards

```html
<div class="card" style="width: 18rem;">
  <img src="https://via.placeholder.com/286x180" class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">Card title</h5>
    <p class="card-text">Some quick example text to build on the card title and make up the bulk of the card's content.</p>
    <a href="#" class="btn btn-primary">Go somewhere</a>
  </div>
</div>

<!-- Card groups -->
<div class="card-group">
  <div class="card">
    <div class="card-body">
      <h5 class="card-title">Card 1</h5>
      <p class="card-text">Content for card 1.</p>
    </div>
  </div>
  <div class="card">
    <div class="card-body">
      <h5 class="card-title">Card 2</h5>
      <p class="card-text">Content for card 2.</p>
    </div>
  </div>
  <div class="card">
    <div class="card-body">
      <h5 class="card-title">Card 3</h5>
      <p class="card-text">Content for card 3.</p>
    </div>
  </div>
</div>
```

### Badges

```html
<h1>Example heading <span class="badge bg-secondary">New</span></h1>
<h2>Example heading <span class="badge bg-secondary">New</span></h2>

<button type="button" class="btn btn-primary">
  Notifications <span class="badge bg-danger">4</span>
</button>

<!-- Badge colors -->
<span class="badge bg-primary">Primary</span>
<span class="badge bg-secondary">Secondary</span>
<span class="badge bg-success">Success</span>
<span class="badge bg-danger">Danger</span>
<span class="badge bg-warning text-dark">Warning</span>
<span class="badge bg-info">Info</span>
<span class="badge bg-light text-dark">Light</span>
<span class="badge bg-dark">Dark</span>
```

---

## 🛠️ Practice Exercise

Create a responsive Bootstrap layout that demonstrates all concepts learned:

### Requirements:
1. **Setup**: Include Bootstrap via CDN
2. **Container**: Use responsive containers appropriately
3. **Grid System**: Create a complex responsive grid layout
4. **Flexbox**: Use flexbox utilities for component layout
5. **Utilities**: Apply various utility classes (spacing, colors, typography)
6. **Components**: Include buttons, cards, alerts, and badges
7. **Responsive Design**: Ensure layout works on mobile, tablet, and desktop

### Layout Structure:
- Responsive navigation bar
- Hero section with centered content
- Features section with responsive grid
- Cards section with responsive layout
- Contact section with form elements
- Footer with responsive layout

---

## ✅ Checklist

- [ ] Successfully installed Bootstrap via CDN
- [ ] Understand Bootstrap's utility class system
- [ ] Can use responsive breakpoints and containers
- [ ] Master Bootstrap's 12-column grid system
- [ ] Can create responsive layouts with grid
- [ ] Understand and use Flexbox utilities
- [ ] Can implement responsive design with Bootstrap classes
- [ ] Know basic Bootstrap components (buttons, cards, alerts, badges)
- [ ] Completed the responsive Bootstrap layout exercise

---

## 🚀 Next Up

Tomorrow we'll build a **Responsive Portfolio Website** project where you'll apply all your Bootstrap knowledge to create a professional, fully-functional portfolio website that showcases your web development skills!
