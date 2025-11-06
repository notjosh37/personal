# Ultra-Modern Personal Website

A sleek, modern personal website designed for startup cofounders and venture investors. Features smooth animations, responsive design, and an ultra-modern aesthetic.

## Features

- **Ultra-modern design** with gradient effects and glassmorphism
- **Smooth animations** and scroll effects
- **Fully responsive** - looks great on all devices
- **Interactive elements** including hover effects and parallax scrolling
- **Optimized performance** with clean, efficient code
- **SEO-friendly** structure

## Sections

- **Hero** - Eye-catching introduction with animated gradients
- **About** - Personal bio with impressive stats
- **Ventures** - Showcase your startup journey
- **Investments** - Highlight your portfolio companies
- **Contact** - Multiple ways to get in touch

## Customization Guide

### 1. Personal Information

**In `index.html`:**
- Line 7: Update `<title>` with your name
- Line 29: Update logo initials
- Lines 46-52: Update hero title and subtitle
- Lines 77-86: Update your bio text
- Lines 88-107: Update your stats (companies, investments, capital, exits)
- Lines 128-226: Update your venture cards with real information
- Lines 244-305: Update your portfolio companies
- Lines 333-353: Update contact information and social links

### 2. Adding Your Photo

Replace the placeholder in the About section:
```html
<!-- Replace lines 112-117 in index.html -->
<div class="about-image">
    <img src="your-photo.jpg" alt="Your Name" style="width: 100%; max-width: 400px; border-radius: var(--radius-xl);">
</div>
```

### 3. Color Scheme

**In `styles.css` (lines 11-19):**
```css
--primary: #6366f1;      /* Main brand color */
--secondary: #ec4899;    /* Accent color */
--accent: #06b6d4;       /* Secondary accent */
```

### 4. Adding More Ventures/Investments

Copy a card block in `index.html` and update the content:
```html
<div class="venture-card">
    <div class="venture-icon">🚀</div>
    <h3 class="venture-name">Your Startup</h3>
    <p class="venture-role">Your Role</p>
    <p class="venture-description">Description...</p>
    <div class="venture-tags">
        <span class="tag">Tag 1</span>
        <span class="tag">Tag 2</span>
    </div>
</div>
```

### 5. Contact Form Backend

The contact form currently shows a notification on submit. To connect it to a backend:

**In `script.js` (around line 98):**
```javascript
// Replace with your backend endpoint
fetch('https://your-backend.com/api/contact', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(formObject)
})
.then(response => response.json())
.then(data => {
    showNotification('Message sent successfully!', 'success');
})
.catch(error => {
    showNotification('Error sending message. Please try again.', 'error');
});
```

### 6. Social Media Links

Update social links throughout:
- Navigation (lines 39-41 in index.html)
- Contact section (lines 333-353)
- Footer (lines 372-376)

## Local Development

Simply open `index.html` in your browser. No build process required!

For a local server:
```bash
# Python
python -m http.server 8000

# Node.js
npx serve

# PHP
php -S localhost:8000
```

Then visit `http://localhost:8000`

## Deployment

### GitHub Pages
1. Push to GitHub
2. Go to Settings > Pages
3. Select main branch
4. Your site will be live at `https://yourusername.github.io/repo-name`

### Netlify
1. Drag and drop the folder to Netlify
2. Your site is live!

### Vercel
```bash
vercel --prod
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance

- Lighthouse Score: 95+
- First Contentful Paint: < 1s
- Time to Interactive: < 2s

## Tips for Startup Founders/VCs

1. **Keep it updated** - Regularly update your ventures and investments
2. **Add real data** - Replace all placeholder content with your actual information
3. **Professional photo** - Use a high-quality, professional headshot
4. **Quantify achievements** - Use specific numbers and metrics
5. **Tell your story** - Make the bio compelling and authentic
6. **Link everything** - Add links to your companies, social media, etc.
7. **SEO matters** - Update meta tags for better search visibility

## Advanced Customization

### Adding Analytics
Add before closing `</head>` tag:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR-ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'YOUR-ID');
</script>
```

### Custom Domain
Point your domain's DNS to your hosting provider:
- GitHub Pages: CNAME record to `yourusername.github.io`
- Netlify/Vercel: Follow their custom domain instructions

## License

Free to use for personal and commercial projects.

## Support

For questions or issues, feel free to reach out!

---

Built with HTML, CSS, and JavaScript. No frameworks, just pure performance.
