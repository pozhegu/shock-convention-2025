# 🚀 Deployment Guide - SHPDK Convention Landing Page

## Quick Deployment Options

### Option 1: GitHub Pages (FREE & RECOMMENDED)

#### Step-by-Step:

1. **Create GitHub Account** (if you don't have one)
   - Go to https://github.com
   - Sign up for free

2. **Create New Repository**
   - Click "New" repository
   - Name it: `shpdk-convention-2025`
   - Make it Public
   - Don't initialize with README

3. **Upload Files**
   - Click "uploading an existing file"
   - Drag all your files (index.html, css/, js/, assets/)
   - Commit changes

4. **Enable GitHub Pages**
   - Go to Settings → Pages
   - Source: Deploy from branch
   - Branch: `main` → `/root`
   - Click Save

5. **Your Site is Live! 🎉**
   - URL: `https://pozhegu.github.io/shpdk-convention-2025`
   - Wait 2-5 minutes for deployment

---

### Option 2: Netlify (FREE, Fastest)

#### Step-by-Step:

1. **Go to** https://netlify.com
2. **Sign up** (free account)
3. **Drag & Drop**
   - Drag your entire project folder
   - Netlify automatically deploys
4. **Custom Domain** (optional)
   - Add your custom domain in Site Settings

**Your site is live in under 30 seconds!**

---

### Option 3: Vercel (FREE)

1. Go to https://vercel.com
2. Sign up with GitHub
3. Import your repository
4. Deploy (automatic)

---

### Option 4: Traditional Web Hosting

#### Using cPanel / FTP:

1. **Connect via FTP Client** (FileZilla, Cyberduck)
   - Host: ftp.yourwebsite.com
   - Username: your_username
   - Password: your_password

2. **Upload Files**
   - Upload all files to `public_html/` or `www/` folder
   - Maintain folder structure

3. **Access Your Site**
   - Visit: https://yourwebsite.com

---

## Custom Domain Setup

### For GitHub Pages:

1. **Buy Domain** (Namecheap, GoDaddy, etc.)
2. **Add DNS Records**:
   ```
   Type: A
   Name: @
   Value: 185.199.108.153
          185.199.109.153
          185.199.110.153
          185.199.111.153
   
   Type: CNAME
   Name: www
   Value: pozhegu.github.io
   ```

3. **In GitHub Repository**:
   - Settings → Pages → Custom domain
   - Enter: `yourdomain.com`
   - Enable "Enforce HTTPS"

---

## Post-Deployment Checklist

- [ ] Test all links work
- [ ] Test mobile responsive design
- [ ] Test both language versions (SQ/EN)
- [ ] Test registration form
- [ ] Check images load properly
- [ ] Test countdown timer
- [ ] Check on different browsers
- [ ] Test on actual mobile devices
- [ ] Share link with team for feedback

---

## Updating Content After Deployment

### GitHub Pages:
1. Edit files locally
2. Commit and push changes
3. Auto-deploys in 1-2 minutes

### Netlify:
1. Drag updated files
2. Auto-deploys instantly

### FTP:
1. Re-upload changed files
2. Clear browser cache to see changes

---

## Adding Google Analytics (Optional)

Add before `</head>` in index.html:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

---

## Performance Testing

After deployment, test your site:

- **PageSpeed Insights**: https://pagespeed.web.dev
- **GTmetrix**: https://gtmetrix.com
- **Mobile-Friendly Test**: https://search.google.com/test/mobile-friendly

---

## Need Help?

Contact: info@kosovowood.org

**Happy Deploying! 🚀**