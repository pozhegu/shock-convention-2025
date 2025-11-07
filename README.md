# SHPDK Convention Landing Page

Professional, multilingual event landing page for the **Association of Wood Processors of Kosovo (SHPDK)** 8th Wood Industry Convention.

## 🌟 Features

- ✅ **Multilingual Support** (Albanian & English)
- ✅ **Responsive Design** (Mobile, Tablet, Desktop)
- ✅ **Professional Wood-Inspired Theme**
- ✅ **Countdown Timer** to event
- ✅ **Smooth Animations** and transitions
- ✅ **SEO Optimized**
- ✅ **Lightweight & Fast** (No backend required)
- ✅ **Easy to Customize** (Well-commented code)
- ✅ **Interactive Gallery** with lightbox
- ✅ **Modular Sections** (Easy to edit)

---

## 📁 File Structure

```
shpdk-convention/
│
├── index.html              # Main HTML file
├── css/
│   └── styles.css          # All styles (professional wood theme)
├── js/
│   └── main.js             # All JavaScript functionality
├── assets/                 # Images and media
│   ├── logo-placeholder.svg
│   ├── hero-bg.jpg
│   ├── director-placeholder.jpg
│   ├── speaker-1.jpg
│   ├── speaker-2.jpg
│   ├── speaker-3.jpg
│   ├── speaker-4.jpg
│   ├── competition-1.jpg
│   ├── competition-2.jpg
│   ├── gallery-1.jpg to gallery-6.jpg
│   ├── sponsor-gold-1.png
│   ├── sponsor-silver-1.png
│   ├── sponsor-bronze-1.png
│   └── partner-academic-1.png
│
└── README.md               # This file
```

---

## 🚀 Quick Start

### 1. **Download or Clone**
Download all files and maintain the folder structure above.

### 2. **Add Your Content**
Replace placeholder images in the `assets/` folder with your actual images:
- **Logo**: `logo-placeholder.svg`
- **Hero Background**: `hero-bg.jpg` (recommendation: 1920x1080px)
- **Director Photo**: `director-placeholder.jpg` (recommendation: 800x800px)
- **Speaker Photos**: `speaker-1.jpg` through `speaker-4.jpg` (recommendation: 600x600px)
- **Gallery Images**: `gallery-1.jpg` through `gallery-6.jpg` (recommendation: 1200x800px)
- **Sponsor Logos**: PNG files with transparent backgrounds

### 3. **Customize Content**

#### **Event Details** (in `index.html`):
```html
<!-- Line ~110: Hero Section -->
<h1>Konventa e Industrisë së Drurit të Kosovës 2025</h1>
<div class="event-detail">
    <i class="fas fa-calendar-alt"></i>
    <span>26 Nëntor 2025</span> <!-- Change date here -->
</div>
```

#### **Registration Form URL** (in `index.html`):
```html
<!-- Line ~730: Registration Button -->
<a href="https://forms.google.com/YOUR_FORM_ID" target="_blank">
    Regjistrohu Tani
</a>
```

#### **Countdown Timer** (in `js/main.js`):
```javascript
// Line ~60
const eventDate = new Date('2025-11-26T09:30:00').getTime();
// Change to your event date: YYYY-MM-DDTHH:MM:SS
```

#### **Contact Information** (in `index.html`):
```html
<!-- Line ~900: Footer Section -->
<span>+383 XX XXX XXX</span>  <!-- Add phone -->
<span>info@kosovowood.org</span>  <!-- Add email -->
```

### 4. **Customize Colors** (Optional)

Edit the CSS variables in `css/styles.css`:

```css
/* Line ~15-25: Color Palette */
:root {
    --primary-wood: #8B4513;      /* Main brown color */
    --accent-gold: #D4AF37;       /* Gold accents */
    --bg-light: #FAF8F3;          /* Background color */
    /* ... customize as needed ... */
}
```

### 5. **Deploy**

#### **Option A: Simple Hosting**
Upload all files to any web hosting service:
- **Netlify** (drag & drop)
- **Vercel** (Git integration)
- **GitHub Pages** (free hosting)
- Traditional web hosting (cPanel, FTP)

#### **Option B: GitHub Pages** (Free)
1. Create a GitHub repository
2. Upload all files
3. Go to Settings → Pages
4. Select "main" branch
5. Your site will be live at `https://yourusername.github.io/repo-name`

---

## 🎨 Customization Guide

### Adding/Removing Sections

Each section is independent and can be easily removed by deleting its HTML block:

```html
<!-- Example: Remove Gallery Section -->
<!-- Just delete this entire block from index.html -->
<section class="gallery-section" id="gallery">
    ...
</section>
```

### Adding More Speakers

```html
<!-- Copy this block in the speakers grid -->
<div class="speaker-card">
    <div class="speaker-image">
        <img src="assets/speaker-5.jpg" alt="Speaker Name">
        <div class="speaker-overlay">
            <div class="speaker-social">
                <a href="#" aria-label="LinkedIn"><i class="fab fa-linkedin"></i></a>
                <a href="#" aria-label="Email"><i class="fas fa-envelope"></i></a>
            </div>
        </div>
    </div>
    <div class="speaker-info">
        <h3>New Speaker Name</h3>
        <p class="speaker-title">Expert Title</p>
        <p class="speaker-company">Company Name</p>
    </div>
</div>
```

### Adding More Agenda Items

```html
<!-- Copy this block in the agenda timeline -->
<div class="agenda-item">
    <div class="agenda-time">17:00</div>
    <div class="agenda-content">
        <h3>New Session Title</h3>
        <p>Session description here</p>
    </div>
</div>
```

### Embedding Facebook Video

Replace the video placeholder (line ~235 in `index.html`):

```html
<div class="video-container">
    <!-- Replace placeholder with your Facebook video embed code -->
    <iframe src="https://www.facebook.com/plugins/video.php?href=YOUR_VIDEO_URL" 
            width="100%" 
            height="100%" 
            style="border:none;overflow:hidden;aspect-ratio:16/9" 
            scrolling="no" 
            frameborder="0" 
            allowfullscreen="true">
    </iframe>
</div>
```

---

## 🌐 Multilingual Content

The site automatically switches between Albanian (SQ) and English (EN).

### How It Works

Each translatable element has two data attributes:

```html
<h2 data-en="English Text" data-sq="Teksti Shqip">
    Teksti Shqip
</h2>
```

### Adding New Translatable Content

Simply add both `data-en` and `data-sq` attributes:

```html
<p data-en="This is new content" data-sq="Ky është përmbajtje e re">
    Ky është përmbajtje e re
</p>
```

The JavaScript will automatically handle the language switching.

---

## 📱 Browser Compatibility

✅ Chrome 90+  
✅ Firefox 88+  
✅ Safari 14+  
✅ Edge 90+  
✅ Mobile browsers (iOS Safari, Chrome Mobile)

---

## ⚡ Performance Optimization Tips

1. **Compress Images**: Use tools like TinyPNG or Squoosh.app
   - Hero image: < 500KB
   - Speaker/Gallery images: < 200KB each
   - Logos: < 50KB each

2. **Use WebP Format** (optional): Better compression than JPG/PNG
   ```html
   <picture>
       <source srcset="image.webp" type="image/webp">
       <img src="image.jpg" alt="Fallback">
   </picture>
   ```

3. **Lazy Load Images** (already implemented in JS)

4. **Minify Files** (for production):
   - CSS: Use [CSS Minifier](https://cssminifier.com/)
   - JS: Use [JavaScript Minifier](https://javascript-minifier.com/)

---

## 🐛 Troubleshooting

### Issue: Countdown not working
**Solution**: Check that the date format in `main.js` is correct:
```javascript
const eventDate = new Date('2025-11-26T09:30:00').getTime();
// Format: YYYY-MM-DDTHH:MM:SS
```

### Issue: Images not showing
**Solution**: 
- Check that image paths are correct
- Ensure all images are in the `assets/` folder
- Check file extensions match (case-sensitive on some servers)

### Issue: Mobile menu not working
**Solution**: Ensure `main.js` is loaded at the bottom of HTML before `</body>`

### Issue: Sections not animating
**Solution**: Check browser console for JavaScript errors

---

## 📝 Checklist Before Launch

- [ ] Replace all placeholder images with real content
- [ ] Update registration form URL
- [ ] Update contact information (phone, email)
- [ ] Set correct event date in countdown timer
- [ ] Add Facebook video embed code
- [ ] Update speaker names, photos, and details
- [ ] Update partner/sponsor logos
- [ ] Add real agenda items and times
- [ ] Update Executive Director quote and photo
- [ ] Test on mobile devices
- [ ] Test both language versions (SQ & EN)
- [ ] Check all links work correctly
- [ ] Optimize all images for web
- [ ] Add favicon (16x16, 32x32 PNG)
- [ ] Test registration form submission
- [ ] Add Google Analytics (optional)

---

## 🎯 SEO Optimization

The template includes basic SEO:

```html
<meta name="description" content="Your description here">
<meta name="keywords" content="SHPDK, wood industry, Kosovo">
<meta property="og:title" content="Your title">
<meta property="og:description" content="Your description">
```

### Improve SEO:
1. Add **Google Analytics** tracking code
2. Submit sitemap to Google Search Console
3. Use descriptive alt text for all images
4. Add **structured data** (JSON-LD) for events

Example structured data to add in `<head>`:
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Event",
  "name": "Konventa e Industrisë së Drurit të Kosovës 2025",
  "startDate": "2025-11-26T09:30",
  "endDate": "2025-11-26T17:00",
  "location": {
    "@type": "Place",
    "name": "Hotel Emerald",
    "address": {
      "@type": "PostalAddress",
      "addressLocality": "Prishtinë",
      "addressCountry": "XK"
    }
  },
  "organizer": {
    "@type": "Organization",
    "name": "SHPDK",
    "url": "https://kosovowood.org"
  }
}
</script>
```

---

## 📧 Support

For questions or issues with this template:
- Email: info@kosovowood.org
- Website: https://kosovowood.org

---

## 📄 License

This template is created for SHPDK (Association of Wood Processors of Kosovo).  
Feel free to modify and use for your events.

---

## 🙏 Credits

**Fonts**: Google Fonts (Playfair Display, Inter)  
**Icons**: Font Awesome 6  
**Design**: Custom wood-inspired professional theme

---

**Version**: 1.0  
**Last Updated**: November 2025  
**Built for**: SHPDK 8th Wood Industry Convention

---

## 🚀 Quick Deploy Commands

### GitHub Pages
```bash
git init
git add .
git commit -m "Initial commit - SHPDK Convention Landing Page"
git branch -M main
git remote add origin https://github.com/yourusername/shpdk-convention.git
git push -u origin main
```

### Netlify (via CLI)
```bash
npm install -g netlify-cli
netlify deploy --prod
```

---

**🌲 Enjoy your professional event landing page! 🌲**