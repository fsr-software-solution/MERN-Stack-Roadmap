# Practice Exercise: Create a "Favorite Things" Page

## Objective

Create a web page that showcases your favorite things using links, images, and lists. This exercise will help you practice the concepts you've learned about HTML links, images, and lists.

## Requirements

Create an HTML file that includes:

1. **Links Section**
   - At least 3 external links to websites
   - At least 2 internal links (to other pages or sections)
   - One email link
   - Use `target="_blank"` for external links

2. **Images Section**
   - At least 3 images
   - Proper `alt` text for each image
   - At least one image with a caption using `<figure>` and `<figcaption>`
   - Use `loading="lazy"` for images

3. **Lists Section**
   - One unordered list (`<ul>`)
   - One ordered list (`<ol>`)
   - One description list (`<dl>`)
   - At least one nested list

4. **Overall Structure**
   - Proper HTML document structure
   - Navigation with links
   - Clear headings and sections
   - Use `<hr>` to separate sections

## Step-by-Step Instructions

### Step 1: Create Project Structure

```bash
# Create project directory
mkdir favorite-things
cd favorite-things

# Create subdirectory for images
mkdir images

# Create HTML file
touch index.html

# Open in VS Code
code index.html
```

### Step 2: Add Basic Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Favorite Things</title>
</head>
<body>
    <!-- Navigation -->
    <nav>
        <a href="#links">Links</a> |
        <a href="#images">Images</a> |
        <a href="#lists">Lists</a> |
        <a href="#contact">Contact</a>
    </nav>
    
    <h1>My Favorite Things</h1>
    
    <p>Welcome to my page about things I love! Use the navigation above to explore.</p>
    
    <!-- Content sections will go here -->
    
</body>
</html>
```

### Step 3: Add Links Section

```html
<!-- Favorite Websites Section -->
<section id="links">
    <h2>Favorite Websites</h2>
    
    <p>Here are some of my favorite websites that I visit regularly:</p>
    
    <ul>
        <li>
            <a href="https://developer.mozilla.org" target="_blank" rel="noopener noreferrer" title="Mozilla Developer Network">
                MDN Web Docs
            </a> - Best resource for web development documentation
        </li>
        <li>
            <a href="https://github.com" target="_blank" rel="noopener noreferrer" title="GitHub">
                GitHub
            </a> - Where I store and share my code
        </li>
        <li>
            <a href="https://stackoverflow.com" target="_blank" rel="noopener noreferrer" title="Stack Overflow">
                Stack Overflow
            </a> - Great for solving coding problems
        </li>
    </ul>
    
    <h3>My Other Pages</h3>
    <ul>
        <li><a href="#images">View my favorite images</a></li>
        <li><a href="#lists">See my favorite things lists</a></li>
    </ul>
</section>
```

### Step 4: Add Images Section

```html
<!-- Favorite Images Section -->
<section id="images">
    <h2>Favorite Images</h2>
    
    <p>Some images that inspire me:</p>
    
    <figure>
        <img src="images/nature.jpg" alt="Beautiful mountain landscape with lake reflection" width="400" loading="lazy">
        <figcaption>Sunset at Mountain Lake - One of my favorite hiking spots</figcaption>
    </figure>
    
    <figure>
        <img src="images/coding.jpg" alt="Person coding on laptop with coffee" width="400" loading="lazy">
        <figcaption>Coding session - This is how I spend most of my evenings</figcaption>
    </figure>
    
    <figure>
        <img src="images/travel.jpg" alt="Aerial view of tropical beach" width="400" loading="lazy">
        <figcaption>Tropical Paradise - My dream vacation destination</figcaption>
    </figure>
</section>
```

### Step 5: Add Lists Section

```html
<!-- Favorite Things Lists Section -->
<section id="lists">
    <h2>Favorite Things Lists</h2>
    
    <h3>Top 5 Programming Languages</h3>
    <ol>
        <li>JavaScript - My go-to language</li>
        <li>Python - Great for automation</li>
        <li>TypeScript - JavaScript with superpowers</li>
        <li>Node.js - Backend JavaScript</li>
        <li>SQL - For database queries</li>
    </ol>
    
    <h3>Favorite Hobbies</h3>
    <ul>
        <li>Coding and Web Development
            <ul>
                <li>Building projects</li>
                <li>Learning new frameworks</li>
                <li>Contributing to open source</li>
            </ul>
        </li>
        <li>Reading
            <ul>
                <li>Tech blogs</li>
                <li>Programming books</li>
                <li>Science fiction novels</li>
            </ul>
        </li>
        <li>Outdoor Activities
            <ul>
                <li>Hiking</li>
                <li>Photography</li>
                <li>Cycling</li>
            </ul>
        </li>
    </ul>
    
    <h3>Web Development Terms</h3>
    <dl>
        <dt>Frontend</dt>
        <dd>The part of a website that users interact with directly</dd>
        
        <dt>Backend</dt>
        <dd>The server-side logic and database management</dd>
        
        <dt>Full Stack</dt>
        <dd>Working with both frontend and backend technologies</dd>
        
        <dt>API</dt>
        <dd>Application Programming Interface - allows different software to communicate</dd>
    </dl>
</section>
```

### Step 6: Add Contact Section

```html
<!-- Contact Section -->
<section id="contact">
    <h2>Get in Touch</h2>
    
    <p>I'd love to hear about your favorite things too!</p>
    
    <p>
        <strong>Email:</strong> 
        <a href="mailto:your.email@example.com">Send me an email</a>
    </p>
    
    <p>
        <strong>Connect with me:</strong><br>
        <a href="https://github.com/yourusername" target="_blank" rel="noopener noreferrer">GitHub</a> |
        <a href="https://linkedin.com/in/yourusername" target="_blank" rel="noopener noreferrer">LinkedIn</a> |
        <a href="https://twitter.com/yourusername" target="_blank" rel="noopener noreferrer">Twitter</a>
    </p>
    
    <hr>
    
    <p><small>&copy; 2024 My Favorite Things Page. Built with HTML.</small></p>
    
    <p><a href="#top">Back to top</a></p>
</section>
```

## Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Favorite Things</title>
</head>
<body>
    <a id="top"></a>
    
    <!-- Navigation -->
    <nav>
        <a href="#links">Links</a> |
        <a href="#images">Images</a> |
        <a href="#lists">Lists</a> |
        <a href="#contact">Contact</a>
    </nav>
    
    <h1>My Favorite Things</h1>
    
    <p>Welcome to my page about things I love! Use the navigation above to explore different sections.</p>
    
    <hr>
    
    <!-- Favorite Websites Section -->
    <section id="links">
        <h2>Favorite Websites</h2>
        
        <p>Here are some of my favorite websites that I visit regularly:</p>
        
        <ul>
            <li>
                <a href="https://developer.mozilla.org" target="_blank" rel="noopener noreferrer" title="Mozilla Developer Network">
                    MDN Web Docs
                </a> - Best resource for web development documentation
            </li>
            <li>
                <a href="https://github.com" target="_blank" rel="noopener noreferrer" title="GitHub">
                    GitHub
                </a> - Where I store and share my code
            </li>
            <li>
                <a href="https://stackoverflow.com" target="_blank" rel="noopener noreferrer" title="Stack Overflow">
                    Stack Overflow
                </a> - Great for solving coding problems
            </li>
            <li>
                <a href="https://reactjs.org" target="_blank" rel="noopener noreferrer" title="React.js">
                    React.js
                </a> - My favorite frontend library
            </li>
        </ul>
        
        <h3>Internal Navigation</h3>
        <ul>
            <li><a href="#images">View my favorite images</a></li>
            <li><a href="#lists">See my favorite things lists</a></li>
            <li><a href="#contact">Contact me</a></li>
        </ul>
    </section>
    
    <hr>
    
    <!-- Favorite Images Section -->
    <section id="images">
        <h2>Favorite Images</h2>
        
        <p>Some images that inspire me:</p>
        
        <figure>
            <img src="https://via.placeholder.com/400x300/4CAF50/FFFFFF?text=Nature" alt="Beautiful mountain landscape with lake reflection" width="400" loading="lazy">
            <figcaption>Sunset at Mountain Lake - One of my favorite hiking spots</figcaption>
        </figure>
        
        <figure>
            <img src="https://via.placeholder.com/400x300/2196F3/FFFFFF?text=Coding" alt="Person coding on laptop with coffee" width="400" loading="lazy">
            <figcaption>Coding session - This is how I spend most of my evenings</figcaption>
        </figure>
        
        <figure>
            <img src="https://via.placeholder.com/400x300/FF9800/FFFFFF?text=Travel" alt="Aerial view of tropical beach" width="400" loading="lazy">
            <figcaption>Tropical Paradise - My dream vacation destination</figcaption>
        </figure>
    </section>
    
    <hr>
    
    <!-- Favorite Things Lists Section -->
    <section id="lists">
        <h2>Favorite Things Lists</h2>
        
        <h3>Top 5 Programming Languages</h3>
        <ol>
            <li><strong>JavaScript</strong> - My go-to language for everything</li>
            <li><strong>Python</strong> - Great for automation and data science</li>
            <li><strong>TypeScript</strong> - JavaScript with type safety</li>
            <li><strong>Node.js</strong> - Backend JavaScript runtime</li>
            <li><strong>SQL</strong> - Essential for database queries</li>
        </ol>
        
        <h3>Favorite Hobbies</h3>
        <ul>
            <li>Coding and Web Development
                <ul>
                    <li>Building full-stack projects</li>
                    <li>Learning new frameworks and libraries</li>
                    <li>Contributing to open source</li>
                </ul>
            </li>
            <li>Reading
                <ul>
                    <li>Tech blogs and documentation</li>
                    <li>Programming books</li>
                    <li>Science fiction novels</li>
                </ul>
            </li>
            <li>Outdoor Activities
                <ul>
                    <li>Hiking and exploring nature</li>
                    <li>Photography</li>
                    <li>Cycling on weekends</li>
                </ul>
            </li>
        </ul>
        
        <h3>Web Development Glossary</h3>
        <dl>
            <dt>Frontend</dt>
            <dd>The part of a website that users interact with directly (HTML, CSS, JavaScript)</dd>
            
            <dt>Backend</dt>
            <dd>The server-side logic and database management (Node.js, Express, MongoDB)</dd>
            
            <dt>Full Stack</dt>
            <dd>Working with both frontend and backend technologies</dd>
            
            <dt>API</dt>
            <dd>Application Programming Interface - allows different software applications to communicate</dd>
            
            <dt>React</dt>
            <dd>A JavaScript library for building user interfaces, maintained by Meta</dd>
            
            <dt>MongoDB</dt>
            <dd>A NoSQL database that stores data in flexible, JSON-like documents</dd>
        </dl>
    </section>
    
    <hr>
    
    <!-- Contact Section -->
    <section id="contact">
        <h2>Get in Touch</h2>
        
        <p>I'd love to hear about your favorite things too! Feel free to reach out:</p>
        
        <p>
            <strong>Email:</strong> 
            <a href="mailto:your.email@example.com">Send me an email</a>
        </p>
        
        <p>
            <strong>Connect with me on social media:</strong><br>
            <a href="https://github.com/yourusername" target="_blank" rel="noopener noreferrer">GitHub</a> |
            <a href="https://linkedin.com/in/yourusername" target="_blank" rel="noopener noreferrer">LinkedIn</a> |
            <a href="https://twitter.com/yourusername" target="_blank" rel="noopener noreferrer">Twitter</a>
        </p>
    </section>
    
    <hr>
    
    <footer>
        <p><small>&copy; 2024 My Favorite Things Page. Built with HTML and ❤️</small></p>
        <p><a href="#top">Back to top</a></p>
    </footer>
</body>
</html>
```

## Checklist

Before you finish, verify:

- [ ] Proper HTML document structure
- [ ] Navigation with internal links
- [ ] At least 3 external links with `target="_blank"`
- [ ] At least 2 internal links
- [ ] One email link (`mailto:`)
- [ ] At least 3 images with `alt` text
- [ ] At least one `<figure>` with `<figcaption>`
- [ ] Images using `loading="lazy"`
- [ ] One unordered list (`<ul>`)
- [ ] One ordered list (`<ol>`)
- [ ] One description list (`<dl>`)
- [ ] At least one nested list
- [ ] `<hr>` tags separating sections
- [ ] Section IDs for navigation
- [ ] Back to top link

## Extension Challenges

1. **Add more images** - Create a photo gallery with more images
2. **Create sub-pages** - Make separate pages for each section and link to them
3. **Add a video** - Embed a YouTube video using `<iframe>`
4. **Use real images** - Replace placeholder images with actual photos
5. **Add a table** - Include a table of your favorite movies or books
6. **Create a form** - Add a simple contact form (we'll learn forms next)

## Key Takeaways

- Links connect pages and resources
- Images enhance visual appeal
- Lists organize information effectively
- Proper structure improves navigation
- Alt text is essential for accessibility
- Practice combining HTML elements together