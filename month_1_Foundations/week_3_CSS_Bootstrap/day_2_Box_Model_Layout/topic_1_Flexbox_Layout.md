# Flexbox Layout

## What is Flexbox?

Flexbox (Flexible Box Layout) is a one-dimensional layout method for arranging items in rows or columns. It makes it easy to align items and distribute space within a container.

## Flexbox Container Properties

### display: flex

Enables flexbox on a container:

```css
.container {
    display: flex;
}
```

### flex-direction

Defines the direction of the main axis:

```css
.container {
    display: flex;
    flex-direction: row;          /* Default: left to right */
    flex-direction: row-reverse;  /* Right to left */
    flex-direction: column;       /* Top to bottom */
    flex-direction: column-reverse; /* Bottom to top */
}
```

### justify-content

Aligns items along the main axis:

```css
.container {
    justify-content: flex-start;    /* Default: start */
    justify-content: flex-end;      /* End */
    justify-content: center;        /* Center */
    justify-content: space-between; /* Space evenly with items at ends */
    justify-content: space-around;  /* Space evenly with equal space around */
    justify-content: space-evenly;  /* Equal space between all items */
}
```

### align-items

Aligns items along the cross axis:

```css
.container {
    align-items: stretch;    /* Default: stretch to fill */
    align-items: flex-start; /* Start */
    align-items: flex-end;   /* End */
    align-items: center;     /* Center */
    align-items: baseline;   /* Align to text baseline */
}
```

### flex-wrap

Controls whether items wrap to new lines:

```css
.container {
    flex-wrap: nowrap;       /* Default: single line */
    flex-wrap: wrap;         /* Wrap to new lines */
    flex-wrap: wrap-reverse; /* Wrap in reverse order */
}
```

### gap

Space between flex items:

```css
.container {
    gap: 20px;       /* Space between all items */
    row-gap: 10px;   /* Space between rows */
    column-gap: 15px; /* Space between columns */
}
```

## Flexbox Item Properties

### flex: 1

Makes items grow equally:

```css
.item {
    flex: 1;  /* Grow, shrink, basis */
}
```

### align-self

Overrides align-items for individual items:

```css
.item {
    align-self: center;  /* Can be flex-start, flex-end, center, etc. */
}
```

## Complete Example: Navbar

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flexbox Navbar</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background-color: #333;
            padding: 15px 30px;
        }

        .logo {
            color: white;
            font-size: 24px;
            font-weight: bold;
        }

        .nav-links {
            display: flex;
            gap: 20px;
            list-style: none;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            padding: 5px 10px;
            transition: background-color 0.3s;
        }

        .nav-links a:hover {
            background-color: #555;
            border-radius: 3px;
        }

        /* Content Layout */
        .main-content {
            display: flex;
            gap: 20px;
            padding: 20px;
        }

        .sidebar {
            flex: 1;
            background: #f4f4f4;
            padding: 20px;
            border-radius: 5px;
        }

        .content {
            flex: 3;
            background: white;
            padding: 20px;
            border-radius: 5px;
        }

        /* Card Layout */
        .cards {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            padding: 20px;
            justify-content: center;
        }

        .card {
            flex: 1 1 250px;
            max-width: 300px;
            background: white;
            padding: 20px;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
    </style>
</head>
<body>
    <!-- Flexbox Navbar -->
    <nav class="navbar">
        <div class="logo">FlexLayout</div>
        <ul class="nav-links">
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <!-- Main Content with Sidebar -->
    <div class="main-content">
        <aside class="sidebar">
            <h3>Sidebar</h3>
            <p>Navigation links here</p>
        </aside>
        <main class="content">
            <h2>Main Content</h2>
            <p>This is the main content area.</p>
        </main>
    </div>

    <!-- Card Layout -->
    <div class="cards">
        <div class="card">
            <h3>Card 1</h3>
            <p>Flexbox makes card layouts easy!</p>
        </div>
        <div class="card">
            <h3>Card 2</h3>
            <p>Items grow and shrink as needed.</p>
        </div>
        <div class="card">
            <h3>Card 3</h3>
            <p>Responsive without media queries!</p>
        </div>
    </div>
</body>
</html>
```

## Key Takeaways

- `display: flex` enables flexbox
- `flex-direction` sets the main axis
- `justify-content` aligns on main axis
- `align-items` aligns on cross axis
- `flex-wrap` allows wrapping
- `gap` adds space between items
- `flex: 1` makes items grow equally
- Flexbox is perfect for navbars, cards, and layouts