# Relife - Building Global Careers

A modern, professional, responsive website for Relife, an overseas job consulting company.

## Features

- ✅ Fully responsive design (mobile, tablet, desktop)
- ✅ Modern UI with smooth animations
- ✅ SEO-friendly structure with meta tags
- ✅ Accessible design with proper ARIA labels
- ✅ Contact form with validation
- ✅ Clean, maintainable code structure

## Pages

1. **Home** (`index.html`) - Landing page with hero section, features, and countries served
2. **About Us** (`about.html`) - Company overview, mission, vision, and values
3. **Services** (`services.html`) - Detailed service offerings
4. **Contact** (`contact.html`) - Contact form and company details

## File Structure

```
Relife/
├── index.html          # Home page
├── about.html          # About Us page
├── services.html       # Services page
├── contact.html        # Contact page
├── styles.css          # Main stylesheet
├── script.js           # JavaScript functionality
├── favicon.svg         # SVG favicon
├── Images/
│   └── Relife.png      # Company logo
└── README.md           # This file
```

## Setup

1. Open `index.html` in a web browser
2. No build process required - pure HTML, CSS, and JavaScript
3. For production, consider:
   - Minifying CSS and JavaScript
   - Optimizing images
   - Setting up a web server

## Customization

### Colors
Edit CSS variables in `styles.css`:
```css
:root {
    --primary-blue: #2563eb;
    --primary-green: #10b981;
    /* ... */
}
```

### Contact Information
Update contact details in:
- Footer section of all HTML files
- Contact page (`contact.html`)

### Logo
The logo file is located at `Images/Relife.jpg`. The favicon (`favicon.svg`) uses a matching design with the "R" letter in Relife branding colors (blue and green).

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Notes

- The contact form currently shows a success message but doesn't actually send emails. To enable email functionality, integrate with a backend service or email API.
- The favicon is provided as SVG. For better browser compatibility, you can convert it to PNG/ICO format using online tools.

## License

© 2024 Relife. All rights reserved.

