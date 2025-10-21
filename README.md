# Aragna Tech LLC - Modern Website

A modern, streamlined website for Aragna Tech LLC, a leading engineering firm specializing in composite pressure vessel design and manufacturing.

## Features

- **Modern Design**: Clean, professional interface with smooth animations and transitions
- **Responsive**: Fully responsive design that works on all devices (desktop, tablet, mobile)
- **Performance Optimized**: Fast loading with minimal dependencies
- **Interactive Elements**: Smooth scrolling, animated statistics, capability bars, and form handling
- **Accessibility**: Semantic HTML5 markup with proper ARIA labels

## Technologies Used

- HTML5
- CSS3 (with CSS Variables and Flexbox/Grid)
- Vanilla JavaScript (ES6+)
- Google Fonts (Inter & Poppins)

## Project Structure

```
aragnatech/
├── index.html          # Main HTML file
├── styles.css          # All styling and responsive design
├── script.js           # Interactive functionality
├── package.json        # Project metadata
├── .gitignore         # Git ignore rules
└── README.md          # This file
```

## Live Demo

Visit the live website at: **https://YOUR_USERNAME.github.io/aragnatech/**

## Deploying to GitHub Pages

This website is ready to be hosted on GitHub Pages. Follow these steps:

### 1. Push to GitHub

```bash
# Add all files
git add .

# Commit
git commit -m "Initial commit: Modern Aragna Tech website"

# Add remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/aragnatech.git

# Push to GitHub
git push -u origin main
```

### 2. Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on **Settings**
3. Scroll down to **Pages** section (in the left sidebar)
4. Under **Source**, select **main** branch
5. Click **Save**

Your website will be live at `https://YOUR_USERNAME.github.io/aragnatech/` in a few minutes!

### 3. Custom Domain (Optional)

To use a custom domain like `www.aragnatech.com`:

1. In your repository settings under **Pages**, add your custom domain
2. In your domain registrar (e.g., GoDaddy, Namecheap):
   - Add a CNAME record pointing to `YOUR_USERNAME.github.io`
   - Or add A records pointing to GitHub's IP addresses
3. Wait for DNS propagation (can take up to 48 hours)

## Local Development

### Option 1: Open Directly

Simply open `index.html` in your web browser:

```bash
open index.html
```

### Option 2: Use a Local Server (Recommended)

For the best experience, use a local development server:

**Using npx (no installation required):**
```bash
npx live-server --port=3000
```

**Or using npm scripts:**
```bash
npm start
```

The website will be available at `http://localhost:3000`

### Option 3: Python Simple Server

If you have Python installed:

```bash
# Python 3
python -m http.server 3000

# Python 2
python -m SimpleHTTPServer 3000
```

## Sections

1. **Hero** - Eye-catching introduction with company statistics
2. **Services** - Six core service offerings with detailed descriptions
3. **Expertise** - Technical capabilities and leadership information
4. **Partners** - Trusted industry partners and collaborators
5. **Contact** - Contact form and company information
6. **Footer** - Additional navigation and company details

## Key Features

### Design Highlights

- **Color Scheme**: Professional blue palette with accent colors
- **Typography**: Inter for body text, Poppins for headings
- **Animations**: Fade-in effects, progress bars, scroll animations
- **Interactive Elements**:
  - Sticky navigation with scroll effects
  - Mobile-friendly hamburger menu
  - Smooth scroll navigation
  - Animated capability bars
  - Form validation and feedback
  - Statistics counter animation

### Responsive Breakpoints

- Desktop: 1200px and above
- Tablet: 768px - 1199px
- Mobile: Below 768px

## Customization

### Colors

Edit CSS variables in `styles.css`:

```css
:root {
    --primary: #0066cc;
    --accent: #00d4ff;
    --dark: #0a0e27;
    /* ... more variables */
}
```

### Content

Update text content directly in `index.html` in the respective sections.

### Form Submission

The contact form currently logs to console. To integrate with a backend:

1. Update the form submission handler in `script.js`
2. Add your API endpoint or email service
3. Configure proper error handling

Example integration:

```javascript
contactForm.addEventListener('submit', async (e) => {
    e.preventDefault();
    const formData = new FormData(contactForm);

    try {
        const response = await fetch('YOUR_API_ENDPOINT', {
            method: 'POST',
            body: formData
        });
        // Handle response
    } catch (error) {
        // Handle error
    }
});
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Minimal external dependencies (only Google Fonts)
- CSS Grid and Flexbox for efficient layouts
- Intersection Observer API for optimized scroll animations
- Lazy loading techniques for better performance

## Future Enhancements

Potential improvements you could add:

- Image optimization and lazy loading
- Service Worker for offline functionality
- Contact form backend integration
- Blog or news section
- Client testimonials
- Case studies
- Multi-language support
- Dark mode toggle
- Analytics integration

## License

Copyright 2025 Aragna Tech LLC. All rights reserved.

## Contact

For questions about this website, please use the contact form or visit [www.aragnatech.com](https://www.aragnatech.com)

---

Built with modern web standards and best practices.
