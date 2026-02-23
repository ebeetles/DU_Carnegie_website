# Delta Upsilon - Carnegie Mellon Chapter Website

A modern, responsive website for the Delta Upsilon Fraternity at Carnegie Mellon University.

## Features

- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile
- **Smooth Animations**: Scroll-triggered animations and parallax effects
- **Interactive Navigation**: Fixed navbar with scroll effects and mobile hamburger menu
- **Rush Sign-up Form**: CMU email validation and notification feedback
- **Delta Upsilon Branding**: Old Gold (#D4AF37) and Sapphire Blue (#0A2463) color scheme

## Sections

1. **Hero**: Full-screen introduction with animated elements
2. **About**: History and statistics about Delta Upsilon
3. **Pillars**: The four foundational principles of DU
4. **Brotherhood**: Community highlights and benefits
5. **Events**: Chapter activities and calendar
6. **Rush**: Sign-up form for prospective members
7. **Footer**: Contact info and quick links

## Getting Started

Simply open `index.html` in a web browser, or serve it with any static file server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (npx)
npx serve

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

## Files

- `index.html` - Main HTML structure
- `styles.css` - All styling including responsive breakpoints
- `script.js` - Interactivity, animations, and form handling

## Customization

### Adding Real Images

Replace the placeholder `collage-item` divs in the Brotherhood section with actual images:

```html
<div class="collage-item item-1">
    <img src="path/to/image.jpg" alt="Chapter Events">
</div>
```

### Updating Rush Dates

Edit the `.rush-date` elements in the Rush section to reflect current rush week schedule.

### Contact Information

Update the footer contact details and social media links with official chapter accounts.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

For Delta Upsilon - Carnegie Mellon Chapter use only.
