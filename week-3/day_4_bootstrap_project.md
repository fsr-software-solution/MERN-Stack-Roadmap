# Day 4: Bootstrap Project - Responsive Portfolio Website

## 🎯 Project Overview

Today you'll build a complete **Responsive Portfolio Website** using Bootstrap. This project will showcase all the HTML, CSS, and Bootstrap skills you've learned throughout Week 3.

### Project Goals:
- Create a professional, modern portfolio website
- Implement responsive design for all device sizes
- Use Bootstrap components and utilities effectively
- Add interactive features and smooth user experience
- Practice semantic HTML5 structure
- Apply custom CSS for personal branding

---

## 📋 Project Requirements

### Core Features:
✅ **Responsive Navigation Bar** with mobile menu toggle  
✅ **Hero Section** with call-to-action buttons  
✅ **About Me Section** with cards and badges  
✅ **Skills Section** using progress bars and badges  
✅ **Projects Gallery** using cards and modals  
✅ **Contact Section** with functional form  
✅ **Smooth Scrolling Navigation**  
✅ **Interactive Components** (tooltips, popovers)  
✅ **Full Responsiveness** across all device sizes  
✅ **Custom CSS Overrides** for personal branding  

### Technical Requirements:
- Use Bootstrap 5 via CDN
- Semantic HTML5 structure
- Mobile-first responsive design
- Accessible markup (ARIA labels, proper form labels)
- Clean, organized code structure
- Cross-browser compatibility

---

## 🏗️ Project Structure

```
portfolio-website/
├── index.html
├── css/
│   └── custom.css
├── images/
│   ├── profile.jpg
│   ├── project1.jpg
│   ├── project2.jpg
│   └── project3.jpg
└── README.md
```

---

## 📝 Step-by-Step Implementation

### Step 1: HTML Setup and Bootstrap Integration

Create your `index.html` file with Bootstrap integration:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Name - Portfolio</title>
    
    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    
    <!-- Custom CSS -->
    <link rel="stylesheet" href="css/custom.css">
    
    <!-- Font Awesome for icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
</head>
<body>
    <!-- Navigation will go here -->
    
    <!-- Hero Section will go here -->
    
    <!-- About Section will go here -->
    
    <!-- Skills Section will go here -->
    
    <!-- Projects Section will go here -->
    
    <!-- Contact Section will go here -->
    
    <!-- Footer will go here -->
    
    <!-- Bootstrap JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
    
    <!-- Custom JS -->
    <script src="js/custom.js"></script>
</body>
</html>
```

### Step 2: Navigation Bar

Create a responsive navigation bar with mobile menu:

```html
<!-- Navigation -->
<nav class="navbar navbar-expand-lg navbar-dark bg-primary fixed-top">
    <div class="container">
        <a class="navbar-brand fw-bold" href="#home">
            <i class="fas fa-code me-2"></i>Your Name
        </a>
        
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
            <span class="navbar-toggler-icon"></span>
        </button>
        
        <div class="collapse navbar-collapse" id="navbarNav">
            <ul class="navbar-nav ms-auto">
                <li class="nav-item">
                    <a class="nav-link" href="#home">Home</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#about">About</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#skills">Skills</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#projects">Projects</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#contact">Contact</a>
                </li>
            </ul>
        </div>
    </div>
</nav>
```

### Step 3: Hero Section

Create an impressive hero section:

```html
<!-- Hero Section -->
<section id="home" class="hero-section bg-primary text-white py-5">
    <div class="container">
        <div class="row align-items-center min-vh-100">
            <div class="col-lg-6">
                <div class="hero-content">
                    <h1 class="display-4 fw-bold mb-4">
                        Hi, I'm <span class="text-warning">Your Name</span>
                    </h1>
                    <h2 class="h3 mb-4">Full Stack Developer</h2>
                    <p class="lead mb-4">
                        Passionate about creating beautiful, functional web applications 
                        that solve real-world problems.
                    </p>
                    <div class="d-flex gap-3 flex-wrap">
                        <a href="#projects" class="btn btn-warning btn-lg">
                            <i class="fas fa-briefcase me-2"></i>View Projects
                        </a>
                        <a href="#contact" class="btn btn-outline-light btn-lg">
                            <i class="fas fa-envelope me-2"></i>Contact Me
                        </a>
                    </div>
                    
                    <!-- Social Links -->
                    <div class="mt-4">
                        <a href="#" class="text-white me-3" data-bs-toggle="tooltip" title="GitHub">
                            <i class="fab fa-github fa-2x"></i>
                        </a>
                        <a href="#" class="text-white me-3" data-bs-toggle="tooltip" title="LinkedIn">
                            <i class="fab fa-linkedin fa-2x"></i>
                        </a>
                        <a href="#" class="text-white me-3" data-bs-toggle="tooltip" title="Twitter">
                            <i class="fab fa-twitter fa-2x"></i>
                        </a>
                        <a href="#" class="text-white" data-bs-toggle="tooltip" title="Email">
                            <i class="fas fa-envelope fa-2x"></i>
                        </a>
                    </div>
                </div>
            </div>
            <div class="col-lg-6">
                <div class="hero-image text-center">
                    <img src="images/profile.jpg" alt="Profile" 
                         class="img-fluid rounded-circle shadow-lg" 
                         style="max-width: 400px;">
                </div>
            </div>
        </div>
    </div>
</section>
```

### Step 4: About Me Section

Create an engaging about section with cards:

```html
<!-- About Section -->
<section id="about" class="py-5 bg-light">
    <div class="container">
        <div class="text-center mb-5">
            <h2 class="display-5 fw-bold">About Me</h2>
            <div class="divider bg-primary mx-auto" style="height: 4px; width: 80px;"></div>
        </div>
        
        <div class="row">
            <div class="col-lg-4 mb-4">
                <div class="card h-100 shadow-sm">
                    <div class="card-body text-center">
                        <div class="feature-icon bg-primary text-white rounded-circle mx-auto mb-3"
                             style="width: 80px; height: 80px; display: flex; align-items: center; justify-content: center;">
                            <i class="fas fa-laptop-code fa-2x"></i>
                        </div>
                        <h5 class="card-title">Frontend Development</h5>
                        <p class="card-text">
                            Creating responsive, user-friendly interfaces with modern 
                            JavaScript frameworks like React and Vue.js.
                        </p>
                        <span class="badge bg-primary">React</span>
                        <span class="badge bg-success">Vue.js</span>
                        <span class="badge bg-info">Bootstrap</span>
                    </div>
                </div>
            </div>
            
            <div class="col-lg-4 mb-4">
                <div class="card h-100 shadow-sm">
                    <div class="card-body text-center">
                        <div class="feature-icon bg-success text-white rounded-circle mx-auto mb-3"
                             style="width: 80px; height: 80px; display: flex; align-items: center; justify-content: center;">
                            <i class="fas fa-server fa-2x"></i>
                        </div>
                        <h5 class="card-title">Backend Development</h5>
                        <p class="card-text">
                            Building robust server-side applications with Node.js, Express, 
                            and database integration.
                        </p>
                        <span class="badge bg-warning text-dark">Node.js</span>
                        <span class="badge bg-danger">Express</span>
                        <span class="badge bg-dark">MongoDB</span>
                    </div>
                </div>
            </div>
            
            <div class="col-lg-4 mb-4">
                <div class="card h-100 shadow-sm">
                    <div class="card-body text-center">
                        <div class="feature-icon bg-warning text-dark rounded-circle mx-auto mb-3"
                             style="width: 80px; height: 80px; display: flex; align-items: center; justify-content: center;">
                            <i class="fas fa-mobile-alt fa-2x"></i>
                        </div>
                        <h5 class="card-title">Mobile Responsive</h5>
                        <p class="card-text">
                            Ensuring seamless user experience across all devices with 
                            mobile-first design principles.
                        </p>
                        <span class="badge bg-primary">CSS3</span>
                        <span class="badge bg-success">Flexbox</span>
                        <span class="badge bg-info">Grid</span>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- Personal Story -->
        <div class="row mt-5">
            <div class="col-lg-12">
                <div class="card shadow">
                    <div class="card-body p-4">
                        <h4 class="card-title mb-3">My Journey</h4>
                        <p class="card-text">
                            I'm a passionate full-stack developer with a love for creating 
                            elegant solutions to complex problems. My journey in web development 
                            started 3 years ago, and since then, I've worked on numerous projects 
                            ranging from small business websites to large-scale web applications.
                        </p>
                        <p class="card-text">
                            I believe in writing clean, maintainable code and staying up-to-date 
                            with the latest industry trends. When I'm not coding, you can find me 
                            exploring new technologies, contributing to open-source projects, or 
                            sharing my knowledge through technical writing.
                        </p>
                        
                        <!-- Fun Facts -->
                        <div class="row mt-4">
                            <div class="col-md-3 col-6 text-center mb-3">
                                <div class="counter">
                                    <h3 class="text-primary fw-bold">50+</h3>
                                    <p class="mb-0">Projects Completed</p>
                                </div>
                            </div>
                            <div class="col-md-3 col-6 text-center mb-3">
                                <div class="counter">
                                    <h3 class="text-success fw-bold">30+</h3>
                                    <p class="mb-0">Happy Clients</p>
                                </div>
                            </div>
                            <div class="col-md-3 col-6 text-center mb-3">
                                <div class="counter">
                                    <h3 class="text-warning fw-bold">1000+</h3>
                                    <p class="mb-0">Hours of Code</p>
                                </div>
                            </div>
                            <div class="col-md-3 col-6 text-center mb-3">
                                <div class="counter">
                                    <h3 class="text-info fw-bold">15+</h3>
                                    <p class="mb-0">Technologies</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>
```

### Step 5: Skills Section

Create a skills section with progress bars:

```html
<!-- Skills Section -->
<section id="skills" class="py-5">
    <div class="container">
        <div class="text-center mb-5">
            <h2 class="display-5 fw-bold">Technical Skills</h2>
            <div class="divider bg-primary mx-auto" style="height: 4px; width: 80px;"></div>
            <p class="lead mt-3">Technologies I work with</p>
        </div>
        
        <div class="row">
            <div class="col-lg-6 mb-4">
                <h5 class="mb-3">Frontend Skills</h5>
                
                <div class="mb-3">
                    <div class="d-flex justify-content-between mb-1">
                        <span>HTML5 & CSS3</span>
                        <span>95%</span>
                    </div>
                    <div class="progress" style="height: 10px;">
                        <div class="progress-bar bg-primary" style="width: 95%"></div>
                    </div>
                </div>
                
                <div class="mb-3">
                    <div class="d-flex justify-content-between mb-1">
                        <span>JavaScript (ES6+)</span>
                        <span>90%</span>
                    </div>
                    <div class="progress" style="height: 10px;">
                        <div class="progress-bar bg-success" style="width: 90%"></div>
                    </div>
                </div>
                
                <div class="mb-3">
                    <div class="d-flex justify-content-between mb-1">
                        <span>React.js</span>
                        <span>85%</span>
                    </div>
                    <div class="progress" style="height: 10px;">
                        <div class="progress-bar bg-info" style="width: 85%"></div>
                    </div>
                </div>
                
                <div class="mb-3">
                    <div class="d-flex justify-content-between mb-1">
                        <span>Bootstrap & Tailwind</span>
                        <span>88%</span>
                    </div>
                    <div class="progress" style="height: 10px;">
                        <div class="progress-bar bg-warning" style="width: 88%"></div>
                    </div>
                </div>
            </div>
            
            <div class="col-lg-6 mb-4">
                <h5 class="mb-3">Backend Skills</h5>
                
                <div class="mb-3">
                    <div class="d-flex justify-content-between mb-1">
                        <span>Node.js</span>
                        <span>85%</span>
                    </div>
                    <div class="progress" style="height: 10px;">
                        <div class="progress-bar bg-danger" style="width: 85%"></div>
                    </div>
                </div>
                
                <div class="mb-3">
                    <div class="d-flex justify-content-between mb-1">
                        <span>Express.js</span>
                        <span>80%</span>
                    </div>
                    <div class="progress" style="height: 10px;">
                        <div class="progress-bar bg-dark" style="width: 80%"></div>
                    </div>
                </div>
                
                <div class="mb-3">
                    <div class="d-flex justify-content-between mb-1">
                        <span>MongoDB</span>
                        <span>75%</span>
                    </div>
                    <div class="progress" style="height: 10px;">
                        <div class="progress-bar bg-secondary" style="width: 75%"></div>
                    </div>
                </div>
                
                <div class="mb-3">
                    <div class="d-flex justify-content-between mb-1">
                        <span>REST APIs</span>
                        <span>82%</span>
                    </div>
                    <div class="progress" style="height: 10px;">
                        <div class="progress-bar bg-primary" style="width: 82%"></div>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- Other Skills -->
        <div class="row mt-4">
            <div class="col-12">
                <h5 class="mb-3">Other Technologies</h5>
                <div class="d-flex flex-wrap gap-2">
                    <span class="badge bg-primary p-2">Git</span>
                    <span class="badge bg-success p-2">GitHub</span>
                    <span class="badge bg-info p-2">VS Code</span>
                    <span class="badge bg-warning text-dark p-2">npm</span>
                    <span class="badge bg-danger p-2">Webpack</span>
                    <span class="badge bg-dark p-2">Postman</span>
                    <span class="badge bg-secondary p-2">Figma</span>
                    <span class="badge bg-primary p-2">Jest</span>
                    <span class="badge bg-success p-2">Docker</span>
                    <span class="badge bg-info p-2">Firebase</span>
                </div>
            </div>
        </div>
    </div>
</section>
```

### Step 6: Projects Gallery

Create a projects section with cards and modals:

```html
<!-- Projects Section -->
<section id="projects" class="py-5 bg-light">
    <div class="container">
        <div class="text-center mb-5">
            <h2 class="display-5 fw-bold">Featured Projects</h2>
            <div class="divider bg-primary mx-auto" style="height: 4px; width: 80px;"></div>
            <p class="lead mt-3">Some of my recent work</p>
        </div>
        
        <div class="row g-4">
            <!-- Project 1 -->
            <div class="col-md-6 col-lg-4">
                <div class="card h-100 shadow-sm project-card">
                    <img src="images/project1.jpg" class="card-img-top" alt="E-commerce Platform">
                    <div class="card-body">
                        <h5 class="card-title">E-commerce Platform</h5>
                        <p class="card-text">
                            Full-stack e-commerce solution with user authentication, 
                            payment integration, and admin dashboard.
                        </p>
                        <div class="mb-3">
                            <span class="badge bg-primary">React</span>
                            <span class="badge bg-success">Node.js</span>
                            <span class="badge bg-info">MongoDB</span>
                            <span class="badge bg-warning text-dark">Stripe</span>
                        </div>
                        <div class="d-flex gap-2">
                            <button class="btn btn-primary btn-sm" data-bs-toggle="modal" 
                                    data-bs-target="#project1Modal">
                                <i class="fas fa-eye me-1"></i>View Details
                            </button>
                            <a href="#" class="btn btn-outline-primary btn-sm">
                                <i class="fas fa-external-link-alt me-1"></i>Live Demo
                            </a>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Project 2 -->
            <div class="col-md-6 col-lg-4">
                <div class="card h-100 shadow-sm project-card">
                    <img src="images/project2.jpg" class="card-img-top" alt="Task Management App">
                    <div class="card-body">
                        <h5 class="card-title">Task Management App</h5>
                        <p class="card-text">
                            Collaborative task management application with real-time updates, 
                            drag-and-drop functionality, and team collaboration features.
                        </p>
                        <div class="mb-3">
                            <span class="badge bg-primary">Vue.js</span>
                            <span class="badge bg-success">Express</span>
                            <span class="badge bg-info">Socket.io</span>
                            <span class="badge bg-danger">PostgreSQL</span>
                        </div>
                        <div class="d-flex gap-2">
                            <button class="btn btn-primary btn-sm" data-bs-toggle="modal" 
                                    data-bs-target="#project2Modal">
                                <i class="fas fa-eye me-1"></i>View Details
                            </button>
                            <a href="#" class="btn btn-outline-primary btn-sm">
                                <i class="fas fa-external-link-alt me-1"></i>Live Demo
                            </a>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Project 3 -->
            <div class="col-md-6 col-lg-4">
                <div class="card h-100 shadow-sm project-card">
                    <img src="images/project3.jpg" class="card-img-top" alt="Weather Dashboard">
                    <div class="card-body">
                        <h5 class="card-title">Weather Dashboard</h5>
                        <p class="card-text">
                            Real-time weather application with location-based forecasts, 
                            interactive maps, and detailed weather analytics.
                        </p>
                        <div class="mb-3">
                            <span class="badge bg-primary">JavaScript</span>
                            <span class="badge bg-success">API Integration</span>
                            <span class="badge bg-info">Chart.js</span>
                            <span class="badge bg-warning text-dark">Bootstrap</span>
                        </div>
                        <div class="d-flex gap-2">
                            <button class="btn btn-primary btn-sm" data-bs-toggle="modal" 
                                    data-bs-target="#project3Modal">
                                <i class="fas fa-eye me-1"></i>View Details
                            </button>
                            <a href="#" class="btn btn-outline-primary btn-sm">
                                <i class="fas fa-external-link-alt me-1"></i>Live Demo
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- Project Modals -->
<!-- Project 1 Modal -->
<div class="modal fade" id="project1Modal" tabindex="-1">
    <div class="modal-dialog modal-lg">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">E-commerce Platform</h5>
                <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
            </div>
            <div class="modal-body">
                <img src="images/project1.jpg" class="img-fluid mb-3" alt="E-commerce Platform">
                <h6>Project Overview</h6>
                <p>A comprehensive e-commerce platform built with modern web technologies. 
                   Features include user authentication, product catalog, shopping cart, 
                   payment processing, and admin dashboard.</p>
                
                <h6>Key Features</h6>
                <ul>
                    <li>User registration and authentication</li>
                    <li>Product search and filtering</li>
                    <li>Shopping cart and wishlist</li>
                    <li>Secure payment integration with Stripe</li>
                    <li>Order tracking and history</li>
                    <li>Admin dashboard for product management</li>
                </ul>
                
                <h6>Technologies Used</h6>
                <div class="d-flex flex-wrap gap-2">
                    <span class="badge bg-primary">React</span>
                    <span class="badge bg-success">Node.js</span>
                    <span class="badge bg-info">MongoDB</span>
                    <span class="badge bg-warning text-dark">Express</span>
                    <span class="badge bg-danger">Stripe API</span>
                    <span class="badge bg-dark">JWT</span>
                </div>
            </div>
            <div class="modal-footer">
                <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
                <a href="#" class="btn btn-primary">View Live Project</a>
            </div>
        </div>
    </div>
</div>

<!-- Add similar modals for Project 2 and Project 3 -->
```

### Step 7: Contact Section

Create a functional contact form:

```html
<!-- Contact Section -->
<section id="contact" class="py-5">
    <div class="container">
        <div class="text-center mb-5">
            <h2 class="display-5 fw-bold">Get In Touch</h2>
            <div class="divider bg-primary mx-auto" style="height: 4px; width: 80px;"></div>
            <p class="lead mt-3">Let's discuss your next project</p>
        </div>
        
        <div class="row">
            <div class="col-lg-6 mb-4">
                <div class="card shadow">
                    <div class="card-body p-4">
                        <h5 class="card-title mb-4">Send Me a Message</h5>
                        <form id="contactForm">
                            <div class="mb-3">
                                <label for="name" class="form-label">Your Name</label>
                                <input type="text" class="form-control" id="name" required>
                            </div>
                            
                            <div class="mb-3">
                                <label for="email" class="form-label">Email Address</label>
                                <input type="email" class="form-control" id="email" required>
                            </div>
                            
                            <div class="mb-3">
                                <label for="subject" class="form-label">Subject</label>
                                <input type="text" class="form-control" id="subject" required>
                            </div>
                            
                            <div class="mb-3">
                                <label for="message" class="form-label">Message</label>
                                <textarea class="form-control" id="message" rows="5" required></textarea>
                            </div>
                            
                            <button type="submit" class="btn btn-primary w-100">
                                <i class="fas fa-paper-plane me-2"></i>Send Message
                            </button>
                        </form>
                    </div>
                </div>
            </div>
            
            <div class="col-lg-6 mb-4">
                <div class="card shadow h-100">
                    <div class="card-body p-4">
                        <h5 class="card-title mb-4">Contact Information</h5>
                        
                        <div class="contact-info mb-4">
                            <div class="d-flex align-items-center mb-3">
                                <div class="contact-icon bg-primary text-white rounded-circle me-3"
                                     style="width: 50px; height: 50px; display: flex; align-items: center; justify-content: center;">
                                    <i class="fas fa-envelope"></i>
                                </div>
                                <div>
                                    <h6 class="mb-0">Email</h6>
                                    <p class="mb-0">your.email@example.com</p>
                                </div>
                            </div>
                            
                            <div class="d-flex align-items-center mb-3">
                                <div class="contact-icon bg-success text-white rounded-circle me-3"
                                     style="width: 50px; height: 50px; display: flex; align-items: center; justify-content: center;">
                                    <i class="fas fa-phone"></i>
                                </div>
                                <div>
                                    <h6 class="mb-0">Phone</h6>
                                    <p class="mb-0">+1 (555) 123-4567</p>
                                </div>
                            </div>
                            
                            <div class="d-flex align-items-center mb-3">
                                <div class="contact-icon bg-info text-white rounded-circle me-3"
                                     style="width: 50px; height: 50px; display: flex; align-items: center; justify-content: center;">
                                    <i class="fas fa-map-marker-alt"></i>
                                </div>
                                <div>
                                    <h6 class="mb-0">Location</h6>
                                    <p class="mb-0">San Francisco, CA</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="social-links">
                            <h6 class="mb-3">Connect With Me</h6>
                            <div class="d-flex gap-3">
                                <a href="#" class="btn btn-outline-primary btn-sm">
                                    <i class="fab fa-github me-1"></i>GitHub
                                </a>
                                <a href="#" class="btn btn-outline-primary btn-sm">
                                    <i class="fab fa-linkedin me-1"></i>LinkedIn
                                </a>
                                <a href="#" class="btn btn-outline-primary btn-sm">
                                    <i class="fab fa-twitter me-1"></i>Twitter
                                </a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>
```

### Step 8: Footer

Add a professional footer:

```html
<!-- Footer -->
<footer class="bg-dark text-white py-4">
    <div class="container">
        <div class="row">
            <div class="col-md-6">
                <h5>Your Name</h5>
                <p class="mb-0">Full Stack Developer</p>
                <p class="mb-0">Creating amazing web experiences</p>
            </div>
            <div class="col-md-6 text-md-end">
                <p class="mb-0">&copy; 2024 Your Name. All rights reserved.</p>
                <div class="mt-2">
                    <a href="#" class="text-white me-3">
                        <i class="fab fa-github"></i>
                    </a>
                    <a href="#" class="text-white me-3">
                        <i class="fab fa-linkedin"></i>
                    </a>
                    <a href="#" class="text-white me-3">
                        <i class="fab fa-twitter"></i>
                    </a>
                    <a href="#" class="text-white">
                        <i class="fas fa-envelope"></i>
                    </a>
                </div>
            </div>
        </div>
    </div>
</footer>
```

---

## 🎨 Custom CSS Styling

Create `css/custom.css` for personal branding:

```css
/* Custom CSS for Portfolio Website */

/* Import Google Fonts */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');

/* Global Styles */
body {
    font-family: 'Inter', sans-serif;
    scroll-behavior: smooth;
}

/* Hero Section */
.hero-section {
    min-height: 100vh;
    display: flex;
    align-items: center;
}

.hero-image img {
    border: 5px solid rgba(255, 255, 255, 0.1);
    transition: transform 0.3s ease;
}

.hero-image img:hover {
    transform: scale(1.05);
}

/* Navigation */
.navbar {
    transition: all 0.3s ease;
    backdrop-filter: blur(10px);
}

.navbar-brand {
    font-size: 1.5rem;
}

.navbar-nav .nav-link {
    transition: color 0.3s ease;
}

.navbar-nav .nav-link:hover {
    color: #ffd700 !important;
}

/* Cards */
.card {
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    border: none;
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
}

.project-card {
    overflow: hidden;
}

.project-card img {
    transition: transform 0.3s ease;
}

.project-card:hover img {
    transform: scale(1.1);
}

/* Progress Bars */
.progress {
    background-color: rgba(0, 0, 0, 0.1);
}

.progress-bar {
    transition: width 1.5s ease;
}

/* Contact Form */
.form-control:focus {
    border-color: #007bff;
    box-shadow: 0 0 0 0.2rem rgba(0, 123, 255, 0.25);
}

/* Buttons */
.btn {
    transition: all 0.3s ease;
}

.btn:hover {
    transform: translateY(-2px);
}

/* Badges */
.badge {
    font-size: 0.75rem;
}

/* Animations */
@keyframes fadeInUp {
    from {
        opacity: 0;
        transform: translateY(30px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.fade-in-up {
    animation: fadeInUp 0.6s ease;
}

/* Responsive adjustments */
@media (max-width: 768px) {
    .hero-section {
        text-align: center;
    }
    
    .hero-section .display-4 {
        font-size: 2.5rem;
    }
    
    .hero-image {
        margin-top: 2rem;
    }
}

/* Smooth scroll offset for fixed navbar */
html {
    scroll-padding-top: 80px;
}

/* Custom scrollbar */
::-webkit-scrollbar {
    width: 10px;
}

::-webkit-scrollbar-track {
    background: #f1f1f1;
}

::-webkit-scrollbar-thumb {
    background: #007bff;
    border-radius: 5px;
}

::-webkit-scrollbar-thumb:hover {
    background: #0056b3;
}
```

---

## ⚡ JavaScript Functionality

Create `js/custom.js` for interactive features:

```javascript
// Custom JavaScript for Portfolio Website

document.addEventListener('DOMContentLoaded', function() {
    // Initialize tooltips
    var tooltipTriggerList = [].slice.call(document.querySelectorAll('[data-bs-toggle="tooltip"]'));
    var tooltipList = tooltipTriggerList.map(function (tooltipTriggerEl) {
        return new bootstrap.Tooltip(tooltipTriggerEl);
    });

    // Smooth scrolling for navigation links
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function (e) {
            e.preventDefault();
            const target = document.querySelector(this.getAttribute('href'));
            if (target) {
                target.scrollIntoView({
                    behavior: 'smooth',
                    block: 'start'
                });
            }
        });
    });

    // Navbar background on scroll
    window.addEventListener('scroll', function() {
        const navbar = document.querySelector('.navbar');
        if (window.scrollY > 50) {
            navbar.style.backgroundColor = 'rgba(0, 123, 255, 0.95)';
        } else {
            navbar.style.backgroundColor = '';
        }
    });

    // Animate progress bars when in viewport
    const progressBars = document.querySelectorAll('.progress-bar');
    const animateProgressBars = () => {
        progressBars.forEach(bar => {
            const rect = bar.getBoundingClientRect();
            if (rect.top < window.innerHeight && rect.bottom > 0) {
                const width = bar.style.width;
                bar.style.width = '0';
                setTimeout(() => {
                    bar.style.width = width;
                }, 100);
            }
        });
    };

    // Initial check and scroll listener
    animateProgressBars();
    window.addEventListener('scroll', animateProgressBars);

    // Contact form submission
    const contactForm = document.getElementById('contactForm');
    if (contactForm) {
        contactForm.addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Get form data
            const formData = {
                name: document.getElementById('name').value,
                email: document.getElementById('email').value,
                subject: document.getElementById('subject').value,
                message: document.getElementById('message').value
            };

            // Here you would normally send the data to a server
            // For now, we'll just show a success message
            alert('Thank you for your message! I will get back to you soon.');
            
            // Reset form
            contactForm.reset();
        });
    }

    // Add fade-in animation to elements
    const observerOptions = {
        threshold: 0.1,
        rootMargin: '0px 0px -50px 0px'
    };

    const observer = new IntersectionObserver(function(entries) {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                entry.target.classList.add('fade-in-up');
            }
        });
    }, observerOptions);

    // Observe all sections
    document.querySelectorAll('section').forEach(section => {
        observer.observe(section);
    });
});
```

---

## 🚀 Deployment Instructions

### Option 1: GitHub Pages (Free)
1. Push your code to GitHub
2. Go to repository Settings → Pages
3. Select main branch and save
4. Your site will be live at `https://username.github.io/repository-name`

### Option 2: Netlify (Free)
1. Sign up at Netlify.com
2. Connect your GitHub repository
3. Configure build settings (if needed)
4. Deploy!

### Option 3: Vercel (Free)
1. Sign up at Vercel.com
2. Import your GitHub repository
3. Deploy with one click

---

## ✅ Project Checklist

### HTML Structure:
- [ ] Semantic HTML5 elements used throughout
- [ ] Proper meta tags and viewport settings
- [ ] Accessible form labels and ARIA attributes
- [ ] Clean, well-organized code structure

### Bootstrap Implementation:
- [ ] Responsive navigation with mobile menu
- [ ] Bootstrap grid system used for layouts
- [ ] Bootstrap components (cards, modals, alerts)
- [ ] Bootstrap utilities for spacing and styling

### Features:
- [ ] Hero section with call-to-action buttons
- [ ] About section with cards and badges
- [ ] Skills section with progress bars
- [ ] Projects gallery with modal popups
- [ ] Contact form with validation
- [ ] Smooth scrolling navigation
- [ ] Interactive tooltips and popovers

### Responsiveness:
- [ ] Mobile-first design approach
- [ ] Responsive breakpoints implemented
- [ ] Layout works on all device sizes
- [ ] Touch-friendly interface elements

### Styling:
- [ ] Custom CSS for personal branding
- [ ] Consistent color scheme and typography
- [ ] Smooth transitions and hover effects
- [ ] Professional, modern design

### Functionality:
- [ ] Smooth scrolling between sections
- [ ] Interactive form handling
- [ ] Modal popups for project details
- [ ] Responsive navigation menu
- [ ] Progress bar animations

### Final Touches:
- [ ] Cross-browser compatibility tested
- [ ] Performance optimization
- [ ] SEO-friendly meta tags
- [ ] Deployment-ready code

---

## 🎉 Congratulations!

You've successfully built a professional, responsive portfolio website using Bootstrap! This project demonstrates:

✅ **Strong HTML5 foundation** with semantic markup  
✅ **Advanced CSS skills** with custom styling  
✅ **Bootstrap mastery** with components and utilities  
✅ **Responsive design** across all devices  
✅ **Interactive features** with JavaScript  
✅ **Professional portfolio** ready to showcase your work  

This portfolio serves as both a learning project and a real-world example of your web development skills. You can customize it further, add more projects, and use it to impress potential employers or clients!

---

## 🚀 What's Next?

Continue your MERN journey by moving to **Week 4: JavaScript (Part 1)**, where you'll dive deep into JavaScript fundamentals, functions, arrays, objects, and DOM manipulation!
