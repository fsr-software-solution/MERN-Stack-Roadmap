# Responsive Design with Media Queries

## What is Responsive Design?

Responsive design ensures your website looks and works well on all devices - desktops, tablets, and phones. It uses flexible layouts, images, and CSS media queries.

## Media Queries

Media queries apply CSS styles based on device characteristics like screen width, height, or orientation.

### Basic Syntax

```css
@media (condition) {
    /* CSS rules applied when condition is true */
    selector {
        property: value;
    }
}
```

### Common Breakpoints

```css
/* Mobile First Approach */

/* Small devices (phones, 576px and up) */
@media (min-width: 576px) { }

/* Medium devices (tablets, 768px and up) */
@media (min-width: 768px) { }

/* Large devices (desktops, 992px and up) */
@media (min-width: 992px) { }

/* Extra large devices (large desktops, 1200px and up) */
@media (min-width: 1200px) { }
```

### Mobile-First Design

Start with mobile styles, then add styles for larger screens:

```css
/* Base styles (mobile) */
.container {
    width: 100%;
    padding: 10px;
}

/* Tablet and up */
@media (min-width: 768px) {
    .container {
        width: 750px;
        margin: 0 auto;
        padding: 20px;
    }
}

/* Desktop and up */
@media (min-width: 992px) {
    .container {
        width: 970px;
    }
}
```

## Responsive Images

```css
img {
    max-width: 100%;  /* Never exceed parent width */
    height: auto;     /* Maintain aspect ratio */
}
```

## Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Responsive Design</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        /* Base (Mobile) Styles */
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            color: #333;
        }

        .navbar {
            background: #333;
            color: white;
            padding: 15px;
            text-align: center;
        }

        .nav-menu {
            display: none; /* Hidden on mobile */
        }

        .mobile-menu-btn {
            display: block;
            background: none;
            border: none;
            color: white;
            font-size: 24px;
            cursor: pointer;
        }

        .hero {
            padding: 40px 20px;
            text-align: center;
            background: #f4f4f4;
        }

        .hero h1 {
            font-size: 1.5rem;
            margin-bottom: 10px;
        }

        .cards {
            display: block; /* Stack on mobile */
            padding: 20px;
        }

        .card {
            background: white;
            margin-bottom: 20px;
            padding: 20px;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        .footer {
            background: #333;
            color: white;
            text-align: center;
            padding: 20px;
        }

        /* Tablet Styles (768px and up) */
        @media (min-width: 768px) {
            .navbar {
                display: flex;
                justify-content: space-between;
                align-items: center;
                padding: 15px 30px;
            }

            .mobile-menu-btn {
                display: none;
            }

            .nav-menu {
                display: flex;
                gap: 20px;
                list-style: none;
            }

            .nav-menu a {
                color: white;
                text-decoration: none;
            }

            .hero {
                padding: 60px 40px;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .cards {
                display: flex;
                flex-wrap: wrap;
                gap: 20px;
            }

            .card {
                flex: 1 1 calc(50% - 10px);
            }
        }

        /* Desktop Styles (992px and up) */
        @media (min-width: 992px) {
            .hero h1 {
                font-size: 3.5rem;
            }

            .card {
                flex: 1 1 calc(33.333% - 14px);
            }

            .container {
                max-width: 1200px;
                margin: 0 auto;
            }
        }
    </style>
</head>
<body>
    <nav class="navbar">
        <div class="logo">ResponsiveSite</div>
        <button class="mobile-menu-btn">☰</button>
        <ul class="nav-menu">
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <section class="hero">
        <h1>Responsive Web Design</h1>
        <p>Your site looks great on any device!</p>
    </section>

    <div class="container">
        <section class="cards">
            <div class="card">
                <h3>Mobile First</h3>
                <p>Start with mobile styles and scale up for larger screens.</p>
            </div>
            <div class="card">
                <h3>Media Queries</h3>
                <p>Apply styles based on screen size and device features.</p>
            </div>
            <div class="card">
                <h3>Flexible Layouts</h3>
                <p>Use flexbox and grid for responsive layouts.</p>
            </div>
        </section>
    </div>

    <footer class="footer">
        <p>&copy; 2024 Responsive Design Demo</p>
    </footer>
</body>
</html>
```

## Key Takeaways

- Use `@media` queries for responsive styles
- Mobile-first approach: start small, scale up
- Common breakpoints: 576px, 768px, 992px, 1200px
- Images should use `max-width: 100%`
- Test on multiple devices and screen sizes
- Use relative units (rem, em, %) over fixed pixels