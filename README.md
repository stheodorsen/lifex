# LifeX Coliving Website

A modern, single-page website for LifeX coliving community in Copenhagen, built with HTML5, CSS3, JavaScript, and FullPage.js for smooth scrolling sections.

![LifeX Website](assets/images/lifexlogo.png)

## 🚀 Quick Start

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Modern web browser

### Installation

1. **Clone the repository**:
```bash
git clone <repository-url>
cd lifex-website
```

2. **Install dependencies**:
```bash
npm install
```

3. **Start development server**:
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .

# Using PHP
php -S localhost:8000
```

4. **Open in browser**:
```
http://localhost:8000
```

## 📁 Project Structure

```
lifex/
├── index.html              # Main HTML file
├── package.json           # Project dependencies
├── assets/
│   ├── js/
│   │   └── app.js         # Main JavaScript application
│   ├── css/
│   │   └── style.css      # Main stylesheet
│   └── images/            # Image assets
├── node_modules/          # Dependencies
├── API_DOCUMENTATION.md   # Complete API documentation
├── COMPONENT_REFERENCE.md # Component reference guide
└── README.md             # This file
```

## 🛠 Technology Stack

- **HTML5**: Semantic markup and structure
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript (ES5)**: Interactive functionality
- **jQuery 3.2.1**: DOM manipulation and event handling
- **FullPage.js 2.9.4**: Full-screen scrolling sections
- **Google Fonts**: Lato font family
- **MailChimp**: Email subscription integration
- **Google Analytics**: User tracking and analytics

## 🎨 Features

### ✨ User Experience
- **Smooth Scrolling**: Full-screen sections with smooth transitions
- **Responsive Design**: Optimized for all device sizes
- **Modern Typography**: Clean, readable Lato font
- **Visual Hierarchy**: Clear content organization
- **Interactive Elements**: Hover effects and smooth animations

### 🏠 Content Sections
1. **Hero Section**: Brand introduction with compelling headline
2. **Community**: Lifestyle and community culture
3. **Features**: Comprehensive amenities list
4. **Shared Spaces**: Detailed bathroom and kitchen descriptions
5. **Pricing**: Transparent pricing with calculator link
6. **Onboarding**: Relocation services for international residents
7. **Contact**: Email capture form with MailChimp integration
8. **About**: Founder information and contact details

### 🔧 Technical Features
- **Single Page Application**: No page reloads, smooth navigation
- **SEO Optimized**: Proper meta tags and semantic markup
- **Analytics Ready**: Google Analytics integration
- **Email Marketing**: MailChimp subscription form
- **Cross-Browser Compatible**: Works on all modern browsers

## 📚 Documentation

### Comprehensive Guides

- **[API Documentation](API_DOCUMENTATION.md)**: Complete reference for all APIs, functions, and components
- **[Component Reference](COMPONENT_REFERENCE.md)**: Detailed guide for reusable components

### Quick References

#### HTML Components
```html
<!-- Basic section structure -->
<div class="section">
  <div class="content-name">
    <div class="content-box">
      <h1>Section Title</h1>
      <p>Section content...</p>
    </div>
  </div>
</div>
```

#### CSS Classes
```css
/* Core layout classes */
.section          /* FullPage.js section */
.content-box      /* Standard content container */
.right           /* Right-aligned content */
.dark            /* Dark theme */
.purple          /* Purple theme */
```

#### JavaScript API
```javascript
// Initialize FullPage.js
$('#app').fullpage();

// Navigation methods
$.fn.fullpage.moveTo(3);           // Go to section 3
$.fn.fullpage.moveSectionDown();   // Next section
$.fn.fullpage.moveSectionUp();     // Previous section
```

## 🎯 Usage Examples

### Adding a New Section

1. **HTML Structure**:
```html
<div class="section">
  <div class="new-section">
    <div class="content-box">
      <h1>New Section Title</h1>
      <p>Your content here...</p>
    </div>
  </div>
</div>
```

2. **CSS Styling**:
```css
.new-section {
  /* Add your styles */
}
```

3. **Background Image** (optional):
```css
.new-section__image {
  background: url('../images/new-bg.jpg');
  background-size: cover;
  position: absolute;
  width: 100%;
  height: calc(100% - 20px);
  z-index: -1;
}
```

### Customizing Themes

```html
<!-- Dark themed section -->
<div class="section dark">
  <div class="content">
    <h1>Dark Section</h1>
  </div>
</div>

<!-- Purple themed section -->
<div class="section purple">
  <div class="content">
    <h1>Purple Section</h1>
  </div>
</div>
```

### Email Form Integration

```html
<div class="mailchimp">
  <form action="YOUR_MAILCHIMP_URL" method="post">
    <input type="email" name="EMAIL" placeholder="Email" required>
    <input type="submit" value="Subscribe" class="button">
  </form>
</div>
```

## 🚀 Deployment

### Static Hosting (Recommended)

**GitHub Pages**:
1. Push code to GitHub repository
2. Enable GitHub Pages in repository settings
3. Select source branch (usually `main`)
4. Site will be available at `https://username.github.io/repository-name`

**Netlify**:
1. Connect repository to Netlify
2. Set build command: (none needed for static site)
3. Set publish directory: `/`
4. Deploy automatically on git push

**Vercel**:
1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel`
3. Follow prompts to deploy

### Production Checklist

- [ ] Update Google Analytics tracking ID
- [ ] Configure MailChimp form action URL
- [ ] Optimize images for web delivery
- [ ] Test on multiple browsers and devices
- [ ] Verify all links and forms work
- [ ] Enable HTTPS for security
- [ ] Set up custom domain (if needed)

## 🔧 Configuration

### Environment Variables

Update these values in `index.html`:

```html
<!-- Google Analytics -->
<script>
  ga('create', 'YOUR_GA_TRACKING_ID', 'auto');
</script>

<!-- MailChimp Form -->
<form action="YOUR_MAILCHIMP_ACTION_URL" method="post">
```

### Performance Optimization

1. **Image Optimization**:
```bash
# Install imagemin-cli
npm install -g imagemin-cli

# Optimize images
imagemin assets/images/*.jpg --out-dir=assets/images/optimized
```

2. **CSS/JS Minification**:
```bash
# Install minification tools
npm install -g uglifycss uglify-js

# Minify CSS
uglifycss assets/css/style.css > assets/css/style.min.css

# Minify JS
uglifyjs assets/js/app.js -o assets/js/app.min.js
```

3. **CDN Usage**:
```html
<!-- Replace local files with CDN -->
<script src="https://code.jquery.com/jquery-3.2.1.min.js"></script>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/fullpage.js@2.9.4/dist/jquery.fullpage.min.css">
```

## 🐛 Troubleshooting

### Common Issues

**FullPage.js not working**:
- Ensure jQuery loads before FullPage.js
- Check that `#app` container exists
- Verify all sections have `.section` class

**Images not loading**:
- Check file paths are correct
- Ensure images exist in `/assets/images/`
- Verify server can serve static assets

**Styling issues**:
- Check CSS file is linked correctly
- Verify class names match CSS selectors
- Clear browser cache

**MailChimp form not working**:
- Verify form action URL is correct
- Check HTTPS requirements
- Test email validation

### Debug Mode

Enable FullPage.js debugging:
```javascript
$('#app').fullpage({
  debug: true,
  scrollingSpeed: 700,
  autoScrolling: true
});
```

## 🤝 Contributing

### Development Workflow

1. **Fork the repository**
2. **Create feature branch**: `git checkout -b feature/new-feature`
3. **Make changes** and test thoroughly
4. **Update documentation** if needed
5. **Commit changes**: `git commit -m "Add new feature"`
6. **Push to branch**: `git push origin feature/new-feature`
7. **Create Pull Request**

### Code Standards

- Use 2-space indentation
- Follow BEM methodology for CSS classes
- Use semantic HTML5 elements
- Comment complex CSS rules
- Test on multiple browsers

### Adding Components

1. Follow existing component structure
2. Create corresponding CSS classes
3. Add usage examples to documentation
4. Test FullPage.js integration
5. Update component reference guide

## 📊 Browser Support

| Browser | Version | Status |
|---------|---------|--------|
| Chrome  | 60+     | ✅ Full Support |
| Firefox | 55+     | ✅ Full Support |
| Safari  | 11+     | ✅ Full Support |
| Edge    | 16+     | ✅ Full Support |
| IE      | 11+     | ⚠️ With Polyfills |

## 📈 Performance

### Current Metrics

- **Page Load**: ~2-3 seconds (depending on images)
- **CSS Size**: 4.1KB
- **JS Size**: 57B (main app)
- **Total Images**: ~3MB (optimization recommended)

### Optimization Recommendations

1. Compress large background images
2. Implement lazy loading for images
3. Use WebP format where supported
4. Enable gzip compression on server
5. Consider using a CDN

## 📞 Support

### Documentation Links

- **[Complete API Documentation](API_DOCUMENTATION.md)**
- **[Component Reference Guide](COMPONENT_REFERENCE.md)**

### Contact Information

- **Email**: hello@lifex.dk
- **Website**: [lifex.dk](https://lifex.dk)
- **Address**: Skelbækgade 2, 5., 1717 Copenhagen V

### External Resources

- **FullPage.js Documentation**: [alvarotrigo.com/fullPage](https://alvarotrigo.com/fullPage/)
- **jQuery Documentation**: [jquery.com](https://jquery.com/)
- **MailChimp Integration**: [mailchimp.com/help/add-a-signup-form-to-your-website](https://mailchimp.com/help/add-a-signup-form-to-your-website/)

## 📄 License

This project is proprietary software owned by LifeX Aps. All rights reserved.

---

**Built with ❤️ by the LifeX team in Copenhagen**

*Last updated: 2024*