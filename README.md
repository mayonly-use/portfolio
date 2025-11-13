# Portfolio Website

A modern, fully responsive portfolio website showcasing both full-stack development skills and forex trading expertise.

## Features

- **Dual Focus**: Highlights both Full-Stack Developer and Forex Trader roles
- **Modern Design**: Clean, professional design with dual color scheme (Tech blue/purple and Trading green/gold)
- **Fully Responsive**: Mobile-first approach with breakpoints for all device sizes
- **Interactive Elements**: Smooth scrolling, animations, and dynamic content
- **Trading Updates**: Real-time trading insights and market analysis
- **Project Showcase**: Display of development projects with technologies used
- **Contact Form**: Inquiry type selector with EmailJS integration for email notifications
- **CRUD Operations**: Full Create, Read, Update, Delete functionality for managing content
- **Admin Panel**: Easy-to-use interface for managing projects, trading updates, and blog posts
- **Local Storage**: All content is stored locally in the browser for persistence

## Sections

1. **Hero**: Eye-catching introduction with clear CTAs
2. **About**: Personal story covering both career paths
3. **Projects**: Full-stack development projects showcase
4. **Trading Updates**: Recent trading activity and market insights
5. **Skills**: Development and Trading skills organized by category
6. **Experience**: Timeline of professional experience
7. **Blog**: Blog posts covering development and trading topics
8. **Contact**: Contact form with inquiry type selection

## Technologies Used

- HTML5 (Semantic markup)
- CSS3 (Custom properties, Grid, Flexbox)
- Vanilla JavaScript (ES6+)
- Intersection Observer API (for scroll animations)
- Google Fonts (Inter & Poppins)

## File Structure

```
portfolio/
├── index.html          # Main HTML file
├── css/
│   ├── style.css       # Main stylesheet
│   └── responsive.css  # Responsive design styles
├── js/
│   ├── main.js         # Main functionality (navigation, form validation)
│   ├── animations.js   # Scroll animations
│   └── trading.js      # Trading updates functionality
├── assets/
│   ├── images/         # Portfolio images, profile photos, trading charts
│   └── icons/          # Icon files
└── README.md           # Project documentation
```

## Setup

1. Clone or download this repository
2. Open `index.html` in a web browser
3. No build process required - pure vanilla HTML/CSS/JavaScript

## Customization

### Adding Trading Updates

Edit `js/trading.js` and add new entries to the `tradingUpdates` array:

```javascript
{
    date: new Date('2024-11-14'),
    pair: 'EUR/USD',
    title: 'Your Update Title',
    content: 'Your trading update content here...',
    metrics: {
        entry: '1.0850',
        target: '1.0920',
        stopLoss: '1.0820'
    }
}
```

### Adding Projects

Add new project cards in the `#projectsGrid` section of `index.html`:

```html
<div class="project-card">
    <div class="project-image">
        <div class="project-placeholder">Project Image</div>
    </div>
    <div class="project-content">
        <h3 class="project-title">Your Project</h3>
        <p class="project-description">Project description...</p>
        <div class="project-tech">
            <span class="tech-tag">React</span>
            <span class="tech-tag">Node.js</span>
        </div>
        <div class="project-links">
            <a href="#" class="project-link" target="_blank">Live Demo</a>
            <a href="#" class="project-link" target="_blank">GitHub</a>
        </div>
    </div>
</div>
```

### Color Scheme

Modify CSS variables in `css/style.css`:

```css
:root {
    --tech-primary: #6366f1;
    --trading-primary: #10b981;
    /* ... other variables */
}
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Contact Form & Email Setup

The contact form includes validation and EmailJS integration for sending emails directly to your inbox.

**To set up EmailJS:**
1. See `EMAILJS_SETUP.md` for detailed instructions
2. Create a free EmailJS account at [emailjs.com](https://www.emailjs.com/)
3. Update the EmailJS credentials in `js/main.js` (lines 171-173)

**EmailJS Configuration:**
- Replace `YOUR_SERVICE_ID` with your EmailJS service ID
- Replace `YOUR_TEMPLATE_ID` with your EmailJS template ID  
- Replace `YOUR_PUBLIC_KEY` with your EmailJS public key

## Admin Panel & CRUD Operations

The portfolio includes a full CRUD (Create, Read, Update, Delete) system for managing content:

**Access Admin Panel:**
- Click "Admin" in the navigation menu
- Manage Projects, Trading Updates, and Blog Posts
- All changes are saved to browser localStorage

**Features:**
- Add new projects, trading updates, and blog posts
- Edit existing content
- Delete items
- All data persists in localStorage
- Changes reflect immediately on the website

## License

This project is open source and available for personal and commercial use.

## Author

Full-Stack Developer & Forex Trader

