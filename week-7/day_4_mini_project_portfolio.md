# Day 4: Mini Project - Portfolio Website

## Project Overview

Today we'll build a complete portfolio website using all the React concepts we've learned this week. This project will showcase your skills in routing, forms, controlled components, useEffect, and API integration.

## Project Features

- **Personal introduction** on the home page
- **Projects showcase** with detailed project pages
- **Skills section** with categorized technologies
- **Contact form** with validation
- **Multiple pages** with routing
- **Responsive design** for all devices
- **Smooth animations** and transitions

## Project Structure

```
portfolio-app/
├── src/
│   ├── components/
│   │   ├── common/
│   │   │   ├── Header.jsx
│   │   │   ├── Footer.jsx
│   │   │   └── LoadingSpinner.jsx
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── Projects.jsx
│   │   │   ├── ProjectDetail.jsx
│   │   │   ├── Skills.jsx
│   │   │   ├── Contact.jsx
│   │   │   └── About.jsx
│   │   └── ui/
│   │       ├── Button.jsx
│   │       ├── Card.jsx
│   │       └── Input.jsx
│   ├── data/
│   │   ├── projects.js
│   │   └── skills.js
│   ├── hooks/
│   │   ├── useApi.js
│   │   └── useForm.js
│   ├── styles/
│   │   └── global.css
│   ├── App.jsx
│   └── main.jsx
├── public/
└── package.json
```

## Step 1: Project Setup

### Create React App
```bash
npx create-react-app portfolio-app
cd portfolio-app
npm install react-router-dom axios
```

### Basic App Structure
```jsx
// src/main.jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom';
import App from './App';
import './styles/global.css';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>
);
```

```jsx
// src/App.jsx
import { Routes, Route } from 'react-router-dom';
import Header from './components/common/Header';
import Footer from './components/common/Footer';
import Home from './components/pages/Home';
import Projects from './components/pages/Projects';
import ProjectDetail from './components/pages/ProjectDetail';
import Skills from './components/pages/Skills';
import Contact from './components/pages/Contact';
import About from './components/pages/About';

function App() {
  return (
    <div className="app">
      <Header />
      <main className="main-content">
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/projects" element={<Projects />} />
          <Route path="/projects/:id" element={<ProjectDetail />} />
          <Route path="/skills" element={<Skills />} />
          <Route path="/contact" element={<Contact />} />
          <Route path="/about" element={<About />} />
        </Routes>
      </main>
      <Footer />
    </div>
  );
}

export default App;
```

## Step 2: Data Setup

### Projects Data
```jsx
// src/data/projects.js
export const projects = [
  {
    id: 1,
    title: "E-Commerce Platform",
    description: "A full-stack e-commerce solution with React and Node.js",
    image: "https://via.placeholder.com/400x300",
    technologies: ["React", "Node.js", "MongoDB", "Express"],
    features: [
      "User authentication",
      "Product catalog",
      "Shopping cart",
      "Payment integration"
    ],
    githubUrl: "https://github.com/username/ecommerce",
    liveUrl: "https://ecommerce-demo.com",
    category: "Full Stack"
  },
  {
    id: 2,
    title: "Task Management App",
    description: "A collaborative task management tool with real-time updates",
    image: "https://via.placeholder.com/400x300",
    technologies: ["React", "Firebase", "Material-UI"],
    features: [
      "Real-time collaboration",
      "Drag and drop",
      "Team management",
      "Progress tracking"
    ],
    githubUrl: "https://github.com/username/task-app",
    liveUrl: "https://task-app-demo.com",
    category: "Frontend"
  },
  {
    id: 3,
    title: "Weather Dashboard",
    description: "A weather application with location-based forecasts",
    image: "https://via.placeholder.com/400x300",
    technologies: ["React", "API Integration", "Chart.js"],
    features: [
      "Location search",
      "7-day forecast",
      "Weather maps",
      "Temperature graphs"
    ],
    githubUrl: "https://github.com/username/weather-app",
    liveUrl: "https://weather-app-demo.com",
    category: "Frontend"
  }
];
```

### Skills Data
```jsx
// src/data/skills.js
export const skills = {
  "Frontend": [
    { name: "React", level: 90, icon: "⚛️" },
    { name: "JavaScript", level: 85, icon: "📜" },
    { name: "HTML/CSS", level: 90, icon: "🎨" },
    { name: "TypeScript", level: 75, icon: "📘" }
  ],
  "Backend": [
    { name: "Node.js", level: 80, icon: "🟢" },
    { name: "Express.js", level: 75, icon: "🚂" },
    { name: "MongoDB", level: 70, icon: "🍃" },
    { name: "REST APIs", level: 85, icon: "🔌" }
  ],
  "Tools": [
    { name: "Git", level: 85, icon: "📦" },
    { name: "VS Code", level: 90, icon: "💻" },
    { name: "npm/yarn", level: 80, icon: "📦" },
    { name: "Chrome DevTools", level: 85, icon: "🔧" }
  ]
};
```

## Step 3: Common Components

### Header Component
```jsx
// src/components/common/Header.jsx
import { useState } from 'react';
import { Link, useLocation } from 'react-router-dom';
import './Header.css';

function Header() {
  const [isMenuOpen, setIsMenuOpen] = useState(false);
  const location = useLocation();

  const navItems = [
    { path: '/', label: 'Home' },
    { path: '/about', label: 'About' },
    { path: '/projects', label: 'Projects' },
    { path: '/skills', label: 'Skills' },
    { path: '/contact', label: 'Contact' }
  ];

  return (
    <header className="header">
      <div className="container">
        <Link to="/" className="logo">
          Portfolio
        </Link>
        
        <nav className={`nav ${isMenuOpen ? 'nav-open' : ''}`}>
          {navItems.map(item => (
            <Link
              key={item.path}
              to={item.path}
              className={`nav-link ${location.pathname === item.path ? 'active' : ''}`}
              onClick={() => setIsMenuOpen(false)}
            >
              {item.label}
            </Link>
          ))}
        </nav>
        
        <button 
          className="menu-toggle"
          onClick={() => setIsMenuOpen(!isMenuOpen)}
        >
          {isMenuOpen ? '✕' : '☰'}
        </button>
      </div>
    </header>
  );
}

export default Header;
```

```css
/* src/components/common/Header.css */
.header {
  background: #fff;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  position: sticky;
  top: 0;
  z-index: 100;
}

.header .container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

.logo {
  font-size: 1.5rem;
  font-weight: bold;
  color: #333;
  text-decoration: none;
}

.nav {
  display: flex;
  gap: 2rem;
}

.nav-link {
  color: #666;
  text-decoration: none;
  font-weight: 500;
  transition: color 0.3s;
}

.nav-link:hover,
.nav-link.active {
  color: #007bff;
}

.menu-toggle {
  display: none;
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
}

@media (max-width: 768px) {
  .menu-toggle {
    display: block;
  }
  
  .nav {
    position: fixed;
    top: 60px;
    left: 0;
    right: 0;
    background: white;
    flex-direction: column;
    padding: 2rem;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    transform: translateY(-100%);
    transition: transform 0.3s;
  }
  
  .nav-open {
    transform: translateY(0);
  }
}
```

### Footer Component
```jsx
// src/components/common/Footer.jsx
import './Footer.css';

function Footer() {
  return (
    <footer className="footer">
      <div className="container">
        <div className="footer-content">
          <div className="footer-section">
            <h3>Portfolio</h3>
            <p>Building amazing web experiences with modern technologies.</p>
          </div>
          
          <div className="footer-section">
            <h4>Quick Links</h4>
            <ul>
              <li><a href="/">Home</a></li>
              <li><a href="/projects">Projects</a></li>
              <li><a href="/contact">Contact</a></li>
            </ul>
          </div>
          
          <div className="footer-section">
            <h4>Connect</h4>
            <div className="social-links">
              <a href="https://github.com" target="_blank" rel="noopener noreferrer">
                GitHub
              </a>
              <a href="https://linkedin.com" target="_blank" rel="noopener noreferrer">
                LinkedIn
              </a>
              <a href="mailto:contact@example.com">
                Email
              </a>
            </div>
          </div>
        </div>
        
        <div className="footer-bottom">
          <p>&copy; 2024 Portfolio. All rights reserved.</p>
        </div>
      </div>
    </footer>
  );
}

export default Footer;
```

## Step 4: Page Components

### Home Page
```jsx
// src/components/pages/Home.jsx
import { Link } from 'react-router-dom';
import { projects } from '../../data/projects';
import './Home.css';

function Home() {
  const featuredProjects = projects.slice(0, 3);

  return (
    <div className="home">
      <section className="hero">
        <div className="container">
          <div className="hero-content">
            <h1>Hi, I'm John Doe</h1>
            <h2>Full Stack Developer</h2>
            <p>
              Passionate about creating beautiful, functional web applications 
              that solve real-world problems. Specializing in React, Node.js, and modern web technologies.
            </p>
            <div className="hero-buttons">
              <Link to="/projects" className="btn btn-primary">
                View My Work
              </Link>
              <Link to="/contact" className="btn btn-secondary">
                Get In Touch
              </Link>
            </div>
          </div>
        </div>
      </section>

      <section className="featured-projects">
        <div className="container">
          <h2>Featured Projects</h2>
          <div className="projects-grid">
            {featuredProjects.map(project => (
              <div key={project.id} className="project-card">
                <img src={project.image} alt={project.title} />
                <div className="project-info">
                  <h3>{project.title}</h3>
                  <p>{project.description}</p>
                  <Link to={`/projects/${project.id}`} className="btn">
                    View Details
                  </Link>
                </div>
              </div>
            ))}
          </div>
          <div className="text-center">
            <Link to="/projects" className="btn btn-outline">
              View All Projects
            </Link>
          </div>
        </div>
      </section>

      <section className="about-preview">
        <div className="container">
          <h2>About Me</h2>
          <div className="about-content">
            <div className="about-text">
              <p>
                I'm a passionate full-stack developer with expertise in building 
                modern web applications. With a strong foundation in JavaScript, 
                React, and Node.js, I create scalable and efficient solutions.
              </p>
              <p>
                When I'm not coding, you can find me exploring new technologies, 
                contributing to open-source projects, or sharing knowledge through 
                technical writing.
              </p>
              <Link to="/about" className="btn btn-primary">
                Learn More About Me
              </Link>
            </div>
            <div className="skills-preview">
              <h3>Core Skills</h3>
              <div className="skill-tags">
                <span className="skill-tag">React</span>
                <span className="skill-tag">JavaScript</span>
                <span className="skill-tag">Node.js</span>
                <span className="skill-tag">MongoDB</span>
                <span className="skill-tag">CSS</span>
                <span className="skill-tag">Git</span>
              </div>
            </div>
          </div>
        </div>
      </section>
    </div>
  );
}

export default Home;
```

### Projects Page
```jsx
// src/components/pages/Projects.jsx
import { useState } from 'react';
import { Link } from 'react-router-dom';
import { projects } from '../../data/projects';
import './Projects.css';

function Projects() {
  const [filter, setFilter] = useState('All');
  
  const categories = ['All', ...new Set(projects.map(p => p.category))];
  
  const filteredProjects = filter === 'All' 
    ? projects 
    : projects.filter(p => p.category === filter);

  return (
    <div className="projects-page">
      <div className="container">
        <h1>My Projects</h1>
        <p className="page-description">
          A collection of my recent work and personal projects
        </p>
        
        <div className="filter-buttons">
          {categories.map(category => (
            <button
              key={category}
              className={`filter-btn ${filter === category ? 'active' : ''}`}
              onClick={() => setFilter(category)}
            >
              {category}
            </button>
          ))}
        </div>
        
        <div className="projects-grid">
          {filteredProjects.map(project => (
            <div key={project.id} className="project-card">
              <div className="project-image">
                <img src={project.image} alt={project.title} />
                <div className="project-overlay">
                  <div className="project-links">
                    <a 
                      href={project.githubUrl} 
                      target="_blank" 
                      rel="noopener noreferrer"
                      className="btn btn-outline"
                    >
                      GitHub
                    </a>
                    <a 
                      href={project.liveUrl} 
                      target="_blank" 
                      rel="noopener noreferrer"
                      className="btn btn-primary"
                    >
                      Live Demo
                    </a>
                  </div>
                </div>
              </div>
              
              <div className="project-content">
                <span className="project-category">{project.category}</span>
                <h3>{project.title}</h3>
                <p>{project.description}</p>
                
                <div className="project-technologies">
                  {project.technologies.map(tech => (
                    <span key={tech} className="tech-tag">
                      {tech}
                    </span>
                  ))}
                </div>
                
                <Link to={`/projects/${project.id}`} className="btn btn-text">
                  View Details →
                </Link>
              </div>
            </div>
          ))}
        </div>
        
        {filteredProjects.length === 0 && (
          <div className="no-projects">
            <p>No projects found in this category.</p>
          </div>
        )}
      </div>
    </div>
  );
}

export default Projects;
```

### Project Detail Page
```jsx
// src/components/pages/ProjectDetail.jsx
import { useParams, Link } from 'react-router-dom';
import { projects } from '../../data/projects';
import './ProjectDetail.css';

function ProjectDetail() {
  const { id } = useParams();
  const project = projects.find(p => p.id === parseInt(id));

  if (!project) {
    return (
      <div className="project-detail">
        <div className="container">
          <h1>Project Not Found</h1>
          <p>The project you're looking for doesn't exist.</p>
          <Link to="/projects" className="btn btn-primary">
            Back to Projects
          </Link>
        </div>
      </div>
    );
  }

  return (
    <div className="project-detail">
      <div className="container">
        <Link to="/projects" className="back-link">
          ← Back to Projects
        </Link>
        
        <div className="project-header">
          <div className="project-image">
            <img src={project.image} alt={project.title} />
          </div>
          
          <div className="project-info">
            <span className="project-category">{project.category}</span>
            <h1>{project.title}</h1>
            <p className="project-description">{project.description}</p>
            
            <div className="project-links">
              <a 
                href={project.githubUrl} 
                target="_blank" 
                rel="noopener noreferrer"
                className="btn btn-outline"
              >
                View on GitHub
              </a>
              <a 
                href={project.liveUrl} 
                target="_blank" 
                rel="noopener noreferrer"
                className="btn btn-primary"
              >
                Live Demo
              </a>
            </div>
          </div>
        </div>
        
        <div className="project-content">
          <section className="project-section">
            <h2>Technologies Used</h2>
            <div className="technologies-grid">
              {project.technologies.map(tech => (
                <div key={tech} className="tech-card">
                  <h3>{tech}</h3>
                </div>
              ))}
            </div>
          </section>
          
          <section className="project-section">
            <h2>Key Features</h2>
            <ul className="features-list">
              {project.features.map((feature, index) => (
                <li key={index}>{feature}</li>
              ))}
            </ul>
          </section>
          
          <section className="project-section">
            <h2>Project Overview</h2>
            <p>
              This project demonstrates my ability to build comprehensive web applications 
              using modern technologies. The implementation focuses on clean code, 
              responsive design, and optimal user experience.
            </p>
            <p>
              Key challenges addressed include state management, API integration, 
              and creating intuitive user interfaces. The project follows best practices 
              for code organization and maintainability.
            </p>
          </section>
        </div>
      </div>
    </div>
  );
}

export default ProjectDetail;
```

### Contact Page with Form
```jsx
// src/components/pages/Contact.jsx
import { useState } from 'react';
import useForm from '../../hooks/useForm';
import './Contact.css';

function Contact() {
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [submitMessage, setSubmitMessage] = useState('');

  const validateForm = (values) => {
    const errors = {};
    
    if (!values.name.trim()) {
      errors.name = 'Name is required';
    }
    
    if (!values.email.trim()) {
      errors.email = 'Email is required';
    } else if (!/\S+@\S+\.\S+/.test(values.email)) {
      errors.email = 'Email is invalid';
    }
    
    if (!values.subject.trim()) {
      errors.subject = 'Subject is required';
    }
    
    if (!values.message.trim()) {
      errors.message = 'Message is required';
    } else if (values.message.length < 10) {
      errors.message = 'Message must be at least 10 characters';
    }
    
    return errors;
  };

  const { values, errors, handleChange, handleSubmit } = useForm(
    {
      name: '',
      email: '',
      subject: '',
      message: ''
    },
    validateForm
  );

  const submitForm = async (formData) => {
    setIsSubmitting(true);
    setSubmitMessage('');
    
    try {
      // Simulate API call
      await new Promise(resolve => setTimeout(resolve, 1000));
      
      console.log('Form submitted:', formData);
      setSubmitMessage('Thank you for your message! I\'ll get back to you soon.');
      
      // Reset form
      values.name = '';
      values.email = '';
      values.subject = '';
      values.message = '';
    } catch (error) {
      setSubmitMessage('Error sending message. Please try again.');
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <div className="contact-page">
      <div className="container">
        <h1>Contact Me</h1>
        <p className="page-description">
          I'd love to hear from you! Whether you have a question, feedback, or just want to connect.
        </p>
        
        <div className="contact-content">
          <div className="contact-info">
            <h2>Get in Touch</h2>
            <div className="contact-methods">
              <div className="contact-method">
                <h3>📧 Email</h3>
                <p>john.doe@example.com</p>
              </div>
              
              <div className="contact-method">
                <h3>📱 Phone</h3>
                <p>+1 (555) 123-4567</p>
              </div>
              
              <div className="contact-method">
                <h3>📍 Location</h3>
                <p>San Francisco, CA</p>
              </div>
              
              <div className="contact-method">
                <h3>🔗 Social</h3>
                <div className="social-links">
                  <a href="https://github.com" target="_blank" rel="noopener noreferrer">
                    GitHub
                  </a>
                  <a href="https://linkedin.com" target="_blank" rel="noopener noreferrer">
                    LinkedIn
                  </a>
                  <a href="https://twitter.com" target="_blank" rel="noopener noreferrer">
                    Twitter
                  </a>
                </div>
              </div>
            </div>
          </div>
          
          <div className="contact-form">
            <h2>Send a Message</h2>
            
            <form onSubmit={handleSubmit(submitForm)}>
              <div className="form-group">
                <label htmlFor="name">Name *</label>
                <input
                  type="text"
                  id="name"
                  name="name"
                  value={values.name}
                  onChange={handleChange}
                  className={errors.name ? 'error' : ''}
                />
                {errors.name && <span className="error-message">{errors.name}</span>}
              </div>
              
              <div className="form-group">
                <label htmlFor="email">Email *</label>
                <input
                  type="email"
                  id="email"
                  name="email"
                  value={values.email}
                  onChange={handleChange}
                  className={errors.email ? 'error' : ''}
                />
                {errors.email && <span className="error-message">{errors.email}</span>}
              </div>
              
              <div className="form-group">
                <label htmlFor="subject">Subject *</label>
                <input
                  type="text"
                  id="subject"
                  name="subject"
                  value={values.subject}
                  onChange={handleChange}
                  className={errors.subject ? 'error' : ''}
                />
                {errors.subject && <span className="error-message">{errors.subject}</span>}
              </div>
              
              <div className="form-group">
                <label htmlFor="message">Message *</label>
                <textarea
                  id="message"
                  name="message"
                  value={values.message}
                  onChange={handleChange}
                  rows={5}
                  className={errors.message ? 'error' : ''}
                />
                {errors.message && <span className="error-message">{errors.message}</span>}
              </div>
              
              <button 
                type="submit" 
                className="btn btn-primary"
                disabled={isSubmitting}
              >
                {isSubmitting ? 'Sending...' : 'Send Message'}
              </button>
            </form>
            
            {submitMessage && (
              <div className={`submit-message ${submitMessage.includes('Error') ? 'error' : 'success'}`}>
                {submitMessage}
              </div>
            )}
          </div>
        </div>
      </div>
    </div>
  );
}

export default Contact;
```

## Step 5: Custom Hooks

### useForm Hook
```jsx
// src/hooks/useForm.js
import { useState } from 'react';

function useForm(initialState, validate) {
  const [values, setValues] = useState(initialState);
  const [errors, setErrors] = useState({});

  const handleChange = (e) => {
    const { name, value } = e.target;
    setValues(prev => ({
      ...prev,
      [name]: value
    }));
  };

  const handleSubmit = (callback) => (e) => {
    e.preventDefault();
    const validationErrors = validate(values);
    setErrors(validationErrors);
    
    if (Object.keys(validationErrors).length === 0) {
      callback(values);
    }
  };

  return {
    values,
    errors,
    handleChange,
    handleSubmit
  };
}

export default useForm;
```

## Step 6: Styling

### Global Styles
```css
/* src/styles/global.css */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  line-height: 1.6;
  color: #333;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
}

.main-content {
  min-height: calc(100vh - 120px);
}

/* Buttons */
.btn {
  display: inline-block;
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 5px;
  text-decoration: none;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  text-align: center;
}

.btn-primary {
  background: #007bff;
  color: white;
}

.btn-primary:hover {
  background: #0056b3;
}

.btn-secondary {
  background: #6c757d;
  color: white;
}

.btn-secondary:hover {
  background: #545b62;
}

.btn-outline {
  background: transparent;
  border: 2px solid #007bff;
  color: #007bff;
}

.btn-outline:hover {
  background: #007bff;
  color: white;
}

.btn-text {
  background: transparent;
  color: #007bff;
  padding: 0.5rem 0;
}

.btn-text:hover {
  text-decoration: underline;
}

/* Utility classes */
.text-center {
  text-align: center;
}

.mb-1 { margin-bottom: 1rem; }
.mb-2 { margin-bottom: 2rem; }
.mb-3 { margin-bottom: 3rem; }

.mt-1 { margin-top: 1rem; }
.mt-2 { margin-top: 2rem; }
.mt-3 { margin-top: 3rem; }
```

## Step 7: Deployment

### Build for Production
```bash
npm run build
```

### Deploy to Vercel
1. Push your code to GitHub
2. Sign up for Vercel account
3. Import your GitHub repository
4. Vercel will automatically build and deploy your app

### Deploy to Netlify
1. Run `npm run build`
2. Drag and drop the `build` folder to Netlify
3. Or connect your GitHub repository for automatic deployments

## Additional Features to Consider

1. **Dark Mode Toggle**
2. **Blog Section**
3. **Testimonials**
4. **Animations with Framer Motion**
5. **Search Functionality**
6. **Resume Download**
7. **Newsletter Signup**
8. **Google Analytics Integration**

## Best Practices Implemented

1. **Component-based architecture**
2. **Custom hooks for reusable logic**
3. **Form validation**
4. **Responsive design**
5. **Semantic HTML**
6. **Accessibility considerations**
7. **Error handling**
8. **Loading states**
9. **Clean code organization**

## Final Project Checklist

- [ ] All pages render correctly
- [ ] Navigation works between all pages
- [ ] Contact form validates properly
- [ ] Project filtering works
- [ ] Responsive design on mobile/tablet/desktop
- [ ] No console errors
- [ ] Images load properly
- [ ] Links open in correct targets
- [ ] Form submission shows feedback
- [ ] Smooth transitions and hover effects
- [ ] SEO-friendly meta tags
- [ ] Performance optimization

## Summary

This portfolio project demonstrates your mastery of:
- React Router for navigation
- Controlled components and form handling
- useEffect for data management
- Component composition and reusability
- Custom hooks for shared logic
- Responsive design principles
- Modern React best practices

You now have a professional portfolio website to showcase your skills and projects to potential employers or clients!

## Checklists

- [ ] Set up React project with necessary dependencies
- [ ] Create routing structure with React Router
- [ ] Build reusable Header and Footer components
- [ ] Implement Home page with hero section and featured projects
- [ ] Create Projects page with filtering functionality
- [ ] Build Project Detail page with dynamic routing
- [ ] Implement Contact page with form validation
- [ ] Create Skills page with progress bars
- [ ] Add About page with personal information
- [ ] Implement responsive design for all screen sizes
- [ ] Add smooth transitions and hover effects
- [ ] Test all functionality and fix any bugs
- [ ] Optimize performance and loading times
- [ ] Deploy to production platform
- [ ] Add custom domain (optional)
- [ ] Set up analytics (optional)
