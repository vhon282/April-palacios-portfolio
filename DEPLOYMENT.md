# Deployment Guide

This guide provides step-by-step instructions for deploying the April Palacios Portfolio website to various hosting platforms.

## 🚀 GitHub Pages Deployment

### Prerequisites
- GitHub account
- Git installed on your local machine

### Steps

1. **Create a new repository on GitHub**
   ```bash
   # Repository name: april-palacios-portfolio
   # Make it public for GitHub Pages
   ```

2. **Clone and push your code**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Complete portfolio website"
   git branch -M main
   git remote add origin https://github.com/yourusername/april-palacios-portfolio.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**
   - Go to repository Settings
   - Scroll to "Pages" section
   - Select "Deploy from a branch"
   - Choose "main" branch and "/ (root)" folder
   - Click "Save"

4. **Access your live site**
   - URL: `https://yourusername.github.io/april-palacios-portfolio`
   - May take a few minutes to deploy

## 🌐 Alternative Hosting Options

### Netlify
1. Connect your GitHub repository
2. Build settings: Leave empty (static site)
3. Deploy directory: `/` (root)
4. Auto-deploy on git push

### Vercel
1. Import GitHub repository
2. Framework preset: Other
3. Build command: Leave empty
4. Output directory: `./`

### Firebase Hosting
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

## 📱 Mobile Testing

Test your deployed site on various devices:
- **Desktop**: Chrome, Firefox, Safari, Edge
- **Mobile**: iOS Safari, Chrome Mobile, Samsung Internet
- **Tablet**: iPad Safari, Android Chrome

## 🔧 Performance Optimization

### Before Deployment
- ✅ Optimize images (already using Unsplash optimized images)
- ✅ Minify CSS (optional for this project size)
- ✅ Test all navigation links
- ✅ Verify form functionality
- ✅ Check responsive design

### Post-Deployment Checklist
- [ ] Test all pages load correctly
- [ ] Verify particle animations work
- [ ] Check contact form submission
- [ ] Test navigation on mobile devices
- [ ] Validate HTML/CSS (optional)

## 🔒 Security Considerations

- No sensitive data exposed (all content is public)
- Contact form uses client-side validation only
- External CDN resources (Particles.js, Google Fonts) are from trusted sources

## 📊 Analytics Setup (Optional)

Add Google Analytics to track visitors:

1. **Get tracking code from Google Analytics**
2. **Add to all HTML files before closing `</head>` tag:**
   ```html
   <!-- Google Analytics -->
   <script async src="https://www.googletagmanager.com/gtag/js?id=GA_TRACKING_ID"></script>
   <script>
     window.dataLayer = window.dataLayer || [];
     function gtag(){dataLayer.push(arguments);}
     gtag('js', new Date());
     gtag('config', 'GA_TRACKING_ID');
   </script>
   ```

## 🌍 Custom Domain Setup

### For GitHub Pages
1. **Purchase domain from registrar**
2. **Add CNAME file to repository root:**
   ```
   yourdomain.com
   ```
3. **Configure DNS records:**
   - A records pointing to GitHub Pages IPs
   - CNAME record for www subdomain

### DNS Configuration
```
Type    Name    Value
A       @       185.199.108.153
A       @       185.199.109.153
A       @       185.199.110.153
A       @       185.199.111.153
CNAME   www     yourusername.github.io
```

## 🔄 Continuous Deployment

The site automatically redeploys when you push changes to the main branch:

```bash
# Make changes to your files
git add .
git commit -m "Update: Description of changes"
git push origin main
# Site will automatically redeploy
```

## 📞 Support

If you encounter issues during deployment:

1. **Check GitHub Pages status**: https://www.githubstatus.com/
2. **Verify repository settings**
3. **Check browser console for errors**
4. **Test locally first**: `python3 -m http.server 8000`

## 🎯 SEO Optimization

### Meta Tags (Already Included)
- Title tags for each page
- Meta descriptions
- Viewport meta tag for mobile
- Open Graph tags (can be added)

### Additional SEO Improvements
```html
<!-- Add to <head> section of each page -->
<meta name="description" content="April Shyne Palacios - IT Specialist with 5+ years experience in technical support, network infrastructure, and team leadership.">
<meta name="keywords" content="IT Specialist, Network Administrator, Technical Support, Philippines, Cavite">
<meta name="author" content="April Shyne Palacios">

<!-- Open Graph for social sharing -->
<meta property="og:title" content="April Shyne Palacios - IT Specialist Portfolio">
<meta property="og:description" content="Professional IT Specialist with expertise in network infrastructure, technical support, and team leadership.">
<meta property="og:type" content="website">
<meta property="og:url" content="https://yourusername.github.io/april-palacios-portfolio">
```

---

**🎉 Your portfolio is now ready for professional deployment!**

*For any deployment issues, refer to the hosting platform's documentation or contact their support.*
