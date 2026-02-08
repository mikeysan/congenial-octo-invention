# Leadership Development & Executive Coaching Website

A calm, professional static website for an executive coaching and leadership development consultancy, built according to a comprehensive design system.

## Overview

This website supports a leadership development consultancy focused on helping senior leaders — particularly women — reclaim their voice, authority, and presence in complex organisational systems.

## Brand Personality

The design reflects:
- Calm, confident, and authoritative
- Human, reflective, and grounded
- Serious but not cold
- Credible to senior and executive audiences

## Design System

### Color Palette

```css
Primary Green: #2F5D50 (authority, leadership)
Soft Sage Green: #D8DDCF (calm, supportive backgrounds)
Stone Neutral: #E6E3DA (default page background)
Off-White: #F5F5F2 (light contrast, cards)
Primary Text: #1F1F1F
Secondary Text: #6F6F6A
Accent Gold: #B59A5A (subtle emphasis only)
Subtle Border: #CFCFC6
```

### Typography

- **Font**: Inter (via Google Fonts)
- **Usage**: Sentence case for all components
- **Weights**: 400 (regular), 500 (medium), 600 (semibold)

### Spacing Scale

- XS: 4px (micro spacing)
- S: 8px (small gaps)
- M: 16px (default spacing)
- L: 24px (section internal)
- XL: 40px (content blocks)
- XXL: 64px (page sections)

## File Structure

```
├── index.html          # Homepage
├── about.html          # About page
├── services.html       # Services page
├── contact.html        # Contact page
├── styles.css          # Complete design system CSS
├── script.js           # Interactive functionality
└── README.md          # This file
```

## Page Structure

### Home Page (index.html)
- Hero section with clear value statement
- Who this work is for
- Service overview cards
- Grounded approach section
- Call-to-action

### About Page (about.html)
- Personal introduction
- Leadership philosophy
- Experience and background
- Guiding principles
- Call-to-action

### Services Page (services.html)
- Executive coaching details
- Keynote speaking information
- Leadership programmes
- How engagements begin
- Call-to-action

### Contact Page (contact.html)
- Email contact information
- Contact form
- What to expect next

## Customization

### Updating Brand Name

Replace "Leadership Collective" throughout the HTML files with your actual business name.

### Email Address

Update `hello@leadershipcollective.com` in:
- All footer sections
- Contact page

### Contact Form

The contact form currently displays a success message without sending data. To make it functional:

1. **Use a form service** like Formspree, Netlify Forms, or Basin
2. Update the form action in `contact.html`
3. Or modify `script.js` to send form data to your backend

Example with Formspree:
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

### Colors

All colors are defined as CSS variables in `:root` within `styles.css`. To change the color scheme:

```css
:root {
  --green-primary: #2F5D50;  /* Change these values */
  --green-soft: #D8DDCF;
  /* etc. */
}
```

### Content

All content is placeholder text. Replace with actual:
- Business description
- Personal biography
- Service details
- Case studies or testimonials (if desired)

## Accessibility Features

- WCAG AA contrast compliance
- Semantic HTML structure
- Focus states on all interactive elements
- Alt text placeholders (add descriptions when adding images)
- Keyboard navigation support
- Responsive design for all screen sizes

## Browser Support

- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile responsive (tested at 320px width and above)

## Adding Images

To add imagery:

1. Create an `images/` directory
2. Add images following the design system guidelines:
   - Natural light
   - Calm, grounded expressions
   - Warm, muted tones
   - Avoid overly saturated images

3. Add to HTML with proper alt text:
```html
<img src="images/your-image.jpg" alt="Descriptive alt text">
```

## Deployment

This is a static site and can be deployed to:
- Netlify
- Vercel
- GitHub Pages
- AWS S3 + CloudFront
- Any static hosting service

No build process required — just upload the files.

## Performance Notes

- Uses system fonts as fallback
- Minimal JavaScript (< 2KB)
- Single CSS file
- No external dependencies except Google Fonts

## Future Enhancements

Consider adding:
- Blog/insights section
- Testimonials from clients
- Newsletter signup
- Analytics (Google Analytics, Plausible, etc.)
- SEO meta tags optimization
- Open Graph tags for social sharing

## Design Principles

This website follows these core principles:

1. **White space is authority** — Generous spacing signals credibility
2. **Calm over urgency** — No aggressive CTAs or marketing language
3. **Conversation over conversion** — Goal is to invite dialogue
4. **Accessibility is respect** — Universal design principles throughout
5. **Restraint over decoration** — Every element has purpose

## License

This code is provided as-is for the website owner. Modify and use as needed.

## Credits

Design System: Based on comprehensive brand guidelines
Typography: Inter font by Rasmus Andersson
Development: Static HTML/CSS/JavaScript
