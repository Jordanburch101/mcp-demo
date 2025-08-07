# HTML Tailwind Boilerplate

A modern, responsive HTML boilerplate site built with Tailwind CSS and vanilla JavaScript.

## Features

- 🎨 **Tailwind CSS** - Utility-first CSS framework for rapid UI development
- ⚡ **Vanilla JavaScript** - No frameworks, pure JavaScript for maximum performance
- 📱 **Fully Responsive** - Works perfectly on all device sizes
- 🎯 **Modern Design** - Clean, professional design with smooth animations
- ♿ **Accessible** - Built with accessibility best practices
- 🚀 **Fast Loading** - Minimal dependencies, optimized for speed

## Getting Started

1. **Clone or download** this repository
2. **Open** `index.html` in your browser, or
3. **Run a local server**:

### Using Python (recommended)
```bash
# Python 3
python3 -m http.server 3000

# Python 2
python -m SimpleHTTPServer 3000
```

### Using Node.js
```bash
# Install a simple server globally
npm install -g http-server

# Run the server
http-server -p 3000
```

### Using pnpm scripts
```bash
pnpm run dev
# or
pnpm start
```

Visit `http://localhost:3000` in your browser.

## Project Structure

```
mcp-demo/
├── index.html          # Main HTML file
├── script.js           # JavaScript functionality
├── package.json        # Project configuration
└── README.md          # Project documentation
```

## Features Included

### HTML Structure
- Semantic HTML5 elements
- Meta tags for SEO and responsive design
- Structured navigation and content sections

### CSS (Tailwind)
- Responsive grid layouts
- Modern color palette
- Smooth transitions and hover effects
- Mobile-first responsive design
- Custom Tailwind configuration

### JavaScript Functionality
- Mobile menu toggle
- Smooth scrolling navigation
- Active link highlighting based on scroll position
- Contact form validation
- Notification system
- Intersection Observer for animations
- Keyboard navigation support
- Click outside to close menus

## Sections

1. **Navigation** - Responsive navbar with mobile menu
2. **Hero** - Eye-catching banner with call-to-action
3. **About** - Feature highlights with icons
4. **Services** - Service cards with hover effects
5. **Contact** - Contact form with validation
6. **Footer** - Links and social media icons

## Customization

### Colors
Edit the Tailwind config in the `<head>` section of `index.html`:

```javascript
tailwind.config = {
    theme: {
        extend: {
            colors: {
                primary: '#3b82f6',    // Change primary color
                secondary: '#64748b'   // Change secondary color
            }
        }
    }
}
```

### Content
- Update text content directly in `index.html`
- Modify sections, add/remove content as needed
- Replace placeholder links and contact information

### JavaScript
- Add new functionality in `script.js`
- Customize form validation logic
- Add new interactive features

## Browser Support

- Modern browsers (Chrome, Firefox, Safari, Edge)
- IE11+ (with some limitations)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Tailwind CSS loaded from CDN for quick setup
- Minimal JavaScript footprint
- Optimized images and assets
- Semantic HTML for better SEO

## License

MIT License - feel free to use this boilerplate for any project!

## Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

---

**Happy coding!** 🚀
