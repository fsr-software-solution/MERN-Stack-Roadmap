# Images

## What is the `<img>` Tag?

The `<img>` tag is used to embed images in HTML documents. It's a self-closing (empty) tag, meaning it doesn't have a closing tag.

## Basic Image Syntax

```html
<img src="image-url" alt="description">
```

- `<img>` - Image tag (self-closing)
- `src` - Source attribute (path to image file)
- `alt` - Alternative text (description of image)

## Required Attributes

### `src` - Source

Specifies the path to the image:

```html
<!-- Local image (same directory) -->
<img src="photo.jpg" alt="Profile photo">

<!-- Image in subdirectory -->
<img src="images/photo.jpg" alt="Profile photo">

<!-- Image from external URL -->
<img src="https://example.com/image.jpg" alt="External image">

<!-- Absolute path -->
<img src="/images/photo.jpg" alt="Profile photo">
```

### `alt` - Alternative Text

Provides text description when image can't be displayed:

```html
<img src="team-photo.jpg" alt="Our development team at the annual meeting">

<img src="logo.png" alt="Company logo">

<img src="chart.png" alt="Bar chart showing sales growth from 2020 to 2024">
```

**Importance of alt text:**
- Displays if image fails to load
- Used by screen readers for accessibility
- Important for SEO
- Required for valid HTML

## Optional Attributes

### `width` and `height`

Set image dimensions (in pixels or percentages):

```html
<!-- Fixed dimensions -->
<img src="photo.jpg" alt="Photo" width="300" height="200">

<!-- Only width (height auto) -->
<img src="photo.jpg" alt="Photo" width="300">

<!-- Responsive (percentage) -->
<img src="photo.jpg" alt="Photo" style="width: 100%; height: auto;">
```

### `title` - Tooltip

Shows tooltip on hover:

```html
<img src="photo.jpg" alt="Photo" title="Click to enlarge">
```

### `loading` - Lazy Loading

Delays loading of off-screen images:

```html
<img src="photo.jpg" alt="Photo" loading="lazy">
```

Values:
- `lazy` - Load when near viewport
- `eager` - Load immediately (default)

## Image File Formats

| Format | Use Case | Pros | Cons |
|--------|----------|------|------|
| **JPEG/JPG** | Photos | Small size, good quality | No transparency |
| **PNG** | Graphics, logos | Transparency, lossless | Larger file size |
| **GIF** | Simple animations | Animation support | Limited colors |
| **SVG** | Icons, logos | Scalable, small size | Not for photos |
| **WebP** | Modern web | Best compression | Not supported in old browsers |

## Image Paths

### Relative Paths

```html
<!-- Same directory -->
<img src="image.jpg" alt="Image">

<!-- In images folder -->
<img src="images/image.jpg" alt="Image">

<!-- In parent directory -->
<img src="../image.jpg" alt="Image">

<!-- Multiple levels up -->
<img src="../../images/image.jpg" alt="Image">
```

### Absolute Paths

```html
<!-- From root of website -->
<img src="/images/photo.jpg" alt="Photo">

<!-- External URL -->
<img src="https://example.com/images/photo.jpg" alt="Photo">
```

## Best Practices

### 1. Optimize Images

- Compress images before uploading
- Use appropriate formats
- Resize to needed dimensions
- Use tools like TinyPNG, Squoosh

### 2. Use Descriptive Alt Text

**Bad:**
```html
<img src="img123.jpg" alt="image">
```

**Good:**
```html
<img src="team-meeting.jpg" alt="Development team discussing project roadmap in conference room">
```

### 3. Specify Dimensions

Prevents layout shift as page loads:

```html
<img src="hero.jpg" alt="Hero banner" width="1200" height="600">
```

### 4. Use Responsive Images

```html
<img src="photo-small.jpg" 
     srcset="photo-small.jpg 480w,
             photo-medium.jpg 800w,
             photo-large.jpg 1200w"
     sizes="(max-width: 600px) 480px,
            (max-width: 900px) 800px,
            1200px"
     alt="Responsive photo">
```

### 5. Lazy Load Images

Improve page load performance:

```html
<img src="image.jpg" alt="Description" loading="lazy">
```

## Images as Links

Wrap images in anchor tags to make them clickable:

```html
<a href="full-image.jpg">
    <img src="thumbnail.jpg" alt="Thumbnail" width="150">
</a>

<a href="https://example.com">
    <img src="logo.png" alt="Company Logo" width="200">
</a>
```

## Figure and Figcaption

Use `<figure>` and `<figcaption>` for images with captions:

```html
<figure>
    <img src="sunset.jpg" alt="Beautiful sunset over the ocean" width="600">
    <figcaption>Sunset at Santa Monica Beach, California</figcaption>
</figure>
```

## Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Images Example</title>
</head>
<body>
    <h1>My Photo Gallery</h1>
    
    <!-- Profile Image -->
    <h2>Profile</h2>
    <img src="profile.jpg" alt="John Doe - Web Developer" width="200" height="200">
    
    <hr>
    
    <!-- Gallery Images -->
    <h2>Nature Photos</h2>
    
    <figure>
        <img src="images/mountain.jpg" alt="Snow-capped mountains at sunrise" width="400" loading="lazy">
        <figcaption>Rocky Mountains, Colorado</figcaption>
    </figure>
    
    <figure>
        <img src="images/beach.jpg" alt="Tropical beach with palm trees" width="400" loading="lazy">
        <figcaption>Maldives Beach Resort</figcaption>
    </figure>
    
    <hr>
    
    <!-- Logo as Link -->
    <h2>Partner Websites</h2>
    
    <a href="https://example.com" target="_blank" rel="noopener noreferrer">
        <img src="partner-logo.png" alt="Partner Company Logo" width="150" title="Visit Partner Website">
    </a>
    
    <hr>
    
    <!-- External Image -->
    <h2>External Resources</h2>
    
    <img src="https://via.placeholder.com/300x200" alt="Placeholder image" width="300">
    
    <hr>
    
    <!-- Image with Special Formatting -->
    <h2>Team Photos</h2>
    
    <figure style="display: inline-block; margin: 10px;">
        <img src="team/alice.jpg" alt="Alice - Frontend Developer" width="150" height="150" loading="lazy">
        <figcaption>Alice</figcaption>
    </figure>
    
    <figure style="display: inline-block; margin: 10px;">
        <img src="team/bob.jpg" alt="Bob - Backend Developer" width="150" height="150" loading="lazy">
        <figcaption>Bob</figcaption>
    </figure>
    
    <figure style="display: inline-block; margin: 10px;">
        <img src="team/carol.jpg" alt="Carol - Designer" width="150" height="150" loading="lazy">
        <figcaption>Carol</figcaption>
    </figure>
    
</body>
</html>
```

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| Image not displaying | Wrong path | Check `src` attribute |
| Broken image icon | File not found | Verify file exists |
| Slow loading | Large file size | Compress image |
| Distorted image | Wrong dimensions | Remove width/height or maintain aspect ratio |
| Alt text showing | Image failed to load | Check file path and format |

## Key Takeaways

- Use `<img src="path" alt="description">` for images
- Always include `alt` text for accessibility
- Optimize images for web (compress, right format)
- Use `loading="lazy"` for better performance
- Specify width and height to prevent layout shift
- Use `<figure>` and `<figcaption>` for captions
- Images can be wrapped in `<a>` tags to become links