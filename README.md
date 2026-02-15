# Portfolio Website README

## Project Overview
A modern, professional, fully responsive personal portfolio website built with HTML5, Tailwind CSS, and JavaScript (ES6).

## Quick Start
1. Open `index.html` in a web browser
2. The site uses Tailwind CSS via CDN (no build step required)

## Adding New Projects
To add a new project, edit the `projects` array in `script.js`:

```javascript
const projects = [
    {
        title: "Your Project Name",
        description: "Project description goes here",
        image: "assets/images/your-image.jpg",
        tech: ["HTML", "CSS", "JavaScript"],
        link: "https://your-live-demo.com",
        github: "https://github.com/your-repo",
        featured: true  // Set to true to show in featured section
    },
    // Add more projects...
];
```

## Image Guidelines
- Place images in `assets/images/` folder
- Recommended size: 800x600 pixels (16:9 aspect ratio)
- Supported formats: JPG, PNG, WebP
- If no image is provided, a gradient placeholder with project initial will be shown

## Features Included
- ✅ Responsive design (Mobile, Tablet, Desktop)
- ✅ Dark/Light mode toggle with localStorage persistence
- ✅ Dynamic project rendering from JavaScript array
- ✅ Project filtering by technology
- ✅ Smooth scroll navigation
- ✅ Mobile hamburger menu
- ✅ Scroll animations
- ✅ Contact form with validation
- ✅ Sticky navbar with blur effect
- ✅ Back to top button
- ✅ SEO-friendly structure

## Customization

### Changing Colors
The accent color is teal (primary). To change it, update the `colors.primary` section in the Tailwind config in `index.html`:

```javascript
colors: {
    primary: {
        500: '#14b8a6',  // Change this hex code
        600: '#0d9488',
        // ...
    },
}
```

### Available Accent Colors
- Teal (default): `#14b8a6`
- Navy: `#1e40af`
- Purple: `#7c3aed`
- Rose: `#e11d48`
- Amber: `#d97706`

### Adding Your Information
1. **Personal Details**: Update the name, title, and bio in the Hero section of `index.html`
2. **About Section**: Update the description in the About section
3. **Skills**: Modify the skill badges in the About section
4. **Social Links**: Update GitHub and LinkedIn URLs in all locations

## Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License
MIT License - Feel free to use this template for your own portfolio!
