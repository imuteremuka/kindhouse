# Kindhouse Static Website

This is a static HTML, CSS, and JavaScript version of the Kindhouse website, converted from WordPress.

## Project Structure

```
static-site/
├── index.html          # Homepage
├── about.html          # About page
├── services.html       # Services page
├── contact.html        # Contact page
├── css/
│   ├── style.css       # Main stylesheet
│   └── responsive.css  # Responsive styles
├── js/
│   └── main.js         # Main JavaScript file
├── images/             # Image assets (add your logo and other images here)
└── README.md           # This file
```

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern CSS**: Uses CSS Grid and Flexbox for layouts
- **Interactive Elements**: Mobile menu, smooth scrolling, form validation
- **SEO Friendly**: Semantic HTML5 structure
- **Fast Loading**: No database dependencies, pure static files

## Pages

1. **Home (index.html)**: Blog-style homepage with recent posts
2. **About (about.html)**: Company information and story
3. **Services (services.html)**: Detailed services listing
4. **Contact (contact.html)**: Contact form and information

## Setup Instructions

1. **Add Your Logo**: Place your logo in the `images/` folder and update the path in each HTML file:
   ```html
   <img src="images/your-logo.png" alt="Kindhouse Logo">
   ```

2. **Customize Content**: Edit the HTML files to update:
   - Company name and description
   - Contact information
   - Service details
   - Blog posts

3. **Update Colors**: Modify the CSS variables in `css/style.css`:
   ```css
   /* Primary color */
   --primary-color: #0073aa;
   ```

4. **Add Images**: Place additional images in the `images/` folder and reference them in your HTML.

## Customization

### Colors
Edit the main color scheme in `css/style.css`:
- Primary blue: `#0073aa`
- Dark blue (hover): `#005a87`
- Dark gray: `#2c3e50`
- Light gray: `#f8f9fa`

### Fonts
The site uses system fonts for optimal performance. To change fonts, update the `font-family` in the `body` selector in `css/style.css`.

### Layout
The responsive layout uses CSS Grid. Breakpoints are defined in `css/responsive.css`:
- Desktop: >1024px
- Tablet: 768px-1024px
- Mobile: 480px-768px
- Small Mobile: <480px

## JavaScript Features

- **Mobile Menu Toggle**: Responsive navigation menu
- **Smooth Scrolling**: Anchor link animations
- **Form Validation**: Contact form validation
- **Back to Top Button**: Appears on scroll
- **Active Navigation**: Highlights current page

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Deployment

This static site can be deployed to any web server or hosting service:

1. **Traditional Hosting**: Upload all files to your web server
2. **GitHub Pages**: Push to a GitHub repository and enable Pages
3. **Netlify**: Connect your repository to Netlify
4. **Vercel**: Deploy with Vercel
5. **Firebase Hosting**: Use Firebase Hosting

## Performance

- **Lighthouse Score**: 95+ (when optimized)
- **Page Speed**: Fast loading due to static nature
- **SEO**: Semantic HTML and proper meta tags

## Maintenance

Since this is a static site, maintenance is minimal:
- Update content as needed
- Add new blog posts by creating new HTML files
- Update styles and functionality as required

## From WordPress to Static

This conversion removes:
- Database dependencies
- PHP server requirements
- WordPress security updates
- Plugin compatibility issues

Benefits:
- Faster page loads
- Better security
- Lower hosting costs
- Easier maintenance
- Better SEO performance

## Support

For questions or issues with this static site conversion, refer to the HTML, CSS, and JavaScript files for implementation details.
