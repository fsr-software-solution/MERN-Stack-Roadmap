# Bootstrap Introduction

## What is Bootstrap?

Bootstrap is a free, open-source CSS framework that provides pre-built components, a responsive grid system, and JavaScript plugins. It speeds up development and ensures consistent, mobile-first design.

## Why Use Bootstrap?

- **Responsive by default** - Works on all devices
- **Pre-built components** - Buttons, cards, navbars, modals, etc.
- **Grid system** - 12-column responsive layout
- **Cross-browser compatible** - Works in all modern browsers
- **Customizable** - Can be themed and modified
- **Large community** - Extensive documentation and support

## Including Bootstrap

### Via CDN (Recommended for learning)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bootstrap Demo</title>
    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
    <!-- Your content here -->

    <!-- Bootstrap JS (optional, for interactive components) -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

### Via npm

```bash
npm install bootstrap
```

## Bootstrap Grid System

Bootstrap uses a 12-column responsive grid:

```html
<div class="container">
    <div class="row">
        <div class="col-12 col-md-6 col-lg-4">
            <!-- Column content -->
        </div>
        <div class="col-12 col-md-6 col-lg-4">
            <!-- Column content -->
        </div>
        <div class="col-12 col-md-12 col-lg-4">
            <!-- Column content -->
        </div>
    </div>
</div>
```

### Grid Breakpoints

| Breakpoint | Class Prefix | Width |
|------------|--------------|-------|
| Extra small | `col-` | < 576px |
| Small | `col-sm-` | ≥ 576px |
| Medium | `col-md-` | ≥ 768px |
| Large | `col-lg-` | ≥ 992px |
| Extra large | `col-xl-` | ≥ 1200px |

## Common Bootstrap Components

### Buttons

```html
<button type="button" class="btn btn-primary">Primary</button>
<button type="button" class="btn btn-secondary">Secondary</button>
<button type="button" class="btn btn-success">Success</button>
<button type="button" class="btn btn-danger">Danger</button>
<button type="button" class="btn btn-warning">Warning</button>
<button type="button" class="btn btn-info">Info</button>
<button type="button" class="btn btn-outline-primary">Outline</button>
```

### Cards

```html
<div class="card" style="width: 18rem;">
    <img src="image.jpg" class="card-img-top" alt="...">
    <div class="card-body">
        <h5 class="card-title">Card Title</h5>
        <p class="card-text">Some quick example text.</p>
        <a href="#" class="btn btn-primary">Go somewhere</a>
    </div>
</div>
```

### Navbar

```html
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
    <div class="container">
        <a class="navbar-brand" href="#">Brand</a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
            <ul class="navbar-nav">
                <li class="nav-item">
                    <a class="nav-link active" href="#">Home</a>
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
```

### Forms

```html
<form>
    <div class="mb-3">
        <label for="email" class="form-label">Email address</label>
        <input type="email" class="form-control" id="email" placeholder="name@example.com">
    </div>
    <div class="mb-3">
        <label for="password" class="form-label">Password</label>
        <input type="password" class="form-control" id="password">
    </div>
    <button type="submit" class="btn btn-primary">Submit</button>
</form>
```

### Alerts

```html
<div class="alert alert-primary" role="alert">
    A simple primary alert—check it out!
</div>
<div class="alert alert-success" role="alert">
    A simple success alert!
</div>
<div class="alert alert-warning" role="alert">
    A simple warning alert!
</div>
<div class="alert alert-danger" role="alert">
    A simple danger alert!
</div>
```

## Complete Bootstrap Page

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bootstrap Page</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
    <!-- Navbar -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-primary">
        <div class="container">
            <a class="navbar-brand" href="#">MyApp</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link active" href="#">Home</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#">Features</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#">Pricing</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#">Contact</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <div class="container mt-5">
        <div class="p-5 mb-4 bg-light rounded-3">
            <div class="container-fluid py-5">
                <h1 class="display-5 fw-bold">Welcome to Bootstrap</h1>
                <p class="col-md-8 fs-4">Build fast, responsive sites with Bootstrap. This framework provides pre-built components and a powerful grid system.</p>
                <button class="btn btn-primary btn-lg" type="button">Get Started</button>
                <button class="btn btn-outline-secondary btn-lg" type="button">Learn More</button>
            </div>
        </div>
    </div>

    <!-- Cards Section -->
    <div class="container">
        <h2 class="mb-4">Features</h2>
        <div class="row">
            <div class="col-md-4 mb-4">
                <div class="card h-100">
                    <div class="card-body">
                        <h5 class="card-title">Responsive</h5>
                        <p class="card-text">Works on all devices with the responsive grid system.</p>
                    </div>
                </div>
            </div>
            <div class="col-md-4 mb-4">
                <div class="card h-100">
                    <div class="card-body">
                        <h5 class="card-title">Components</h5>
                        <p class="card-text">Pre-built components like buttons, cards, and navbars.</p>
                    </div>
                </div>
            </div>
            <div class="col-md-4 mb-4">
                <div class="card h-100">
                    <div class="card-body">
                        <h5 class="card-title">Customizable</h5>
                        <p class="card-text">Easily customize with Sass variables and mixins.</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Form Section -->
    <div class="container mt-5">
        <h2 class="mb-4">Contact Us</h2>
        <div class="row">
            <div class="col-md-6">
                <form>
                    <div class="mb-3">
                        <label for="name" class="form-label">Name</label>
                        <input type="text" class="form-control" id="name">
                    </div>
                    <div class="mb-3">
                        <label for="email" class="form-label">Email</label>
                        <input type="email" class="form-control" id="email">
                    </div>
                    <div class="mb-3">
                        <label for="message" class="form-label">Message</label>
                        <textarea class="form-control" id="message" rows="4"></textarea>
                    </div>
                    <button type="submit" class="btn btn-primary">Send Message</button>
                </form>
            </div>
            <div class="col-md-6">
                <div class="alert alert-info">
                    <h5>Get in Touch</h5>
                    <p>We'd love to hear from you. Fill out the form and we'll get back to you soon.</p>
                </div>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center py-4 mt-5">
        <div class="container">
            <p class="mb-0">&copy; 2024 MyApp. Built with Bootstrap.</p>
        </div>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

## Bootstrap Utility Classes

### Spacing

```html
<div class="m-3">Margin: 1rem</div>
<div class="mt-4">Margin-top: 1.5rem</div>
<div class="p-2">Padding: 0.5rem</div>
<div class="pb-5">Padding-bottom: 3rem</div>
```

### Text

```html
<p class="text-primary">Primary text</p>
<p class="text-center">Centered text</p>
<p class="fw-bold">Bold text</p>
<p class="text-uppercase">Uppercase text</p>
```

## Key Takeaways

- Bootstrap is a CSS framework with pre-built components
- Include via CDN for quick setup
- Uses a 12-column responsive grid system
- Provides buttons, cards, navbars, forms, and more
- Utility classes for spacing, text, colors
- Mobile-first responsive design
- Great for rapid prototyping and development