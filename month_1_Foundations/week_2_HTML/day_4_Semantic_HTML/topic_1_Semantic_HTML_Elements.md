# Semantic HTML Elements

## What is Semantic HTML?

Semantic HTML means using HTML elements that clearly describe their meaning and content, both to the browser and to developers. Instead of using generic `<div>` tags for everything, semantic elements like `<header>`, `<nav>`, `<main>`, `<article>`, and `<footer>` provide meaning about the content they contain.

## Why Use Semantic HTML?

1. **Accessibility** - Screen readers understand content structure better
2. **SEO** - Search engines can index content more effectively
3. **Maintainability** - Easier for developers to read and understand
4. **Consistency** - Standard structure across websites
5. **Future-proof** - Works well with new technologies

## Common Semantic Elements

### `<header>`
Represents introductory content or navigation aids.

```html
<header>
    <h1>My Website</h1>
    <nav>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>
</header>
```

### `<nav>`
Defines a section of navigation links.

```html
<nav>
    <ul>
        <li><a href="/home">Home</a></li>
        <li><a href="/products">Products</a></li>
        <li><a href="/about">About Us</a></li>
        <li><a href="/contact">Contact</a></li>
    </ul>
</nav>
```

### `<main>`
Contains the main content of the document. There should be only one `<main>` per page.

```html
<main>
    <h1>Welcome to Our Website</h1>
    <p>This is the main content area.</p>
    
    <article>
        <h2>Latest News</h2>
        <p>Article content here...</p>
    </article>
</main>
```

### `<article>`
Represents self-contained, independently distributable content.

```html
<article>
    <h2>Blog Post Title</h2>
    <p>Published on <time datetime="2024-01-15">January 15, 2024</time></p>
    <p>Article content goes here...</p>
    <footer>
        <p>Written by John Doe</p>
    </footer>
</article>
```

### `<section>`
Groups related content together, typically with a heading.

```html
<section>
    <h2>Our Services</h2>
    <ul>
        <li>Web Development</li>
        <li>Mobile Apps</li>
        <li>UI/UX Design</li>
    </ul>
</section>
```

### `<aside>`
Contains content tangentially related to the main content (sidebars, callout boxes).

```html
<aside>
    <h3>Related Links</h3>
    <ul>
        <li><a href="/tutorial-1">Tutorial 1</a></li>
        <li><a href="/tutorial-2">Tutorial 2</a></li>
    </ul>
</aside>
```

### `<footer>`
Represents a footer for its nearest sectioning content or root element.

```html
<footer>
    <p>&copy; 2024 My Website. All rights reserved.</p>
    <nav>
        <a href="/privacy">Privacy Policy</a>
        <a href="/terms">Terms of Service</a>
    </nav>
</footer>
```

### `<figure>` and `<figcaption>`
Represents media content with a caption.

```html
<figure>
    <img src="chart.png" alt="Sales chart showing growth">
    <figcaption>Figure 1: Sales growth over the past year</figcaption>
</figure>
```

### `<time>`
Represents a specific time or datetime.

```html
<p>The event starts at <time datetime="2024-03-15T19:00">7:00 PM on March 15, 2024</time>.</p>

<p>Published on <time datetime="2024-01-10">January 10, 2024</time></p>
```

### `<details>` and `<summary>`
Creates a collapsible widget.

```html
<details>
    <summary>Click to see more details</summary>
    <p>This content is hidden until the summary is clicked.</p>
</details>
```

## Complete Semantic Page Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Semantic HTML Page</title>
</head>
<body>
    <!-- Header with navigation -->
    <header>
        <h1>My Semantic Website</h1>
        <nav aria-label="Main navigation">
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#blog">Blog</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Main content area -->
    <main>
        <!-- Hero section -->
        <section id="hero">
            <h2>Welcome to Our Website</h2>
            <p>Learn about semantic HTML and build better websites.</p>
        </section>

        <!-- Blog articles -->
        <section id="blog">
            <h2>Latest Articles</h2>
            
            <article>
                <header>
                    <h3>Understanding Semantic HTML</h3>
                    <p>Published on <time datetime="2024-01-15">January 15, 2024</time> by <span>Jane Smith</span></p>
                </header>
                <p>Semantic HTML is crucial for accessibility and SEO...</p>
                <footer>
                    <a href="/article-1">Read more</a>
                </footer>
            </article>

            <article>
                <header>
                    <h3>Best Practices for Web Development</h3>
                    <p>Published on <time datetime="2024-01-10">January 10, 2024</time> by <span>John Doe</span></p>
                </header>
                <p>Here are some best practices every developer should follow...</p>
                <footer>
                    <a href="/article-2">Read more</a>
                </footer>
            </article>
        </section>

        <!-- Sidebar -->
        <aside>
            <h3>Categories</h3>
            <ul>
                <li><a href="/html">HTML</a></li>
                <li><a href="/css">CSS</a></li>
                <li><a href="/javascript">JavaScript</a></li>
            </ul>

            <h3>Newsletter</h3>
            <p>Subscribe to get updates:</p>
            <form action="/subscribe">
                <input type="email" placeholder="Your email">
                <button type="submit">Subscribe</button>
            </form>
        </aside>
    </main>

    <!-- Footer -->
    <footer>
        <section>
            <h4>About Us</h4>
            <p>We teach web development skills to beginners and professionals.</p>
        </section>
        
        <section>
            <h4>Quick Links</h4>
            <nav>
                <ul>
                    <li><a href="/privacy">Privacy Policy</a></li>
                    <li><a href="/terms">Terms of Service</a></li>
                    <li><a href="/contact">Contact Us</a></li>
                </ul>
            </nav>
        </section>
        
        <p><small>&copy; 2024 Semantic Website. All rights reserved.</small></p>
    </footer>
</body>
</html>
```

## Non-Semantic vs Semantic

### Non-Semantic (Bad)
```html
<div>
    <div>
        <div>
            <h1>My Website</h1>
        </div>
        <div>
            <div>
                <div><a href="#">Home</a></div>
                <div><a href="#">About</a></div>
            </div>
        </div>
    </div>
    <div>
        <div>
            <h2>Welcome</h2>
            <p>Content here...</p>
        </div>
    </div>
    <div>
        <p>Copyright 2024</p>
    </div>
</div>
```

### Semantic (Good)
```html
<header>
    <h1>My Website</h1>
    <nav>
        <a href="#">Home</a>
        <a href="#">About</a>
    </nav>
</header>
<main>
    <section>
        <h2>Welcome</h2>
        <p>Content here...</p>
    </section>
</main>
<footer>
    <p>Copyright 2024</p>
</footer>
```

## Accessibility Benefits

Semantic HTML helps assistive technologies:

1. **Screen readers** can navigate by landmarks (`<header>`, `<nav>`, `<main>`, `<footer>`)
2. **Keyboard navigation** works better with semantic elements
3. **Browser features** like reader mode work more effectively

## SEO Benefits

Search engines give preference to semantic content:

1. **Better content understanding** - Google understands your page structure
2. **Featured snippets** - Semantic markup increases chances
3. **Rich results** - Enhanced search listings

## Key Takeaways

- Use semantic elements instead of generic `<div>` tags
- `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>` are key semantic elements
- Semantic HTML improves accessibility and SEO
- One `<main>` per page
- Use `<article>` for self-contained content
- Use `<section>` to group related content
- Always include proper heading hierarchy