# Day 4: Semantic HTML

## Introduction

Semantic HTML is about using HTML elements according to their intended purpose. It's not just about how content looks, but what the content **means**. Semantic elements clearly describe their meaning to both the browser and developer.

### What is Semantic HTML?

- **Semantic HTML** uses HTML elements for their intended meaning
- Elements describe what they contain, not how they look
- Improves **accessibility**, **SEO**, and **code maintainability**
- Forms the foundation of modern web development

### Why Semantic HTML Matters

- **Accessibility**: Screen readers understand content structure
- **SEO**: Search engines better understand your content
- **Maintainability**: Code is easier to read and maintain
- **Future-proof**: Browsers can optimize semantic elements better

---

## Semantic vs Non-Semantic Elements

### Non-Semantic Elements
- `<div>` - Generic container
- `<span>` - Generic inline container
- Don't describe their content

### Semantic Elements
- `<header>` - Header content
- `<footer>` - Footer content
- `<nav>` - Navigation links
- `<main>` - Main content
- `<article>` - Self-contained content
- `<section>` - Thematic grouping
- `<aside>` - Sidebar content
- Clearly describe their purpose

---

## `<header>` Element

The `<header>` element represents introductory content, typically a group of introductory or navigational aids.

### When to Use `<header>`

- Page or section headings
- Navigation menus
- Logo and site title
- Search forms
- Author information

### `<header>` Examples

```html
<!-- Page header -->
<header>
    <img src="logo.png" alt="Company Logo">
    <h1>My Website</h1>
    <p>Your tagline goes here</p>
</header>

<!-- Section header -->
<section>
    <header>
        <h2>About Us</h2>
        <p>Learn more about our company</p>
    </header>
    <!-- Section content -->
</section>

<!-- Article header -->
<article>
    <header>
        <h1>Article Title</h1>
        <p>By John Doe • Published on January 15, 2023</p>
    </header>
    <!-- Article content -->
</article>
```

### `<header>` Best Practices

- Can be used multiple times on a page
- Don't nest `<header>` inside another `<header>`
- Typically contains headings, but not required
- Can contain navigation, logos, search forms

---

## `<footer>` Element

The `<footer>` element represents the footer for its nearest sectioning content or sectioning root element.

### When to Use `<footer>`

- Copyright information
- Contact details
- Site map links
- Back to top links
- Social media links
- Author information

### `<footer>` Examples

```html
<!-- Page footer -->
<footer>
    <p>&copy; 2023 My Company. All rights reserved.</p>
    <nav>
        <a href="/about">About</a>
        <a href="/contact">Contact</a>
        <a href="/privacy">Privacy Policy</a>
    </nav>
    <div>
        <a href="https://twitter.com">Twitter</a>
        <a href="https://facebook.com">Facebook</a>
        <a href="https://linkedin.com">LinkedIn</a>
    </div>
</footer>

<!-- Section footer -->
<section>
    <h2>Recent Articles</h2>
    <!-- Article list -->
    <footer>
        <a href="/blog">View all articles →</a>
    </footer>
</section>

<!-- Article footer -->
<article>
    <header>
        <h1>Article Title</h1>
    </header>
    <!-- Article content -->
    <footer>
        <p>Tags: <a href="/tag/web">Web</a>, <a href="/tag/html">HTML</a></p>
        <p>Share: <a href="#">Twitter</a> | <a href="#">Facebook</a></p>
    </footer>
</article>
```

---

## `<nav>` Element

The `<nav>` element represents a section of a page that links to other pages or to parts within the page.

### When to Use `<nav>`

- Main navigation menu
- Sidebar navigation
- Pagination links
- Table of contents
- Footer navigation

### `<nav>` Examples

```html
<!-- Main navigation -->
<header>
    <nav>
        <ul>
            <li><a href="/">Home</a></li>
            <li><a href="/about">About</a></li>
            <li><a href="/services">Services</a></li>
            <li><a href="/contact">Contact</a></li>
        </ul>
    </nav>
</header>

<!-- Sidebar navigation -->
<aside>
    <nav>
        <h3>Quick Links</h3>
        <ul>
            <li><a href="#section1">Section 1</a></li>
            <li><a href="#section2">Section 2</a></li>
            <li><a href="#section3">Section 3</a></li>
        </ul>
    </nav>
</aside>

<!-- Pagination -->
<nav>
    <a href="/page/1">← Previous</a>
    <a href="/page/1">1</a>
    <a href="/page/2">2</a>
    <a href="/page/3">3</a>
    <a href="/page/4">Next →</a>
</nav>
```

### `<nav>` Best Practices

- Don't put every link in a `<nav>`
- Use for major navigation blocks
- Can be used multiple times on a page
- Screen readers use it to skip navigation

---

## `<main>` Element

The `<main>` element represents the dominant content of the `<body>` of a document or application.

### When to Use `<main>`

- Primary content of the page
- Content unique to each page
- Main functionality of the application
- Should not contain content that appears across multiple pages

### `<main>` Examples

```html
<body>
    <header>
        <!-- Site header with navigation -->
    </header>
    
    <main>
        <h1>Welcome to Our Website</h1>
        <p>This is the main content of our homepage.</p>
        
        <section>
            <h2>Featured Products</h2>
            <!-- Product listings -->
        </section>
        
        <section>
            <h2>Latest News</h2>
            <!-- News articles -->
        </section>
    </main>
    
    <footer>
        <!-- Site footer -->
    </footer>
</body>
```

### `<main>` Rules

- **Only one** `<main>` element per document
- Must not be a descendant of `<article>`, `<aside>`, `<footer>`, `<header>`, or `<nav>`
- Should contain content unique to the document

---

## `<article>` Element

The `<article>` element represents a self-contained composition in a document, page, application, or site.

### When to Use `<article>`

- Blog posts
- News articles
- Forum posts
- Comments
- Product cards
- Any content that makes sense standalone

### `<article>` Examples

```html
<!-- Blog post -->
<article>
    <header>
        <h1>Getting Started with Semantic HTML</h1>
        <p>By Jane Smith • March 15, 2023</p>
    </header>
    
    <p>Semantic HTML is an important concept in modern web development...</p>
    
    <p>It helps create more accessible and maintainable websites...</p>
    
    <footer>
        <p>Tags: <a href="/tag/html">HTML</a>, <a href="/tag/accessibility">Accessibility</a></p>
    </footer>
</article>

<!-- Product card -->
<article class="product">
    <img src="product1.jpg" alt="Product Image">
    <h3>Amazing Product</h3>
    <p>Description of this amazing product...</p>
    <footer>
        <span class="price">$29.99</span>
        <button>Add to Cart</button>
    </footer>
</article>

<!-- Comment -->
<article class="comment">
    <header>
        <h4>John Doe</h4>
        <time datetime="2023-03-15">March 15, 2023</time>
    </header>
    <p>Great article! This really helped me understand semantic HTML better.</p>
</article>
```

---

## `<section>` Element

The `<section>` element represents a generic section of a document or application.

### When to Use `<section>`

- Grouping related content
- Chapters in a document
- Different parts of a landing page
- Thematic groupings of content
- Should have a heading

### `<section>` Examples

```html
<!-- Landing page sections -->
<main>
    <section id="hero">
        <h1>Welcome to Our Service</h1>
        <p>The best solution for your needs</p>
        <a href="/signup" class="cta-button">Get Started</a>
    </section>
    
    <section id="features">
        <h2>Features</h2>
        <article>
            <h3>Feature 1</h3>
            <p>Description of feature 1...</p>
        </article>
        <article>
            <h3>Feature 2</h3>
            <p>Description of feature 2...</p>
        </article>
    </section>
    
    <section id="testimonials">
        <h2>What Our Customers Say</h2>
        <blockquote>
            <p>"This service changed my life!"</p>
            <cite>Happy Customer</cite>
        </blockquote>
    </section>
</main>

<!-- Document chapters -->
<article>
    <section>
        <h2>Chapter 1: Introduction</h2>
        <p>Chapter 1 content...</p>
    </section>
    
    <section>
        <h2>Chapter 2: Getting Started</h2>
        <p>Chapter 2 content...</p>
    </section>
</article>
```

### `<section>` vs `<article>`

- Use `<article>` for content that makes sense standalone
- Use `<section>` for grouping related content
- `<article>` is a complete piece of content
- `<section>` is part of a larger whole

---

## `<aside>` Element

The `<aside>` element represents a section of a page that consists of content that is tangentially related to the content around it.

### When to Use `<aside>`

- Sidebars
- Related links
- Advertisements
- Pull quotes
- Author bio
- Related articles

### `<aside>` Examples

```html
<!-- Sidebar -->
<aside>
    <h3>Related Articles</h3>
    <ul>
        <li><a href="/article1">Understanding CSS Grid</a></li>
        <li><a href="/article2">JavaScript Best Practices</a></li>
        <li><a href="/article3">Responsive Design Tips</a></li>
    </ul>
    
    <h3>Categories</h3>
    <ul>
        <li><a href="/category/html">HTML</a></li>
        <li><a href="/category/css">CSS</a></li>
        <li><a href="/category/javascript">JavaScript</a></li>
    </ul>
</aside>

<!-- Pull quote -->
<article>
    <p>The main content of the article goes here...</p>
    
    <aside>
        <blockquote>
            <p>"This is the most important point of the entire article."</p>
        </blockquote>
    </aside>
    
    <p>More article content continues here...</p>
</article>

<!-- Author bio -->
<article>
    <header>
        <h1>Article Title</h1>
    </header>
    
    <!-- Article content -->
    
    <aside>
        <h3>About the Author</h3>
        <img src="author.jpg" alt="Author Photo">
        <p>John Doe is a web developer with 10 years of experience...</p>
        <a href="/author/johndoe">View all articles</a>
    </aside>
</article>
```

---

## Other Semantic Elements

### `<figure>` and `<figcaption>`

For self-contained content like images, diagrams, or code snippets:

```html
<figure>
    <img src="chart.png" alt="Sales Chart">
    <figcaption>Figure 1: Monthly sales data for 2023</figcaption>
</figure>

<figure>
    <code>
        function greet(name) {
            return `Hello, ${name}!`;
        }
    </code>
    <figcaption>Figure 2: JavaScript greeting function</figcaption>
</figure>
```

### `<time>`

For dates and times:

```html
<p>Published on <time datetime="2023-03-15">March 15, 2023</time></p>
<p>Event starts at <time datetime="2023-12-25T18:00">6:00 PM on Christmas</time></p>
<p>Reading time: <time datetime="PT5M">5 minutes</time></p>
```

### `<address>`

For contact information:

```html
<address>
    <strong>Contact Us:</strong><br>
    123 Main Street<br>
    City, State 12345<br>
    Phone: <a href="tel:+1234567890">(123) 456-7890</a><br>
    Email: <a href="mailto:info@example.com">info@example.com</a>
</address>
```

### `<blockquote>` and `<cite>`

For quotations:

```html
<blockquote>
    <p>The only way to do great work is to love what you do.</p>
    <footer>
        <cite>Steve Jobs</cite>
    </footer>
</blockquote>
```

---

## Complete Semantic HTML Page

Let's create a complete semantic HTML page for a blog:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tech Blog - Latest Articles</title>
    <style>
        /* Basic styling for demonstration */
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            margin: 0;
            padding: 0;
        }
        header {
            background-color: #333;
            color: white;
            padding: 1rem;
        }
        nav ul {
            list-style: none;
            padding: 0;
            margin: 0;
        }
        nav ul li {
            display: inline;
            margin-right: 1rem;
        }
        nav a {
            color: white;
            text-decoration: none;
        }
        nav a:hover {
            text-decoration: underline;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 1rem;
        }
        main {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 2rem;
            padding: 2rem 0;
        }
        article {
            background: white;
            border: 1px solid #ddd;
            border-radius: 5px;
            padding: 1rem;
            margin-bottom: 1rem;
        }
        aside {
            background: #f4f4f4;
            padding: 1rem;
            border-radius: 5px;
        }
        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 1rem;
            margin-top: 2rem;
        }
        figure {
            margin: 1rem 0;
        }
        img {
            max-width: 100%;
            height: auto;
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <h1>Tech Blog</h1>
            <p>Your source for web development tutorials</p>
            
            <nav>
                <ul>
                    <li><a href="/">Home</a></li>
                    <li><a href="/articles">Articles</a></li>
                    <li><a href="/tutorials">Tutorials</a></li>
                    <li><a href="/about">About</a></li>
                    <li><a href="/contact">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <div class="container">
        <main>
            <section>
                <h2>Latest Articles</h2>
                
                <article>
                    <header>
                        <h1>Getting Started with Semantic HTML</h1>
                        <p>By Jane Smith • <time datetime="2023-03-15">March 15, 2023</time></p>
                    </header>
                    
                    <figure>
                        <img src="semantic-html.jpg" alt="Semantic HTML Diagram">
                        <figcaption>Figure 1: Semantic HTML structure example</figcaption>
                    </figure>
                    
                    <p>Semantic HTML is an important concept in modern web development. It involves using HTML elements according to their intended purpose, not just for styling.</p>
                    
                    <p>In this article, we'll explore the various semantic elements available in HTML5 and how they can improve your website's accessibility and SEO.</p>
                    
                    <blockquote>
                        <p>"Semantic HTML is not about how your website looks, but what your content means."</p>
                        <footer>
                            <cite>Web Development Expert</cite>
                        </footer>
                    </blockquote>
                    
                    <footer>
                        <p>Tags: 
                            <a href="/tag/html">HTML</a>, 
                            <a href="/tag/accessibility">Accessibility</a>, 
                            <a href="/tag/seo">SEO</a>
                        </p>
                        <p><a href="/article/semantic-html">Read more →</a></p>
                    </footer>
                </article>

                <article>
                    <header>
                        <h1>CSS Grid vs Flexbox: When to Use Which</h1>
                        <p>By John Doe • <time datetime="2023-03-14">March 14, 2023</time></p>
                    </header>
                    
                    <p>CSS Grid and Flexbox are both powerful layout tools, but they serve different purposes. Understanding when to use each one is key to creating efficient layouts.</p>
                    
                    <p>Flexbox is best for one-dimensional layouts, while CSS Grid excels at two-dimensional layouts. Let's explore the differences...</p>
                    
                    <footer>
                        <p>Tags: 
                            <a href="/tag/css">CSS</a>, 
                            <a href="/tag/layout">Layout</a>, 
                            <a href="/tag/responsive">Responsive Design</a>
                        </p>
                        <p><a href="/article/css-grid-flexbox">Read more →</a></p>
                    </footer>
                </article>

                <article>
                    <header>
                        <h1>JavaScript ES6 Features You Should Know</h1>
                        <p>By Sarah Johnson • <time datetime="2023-03-13">March 13, 2023</time></p>
                    </header>
                    
                    <p>ES6 introduced many powerful features to JavaScript that make development easier and more efficient. From arrow functions to destructuring, these features are essential for modern JavaScript development.</p>
                    
                    <footer>
                        <p>Tags: 
                            <a href="/tag/javascript">JavaScript</a>, 
                            <a href="/tag/es6">ES6</a>, 
                            <a href="/tag/programming">Programming</a>
                        </p>
                        <p><a href="/article/es6-features">Read more →</a></p>
                    </footer>
                </article>

                <nav>
                    <h3>Article Navigation</h3>
                    <a href="/page/1">← Previous</a>
                    <a href="/page/1">1</a>
                    <a href="/page/2">2</a>
                    <a href="/page/3">3</a>
                    <a href="/page/4">Next →</a>
                </nav>
            </section>

            <aside>
                <section>
                    <h3>About This Blog</h3>
                    <p>Welcome to Tech Blog, where we share the latest tips and tutorials for web developers. From HTML basics to advanced JavaScript, we cover it all.</p>
                </section>

                <section>
                    <h3>Popular Categories</h3>
                    <ul>
                        <li><a href="/category/html">HTML (15 articles)</a></li>
                        <li><a href="/category/css">CSS (23 articles)</a></li>
                        <li><a href="/category/javascript">JavaScript (31 articles)</a></li>
                        <li><a href="/category/react">React (18 articles)</a></li>
                        <li><a href="/category/nodejs">Node.js (12 articles)</a></li>
                    </ul>
                </section>

                <section>
                    <h3>Recent Comments</h3>
                    <article class="comment">
                        <header>
                            <h4>Mike Wilson</h4>
                            <time datetime="2023-03-15T14:30">2:30 PM</time>
                        </header>
                        <p>Great article on semantic HTML! This really helped me understand the concept better.</p>
                    </article>
                    
                    <article class="comment">
                        <header>
                            <h4>Emily Chen</h4>
                            <time datetime="2023-03-15T10:15">10:15 AM</time>
                        </header>
                        <p>The CSS Grid vs Flexbox comparison was exactly what I needed. Thanks!</p>
                    </article>
                </section>

                <section>
                    <h3>Subscribe to Newsletter</h3>
                    <p>Get the latest articles delivered to your inbox weekly.</p>
                    <form action="/subscribe" method="post">
                        <label for="email">Email:</label>
                        <input type="email" id="email" name="email" required>
                        <button type="submit">Subscribe</button>
                    </form>
                </section>

                <section>
                    <h3>Follow Us</h3>
                    <nav>
                        <a href="https://twitter.com/techblog">Twitter</a><br>
                        <a href="https://facebook.com/techblog">Facebook</a><br>
                        <a href="https://linkedin.com/company/techblog">LinkedIn</a><br>
                        <a href="https://github.com/techblog">GitHub</a>
                    </nav>
                </section>
            </aside>
        </main>
    </div>

    <footer>
        <div class="container">
            <section>
                <h3>Tech Blog</h3>
                <p>Providing quality web development content since 2020.</p>
            </section>
            
            <nav>
                <h4>Quick Links</h4>
                <ul>
                    <li><a href="/about">About Us</a></li>
                    <li><a href="/contact">Contact</a></li>
                    <li><a href="/privacy">Privacy Policy</a></li>
                    <li><a href="/terms">Terms of Service</a></li>
                </ul>
            </nav>
            
            <section>
                <h4>Contact Information</h4>
                <address>
                    Email: <a href="mailto:info@techblog.com">info@techblog.com</a><br>
                    Phone: <a href="tel:+1234567890">(123) 456-7890</a>
                </address>
            </section>
            
            <section>
                <p>&copy; 2023 Tech Blog. All rights reserved.</p>
                <p>Made with <span>❤️</span> using semantic HTML</p>
            </section>
        </div>
    </footer>
</body>
</html>
```

---

## Project: Complete User Authentication Flow

Now let's create a complete user authentication system using semantic HTML. This will include multiple pages with proper semantic structure.

### Landing Page (`index.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Welcome to AuthApp - Secure Authentication</title>
</head>
<body>
    <header>
        <nav>
            <h1>AuthApp</h1>
            <ul>
                <li><a href="/">Home</a></li>
                <li><a href="/features">Features</a></li>
                <li><a href="/pricing">Pricing</a></li>
                <li><a href="/login">Login</a></li>
                <li><a href="/signup" class="cta">Sign Up</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section id="hero">
            <h1>Secure Authentication Made Simple</h1>
            <p>The most reliable and user-friendly authentication solution for modern web applications.</p>
            <a href="/signup" class="cta-button">Get Started Free</a>
            <a href="/login">Already have an account? Login</a>
        </section>

        <section id="features">
            <h2>Why Choose AuthApp?</h2>
            <article>
                <h3>🔒 Enterprise Security</h3>
                <p>Bank-level encryption and security protocols to keep your data safe.</p>
            </article>
            <article>
                <h3>⚡ Lightning Fast</h3>
                <p>Optimized performance ensures your users can authenticate instantly.</p>
            </article>
            <article>
                <h3>🌍 Global Scale</h3>
                <p>Handle millions of users with our distributed infrastructure.</p>
            </article>
        </section>

        <section id="testimonials">
            <h2>What Our Users Say</h2>
            <blockquote>
                <p>"AuthApp transformed how we handle user authentication. It's secure, fast, and incredibly easy to implement."</p>
                <footer>
                    <cite>Sarah Johnson, CTO at TechCorp</cite>
                </footer>
            </blockquote>
        </section>
    </main>

    <footer>
        <section>
            <h3>AuthApp</h3>
            <p>Secure authentication for modern applications</p>
        </section>
        <nav>
            <h4>Product</h4>
            <ul>
                <li><a href="/features">Features</a></li>
                <li><a href="/pricing">Pricing</a></li>
                <li><a href="/docs">Documentation</a></li>
            </ul>
        </nav>
        <nav>
            <h4>Company</h4>
            <ul>
                <li><a href="/about">About</a></li>
                <li><a href="/blog">Blog</a></li>
                <li><a href="/careers">Careers</a></li>
            </ul>
        </nav>
        <section>
            <p>&copy; 2023 AuthApp. All rights reserved.</p>
        </section>
    </footer>
</body>
</html>
```

### Signup Page (`signup.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sign Up - AuthApp</title>
</head>
<body>
    <header>
        <nav>
            <h1><a href="/">AuthApp</a></h1>
            <ul>
                <li><a href="/">Home</a></li>
                <li><a href="/login">Login</a></li>
                <li><a href="/signup" class="active">Sign Up</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section class="auth-form">
            <header>
                <h1>Create Your Account</h1>
                <p>Join thousands of developers using AuthApp</p>
            </header>

            <form action="/register" method="POST">
                <fieldset>
                    <legend>Personal Information</legend>
                    
                    <label for="firstName">First Name:</label>
                    <input type="text" id="firstName" name="firstName" required>
                    
                    <label for="lastName">Last Name:</label>
                    <input type="text" id="lastName" name="lastName" required>
                    
                    <label for="email">Email Address:</label>
                    <input type="email" id="email" name="email" required>
                    
                    <label for="phone">Phone Number (optional):</label>
                    <input type="tel" id="phone" name="phone">
                </fieldset>

                <fieldset>
                    <legend>Account Details</legend>
                    
                    <label for="username">Username:</label>
                    <input type="text" id="username" name="username" required>
                    
                    <label for="password">Password:</label>
                    <input type="password" id="password" name="password" required>
                    
                    <label for="confirmPassword">Confirm Password:</label>
                    <input type="password" id="confirmPassword" name="confirmPassword" required>
                </fieldset>

                <fieldset>
                    <legend>Preferences</legend>
                    
                    <label>Account Type:</label>
                    <div class="radio-group">
                        <label>
                            <input type="radio" name="accountType" value="personal" checked>
                            Personal
                        </label>
                        <label>
                            <input type="radio" name="accountType" value="business">
                            Business
                        </label>
                    </div>
                    
                    <label>
                        <input type="checkbox" name="newsletter" value="yes" checked>
                        Send me product updates and newsletters
                    </label>
                </fieldset>

                <div class="form-actions">
                    <button type="submit">Create Account</button>
                    <button type="reset">Clear Form</button>
                </div>
            </form>

            <footer>
                <p>Already have an account? <a href="/login">Login here</a></p>
            </footer>
        </section>

        <aside>
            <section>
                <h3>Why Choose AuthApp?</h3>
                <ul>
                    <li>✓ Free tier available</li>
                    <li>✓ No credit card required</li>
                    <li>✓ Cancel anytime</li>
                    <li>✓ 24/7 support</li>
                </ul>
            </section>

            <section>
                <h3>Security Guarantee</h3>
                <p>Your data is protected with industry-standard encryption and security protocols.</p>
            </section>
        </aside>
    </main>

    <footer>
        <p>&copy; 2023 AuthApp. All rights reserved.</p>
        <nav>
            <a href="/privacy">Privacy Policy</a> |
            <a href="/terms">Terms of Service</a>
        </nav>
    </footer>
</body>
</html>
```

### Login Page (`login.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login - AuthApp</title>
</head>
<body>
    <header>
        <nav>
            <h1><a href="/">AuthApp</a></h1>
            <ul>
                <li><a href="/">Home</a></li>
                <li><a href="/login" class="active">Login</a></li>
                <li><a href="/signup">Sign Up</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section class="auth-form">
            <header>
                <h1>Welcome Back</h1>
                <p>Login to access your AuthApp dashboard</p>
            </header>

            <form action="/authenticate" method="POST">
                <fieldset>
                    <legend>Login Credentials</legend>
                    
                    <label for="username">Username or Email:</label>
                    <input type="text" id="username" name="username" required>
                    
                    <label for="password">Password:</label>
                    <input type="password" id="password" name="password" required>
                </fieldset>

                <fieldset>
                    <legend>Options</legend>
                    
                    <label>
                        <input type="checkbox" name="remember" value="yes">
                        Remember me for 30 days
                    </label>
                    
                    <p><a href="/forgot-password">Forgot your password?</a></p>
                </fieldset>

                <div class="form-actions">
                    <button type="submit">Login</button>
                    <a href="/signup">Create New Account</a>
                </div>
            </form>

            <footer>
                <p>Don't have an account? <a href="/signup">Sign up for free</a></p>
            </footer>
        </section>

        <aside>
            <section>
                <h3>Login Tips</h3>
                <ul>
                    <li>Use your email or username</li>
                    <li>Passwords are case-sensitive</li>
                    <li>Enable two-factor authentication for extra security</li>
                </ul>
            </section>

            <section>
                <h3>Need Help?</h3>
                <p>Contact our support team at <a href="mailto:support@authapp.com">support@authapp.com</a></p>
            </section>
        </aside>
    </main>

    <footer>
        <p>&copy; 2023 AuthApp. All rights reserved.</p>
        <nav>
            <a href="/privacy">Privacy Policy</a> |
            <a href="/terms">Terms of Service</a>
        </nav>
    </footer>
</body>
</html>
```

### Dashboard Page (`dashboard.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dashboard - AuthApp</title>
</head>
<body>
    <header>
        <nav>
            <h1><a href="/">AuthApp</a></h1>
            <ul>
                <li><a href="/dashboard" class="active">Dashboard</a></li>
                <li><a href="/applications">Applications</a></li>
                <li><a href="/analytics">Analytics</a></li>
                <li><a href="/settings">Settings</a></li>
                <li><a href="/logout">Logout</a></li>
            </ul>
        </nav>
    </header>

    <div class="dashboard-container">
        <aside class="sidebar">
            <nav>
                <h3>Navigation</h3>
                <ul>
                    <li><a href="/dashboard">Overview</a></li>
                    <li><a href="/applications">Applications</a></li>
                    <li><a href="/users">Users</a></li>
                    <li><a href="/api-keys">API Keys</a></li>
                    <li><a href="/logs">Activity Logs</a></li>
                    <li><a href="/billing">Billing</a></li>
                </ul>
            </nav>

            <section>
                <h3>Quick Stats</h3>
                <p>Total Users: <strong>1,234</strong></p>
                <p>Active Sessions: <strong>89</strong></p>
                <p>API Calls Today: <strong>45,678</strong></p>
            </section>
        </aside>

        <main>
            <section class="welcome">
                <header>
                    <h1>Welcome back, John!</h1>
                    <p>Here's what's happening with your authentication services today.</p>
                </header>
            </section>

            <section class="stats-grid">
                <article class="stat-card">
                    <h3>Total Users</h3>
                    <p class="stat-number">1,234</p>
                    <p class="stat-change">+12% from last month</p>
                </article>

                <article class="stat-card">
                    <h3>Active Sessions</h3>
                    <p class="stat-number">89</p>
                    <p class="stat-change">+5% from yesterday</p>
                </article>

                <article class="stat-card">
                    <h3>API Calls</h3>
                    <p class="stat-number">45,678</p>
                    <p class="stat-change">+23% from last week</p>
                </article>

                <article class="stat-card">
                    <h3>Success Rate</h3>
                    <p class="stat-number">99.9%</p>
                    <p class="stat-change">No change</p>
                </article>
            </section>

            <section class="recent-activity">
                <h2>Recent Activity</h2>
                <article class="activity-item">
                    <header>
                        <h4>New User Registration</h4>
                        <time datetime="2023-03-15T14:30">2:30 PM</time>
                    </header>
                    <p>User sarah.johnson@example.com registered successfully</p>
                </article>

                <article class="activity-item">
                    <header>
                        <h4>API Key Created</h4>
                        <time datetime="2023-03-15T13:15">1:15 PM</time>
                    </header>
                    <p>New API key generated for application "Mobile App v2"</p>
                </article>

                <article class="activity-item">
                    <header>
                        <h4>Security Alert</h4>
                        <time datetime="2023-03-15T11:45">11:45 AM</time>
                    </header>
                    <p>Multiple failed login attempts detected for user mike@example.com</p>
                </article>
            </section>

            <section class="quick-actions">
                <h2>Quick Actions</h2>
                <nav>
                    <a href="/applications/new" class="action-button">Create New Application</a>
                    <a href="/users/invite" class="action-button">Invite Team Member</a>
                    <a href="/api-keys/new" class="action-button">Generate API Key</a>
                    <a href="/reports" class="action-button">View Reports</a>
                </nav>
            </section>
        </main>
    </div>

    <footer>
        <p>&copy; 2023 AuthApp. All rights reserved.</p>
        <nav>
            <a href="/help">Help Center</a> |
            <a href="/contact">Contact</a> |
            <a href="/status">System Status</a>
        </nav>
    </footer>
</body>
</html>
```

---

## Best Practices for Semantic HTML

### 1. Choose Elements by Meaning, Not Appearance
- Use `<strong>` for important text, not just bold
- Use `<em>` for emphasis, not just italic
- Choose semantic elements based on their purpose

### 2. Maintain Proper Hierarchy
- Use only one `<h1>` per page
- Don't skip heading levels
- Structure content logically

### 3. Use Semantic Elements Consistently
- Apply the same semantic patterns across your site
- Follow accessibility guidelines
- Test with screen readers

### 4. Don't Overuse Semantic Elements
- Not every `<div>` needs to be a `<section>`
- Use semantic elements when they add meaning
- Keep your HTML structure clean and simple

---

## Common Mistakes to Avoid

1. **Using `<section>` without headings** - Every section should have a heading
2. **Nesting `<header>` inside `<header>`** - Avoid nesting the same semantic elements
3. **Multiple `<main>` elements** - Only one main element per page
4. **Using `<article>` for non-standalone content** - Articles should be self-contained
5. **Putting everything in `<section>`** - Not all content needs to be in sections
6. **Forgetting `<alt>` text** - Always describe images for accessibility
7. **Using semantic elements purely for styling** - Use CSS for styling, HTML for meaning

---

## Practice Exercise

Create a semantic HTML page for a recipe website that includes:
- Proper header with navigation
- Main content area with recipe articles
- Sidebar with related recipes and categories
- Footer with additional links
- Proper use of all semantic elements learned today

---

## Daily Checklist

- [ ] I understand the difference between semantic and non-semantic elements
- [ ] I know when and how to use `<header>` elements
- [ ] I can properly structure `<footer>` content
- [ ] I understand the purpose of `<nav>` for navigation
- [ ] I know the rules for using `<main>` (only one per page)
- [ ] I can differentiate between `<article>` and `<section>`
- [ ] I understand when to use `<aside>` for tangential content
- [ ] I know other semantic elements like `<figure>`, `<time>`, and `<address>`
- [ ] I created a complete semantic HTML blog page
- [ ] I built a multi-page user authentication flow with semantic HTML
- [ ] I understand semantic HTML best practices
- [ ] I know common mistakes to avoid when using semantic elements

---

## Week 2 Summary

Congratulations! You've completed Week 2 of HTML learning. Here's what you've accomplished:

### What You've Learned

1. **HTML Basics**: Structure, tags, text formatting, and document organization
2. **Links, Images, Lists**: Creating navigation, adding visual content, organizing information
3. **Forms**: Building interactive elements for user input and data collection
4. **Semantic HTML**: Writing meaningful, accessible, and well-structured code

### Skills You've Developed

- Creating structured, semantic HTML documents
- Building interactive forms with various input types
- Organizing content with proper headings and lists
- Writing accessible and SEO-friendly code
- Understanding the importance of semantic elements

### Next Steps

You're now ready to move to **Week 3: CSS + Bootstrap**, where you'll learn:
- CSS fundamentals and styling
- Layout and positioning techniques
- Bootstrap framework for responsive design
- Building a complete portfolio website

Keep practicing your HTML skills and remember that semantic, well-structured HTML is the foundation of great web development!
