# Practice Exercise: Create a Simple Personal Page

## Objective

Create a simple personal web page using HTML structure, headings, and paragraphs. This exercise will help you practice the concepts you've learned about HTML basics.

## Requirements

Create an HTML file that includes:

1. **Proper HTML document structure**
   - `<!DOCTYPE html>` declaration
   - `<html>`, `<head>`, and `<body>` tags
   - Meta tags for charset and viewport
   - A descriptive title

2. **Headings hierarchy**
   - One `<h1>` for the main title
   - At least two `<h2>` sections
   - At least one `<h3>` subsection

3. **Paragraphs with formatting**
   - At least 3 paragraphs
   - Use `<strong>` for emphasis
   - Use `<em>` for italic text
   - Use at least one other formatting tag

4. **Additional elements**
   - A horizontal rule (`<hr>`) to separate sections
   - A line break (`<br>`) where appropriate
   - HTML comments to document your code

## Step-by-Step Instructions

### Step 1: Create the File

```bash
# Create a new directory for your HTML practice
mkdir html-practice
cd html-practice

# Create the HTML file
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
    <title>My Personal Page</title>
</head>
<body>
    <!-- Content will go here -->
</body>
</html>
```

### Step 3: Add Main Heading and Introduction

```html
<body>
    <!-- Main header section -->
    <h1>Welcome to My Personal Page</h1>
    
    <p>Hello! My name is <strong>[Your Name]</strong> and I'm learning web development. This is my first HTML page!</p>
    
    <p>I'm excited to learn about <em>HTML, CSS, and JavaScript</em> to build amazing websites.</p>
</body>
```

### Step 4: Add About Me Section

```html
<body>
    <h1>Welcome to My Personal Page</h1>
    
    <p>Hello! My name is <strong>[Your Name]</strong> and I'm learning web development.</p>
    
    <hr>
    
    <!-- About section -->
    <h2>About Me</h2>
    
    <p>I'm passionate about technology and <em>always eager to learn new things</em>. In my free time, I enjoy:</p>
    
    <p><strong>Coding:</strong> I love solving problems and building things with code.<br>
    <strong>Reading:</strong> I enjoy tech blogs and programming books.<br>
    <strong>Gaming:</strong> I like strategy games and puzzles.</p>
    
    <h3>My Goals</h3>
    
    <p>My goal is to become a <mark>full-stack developer</mark> and work on exciting projects that make a difference.</p>
</body>
```

### Step 5: Add Hobbies Section

```html
<body>
    <h1>Welcome to My Personal Page</h1>
    
    <p>Hello! My name is <strong>[Your Name]</strong> and I'm learning web development.</p>
    
    <hr>
    
    <h2>About Me</h2>
    
    <p>I'm passionate about technology and <em>always eager to learn new things</em>.</p>
    
    <h3>My Goals</h3>
    <p>My goal is to become a <mark>full-stack developer</mark>.</p>
    
    <hr>
    
    <h2>My Hobbies</h2>
    
    <p>When I'm not coding, I enjoy various activities that keep me <em>creative and active</em>.</p>
    
    <h3>Outdoor Activities</h3>
    <p>I love <strong>hiking</strong> and exploring nature. There's something refreshing about being outdoors.</p>
    
    <h3>Creative Pursuits</h3>
    <p>I enjoy <strong>photography</strong> and capturing moments. I also like <del>watching TV</del> <ins>creating content</ins> in my spare time.</p>
    
    <hr>
    
    <!-- Footer -->
    <p><small>Last updated: 2024 | Built with HTML</small></p>
</body>
```

## Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Personal Page - John Doe</title>
</head>
<body>
    <!-- Main header -->
    <h1>Welcome to My Personal Page</h1>
    
    <p>Hello! My name is <strong>John Doe</strong> and I'm a beginner web developer. This is my first HTML page!</p>
    
    <p>I'm passionate about <em>technology and innovation</em>, and I'm excited to start my journey in web development.</p>
    
    <hr>
    
    <!-- About section -->
    <h2>About Me</h2>
    
    <p>I'm a lifelong learner who loves <strong>solving problems</strong> and building things that make a difference. I believe in continuous improvement and <em>always pushing my boundaries</em>.</p>
    
    <h3>My Background</h3>
    <p>I come from a <strong>non-technical background</strong> but have always been fascinated by how websites work. I decided to take the leap and start learning web development.</p>
    
    <h3>My Goals</h3>
    <p>My goal is to become a <mark>full-stack developer</mark> proficient in the MERN stack. I want to build applications that solve real-world problems.</p>
    
    <hr>
    
    <!-- Interests section -->
    <h2>My Interests</h2>
    
    <p>Beyond coding, I have various interests that keep me <em>balanced and inspired</em>.</p>
    
    <h3>Technology</h3>
    <p>I'm fascinated by <strong>artificial intelligence</strong> and its potential to transform industries. I also enjoy learning about <strong>cybersecurity</strong> and how to build secure applications.</p>
    
    <h3>Outdoor Activities</h3>
    <p>I love <strong>hiking</strong> and <strong>photography</strong>. There's nothing like capturing a beautiful sunset or exploring a new trail.</p>
    
    <h3>Continuous Learning</h3>
    <p>I believe in <del>waiting for opportunities</del> <ins>creating opportunities</ins> through continuous learning. I spend time reading books, taking online courses, and building projects.</p>
    
    <hr>
    
    <!-- Contact section -->
    <h2>Get in Touch</h2>
    
    <p>I'm always open to connecting with fellow learners and experienced developers. Feel free to reach out!</p>
    
    <p><strong>Email:</strong> john.doe@example.com<br>
    <strong>GitHub:</strong> github.com/johndoe<br>
    <strong>LinkedIn:</strong> linkedin.com/in/johndoe</p>
    
    <hr>
    
    <!-- Footer -->
    <footer>
        <p><small>&copy; 2024 John Doe. Built with HTML and ❤️</small></p>
    </footer>
</body>
</html>
```

## Testing Your Page

1. **Save the file** as `index.html`
2. **Open in browser:**
   - Double-click the file in your file explorer
   - Or right-click and select "Open with" → your browser
3. **View source:** Right-click on the page and select "View Page Source" to see the HTML

## Checklist

Before you finish, make sure your page includes:

- [ ] `<!DOCTYPE html>` declaration
- [ ] Proper `<html>`, `<head>`, `<body>` structure
- [ ] Meta tags (charset and viewport)
- [ ] Page title
- [ ] One `<h1>` tag
- [ ] At least two `<h2>` tags
- [ ] At least one `<h3>` tag
- [ ] At least 3 paragraphs
- [ ] `<strong>` for bold text
- [ ] `<em>` for italic text
- [ ] At least one other formatting tag (`<mark>`, `<del>`, `<ins>`, etc.)
- [ ] At least one `<hr>` tag
- [ ] At least one `<br>` tag
- [ ] HTML comments
- [ ] File saved as `.html`

## Extension Challenges

Once you've completed the basic requirements, try these challenges:

1. **Add more sections** - Create additional `<h2>` sections like "My Projects" or "My Learning Journey"
2. **Use more formatting** - Add `<code>` tags, `<sub>` or `<sup>` where appropriate
3. **Improve structure** - Add a `<header>` and `<footer>` element (we'll learn more about these later)
4. **Add special characters** - Use HTML entities like `&copy;` for ©, `&` for &
5. **Create a second page** - Make an "about.html" page and link to it (we'll learn about links in the next lesson)

## Key Takeaways

- HTML provides the structure for web pages
- Headings create a hierarchy of information
- Paragraphs contain your main content
- Formatting tags add emphasis and style
- Practice is essential for mastering HTML
- Always test your pages in a browser