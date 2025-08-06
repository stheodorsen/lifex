# LifeX Coliving Website - API Documentation

## Overview

This documentation covers all public APIs, functions, components, and usage instructions for the LifeX coliving community website. The website is a single-page application built with HTML5, CSS3, JavaScript, jQuery, and FullPage.js for smooth scrolling sections.

## Table of Contents

1. [Project Structure](#project-structure)
2. [Dependencies](#dependencies)
3. [HTML Components](#html-components)
4. [CSS Classes & Styling](#css-classes--styling)
5. [JavaScript APIs](#javascript-apis)
6. [Usage Examples](#usage-examples)
7. [Asset Management](#asset-management)
8. [Configuration](#configuration)

## Project Structure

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
└── favicon files          # Various favicon formats
```

## Dependencies

### Core Dependencies

- **jQuery**: `^3.2.1` - DOM manipulation and event handling
- **FullPage.js**: `^2.9.4` - Full-screen scrolling sections

### External Resources

- **Google Fonts**: Lato font family (300, 400, 700 weights)
- **Google Analytics**: Tracking with ID `UA-103029786-1`
- **MailChimp**: Email subscription integration

## HTML Components

### Main Application Container

```html
<div id="app">
  <!-- All sections go here -->
</div>
```

**Description**: Root container for the FullPage.js application.

**Usage**: 
- Must have `id="app"` for JavaScript initialization
- Contains all `.section` elements

### Section Components

#### 1. Home Section

```html
<div class="section">
  <div class="home">
    <div class="content-box home__intro">
      <img class="logo" src="/assets/images/lifexlogo.png">
      <h1>Your <strong>hyggelig</strong> coliving community...</h1>
      <h1 class="pointer">&#x2193;</h1>
    </div>
  </div>
  <div class="home__image"></div>
</div>
```

**API**:
- **Class**: `section` (required for FullPage.js)
- **Subcomponents**: 
  - `home`: Main content container
  - `home__intro`: Introduction content box
  - `home__image`: Background image container

#### 2. Community Section

```html
<div class="section">
  <div class="community">
    <div class="content-box home__community">
      <h2>Community description...</h2>
    </div>
  </div>
</div>
```

**API**:
- **Class**: `community` - Full-screen background section
- **Background**: `communitybg.jpg` image

#### 3. Included Features Section

```html
<div class="section">
  <div class="included">
    <div class="content-box right">
      <h1>A home prepackaged...</h1>
      <ul>
        <li>Feature list items</li>
      </ul>
    </div>
  </div>
  <div class="included__image"></div>
</div>
```

**API**:
- **Class**: `included` - Features showcase
- **Modifier**: `right` - Right-aligned content box

#### 4. Shared Spaces Section

```html
<div class="section">
  <div class="shared">
    <div class="bathrooms">
      <div class="content-box">
        <h2>Bathroom description...</h2>
      </div>
    </div>
    <div class="kitchen">
      <div class="content-box right">
        <h2>Kitchen description...</h2>
      </div>
    </div>
  </div>
  <div class="shared__image"></div>
</div>
```

**API**:
- **Subcomponents**: `bathrooms`, `kitchen`
- **Layout**: Alternating left/right content boxes

#### 5. Pricing Section

```html
<div class="section">
  <div class="price">
    <h1>But how much does all this cost?</h1>
    <h3>Pricing details...</h3>
  </div>
</div>
```

**API**:
- **Class**: `price` - Centered pricing information
- **Width**: Fixed 800px container

#### 6. Onboarding Section

```html
<div class="section purple">
  <div class="onboarding">
    <h1>Relocation services...</h1>
    <h2>Service description...</h2>
  </div>
</div>
```

**API**:
- **Modifier**: `purple` - Purple background theme
- **Class**: `onboarding` - Relocation services

#### 7. Contact Section

```html
<div class="section dark">
  <div class="contact">
    <h1>Sounds Great...</h1>
    <h2>Contact description...</h2>
    <div class="mailchimp">
      <!-- MailChimp form -->
    </div>
  </div>
</div>
```

**API**:
- **Modifier**: `dark` - Dark background theme
- **Integration**: MailChimp email subscription form

#### 8. Info Section

```html
<div class="section">
  <div class="info">
    <div class="aboutus">
      <h2>About founders...</h2>
    </div>
    <div class="images">
      <img src="/assets/images/ritu.jpg">
      <img src="/assets/images/sune.jpg">
    </div>
    <div class="location">
      <!-- Location details -->
    </div>
  </div>
</div>
```

**API**:
- **Subcomponents**: `aboutus`, `images`, `location`
- **Layout**: Mixed content with founder images and contact info

### MailChimp Integration

```html
<div id="mc_embed_signup">
  <form action="//lifex.us16.list-manage.com/subscribe/post?u=d38a17454822bb279e7eedafb&id=43bd6e8a90" 
        method="post" 
        id="mc-embedded-subscribe-form" 
        class="validate" 
        target="_blank" 
        novalidate>
    <div class="mc-field-group">
      <label for="mce-EMAIL">Email Address</label>
      <input type="email" name="EMAIL" class="required email" id="mce-EMAIL" placeholder="Email">
      <input type="submit" value="Get in touch" name="subscribe" id="mc-embedded-subscribe" class="button">
    </div>
  </form>
</div>
```

**API**:
- **Form Action**: MailChimp subscription endpoint
- **Required Field**: Email address
- **Validation**: Built-in email validation

## CSS Classes & Styling

### Typography Classes

#### Headings

```css
h1 {
  font-size: 2.25rem;
  font-weight: 300;
  line-height: 1.39;
  letter-spacing: 4px;
  color: #332e3d;
}

h2, h3 {
  font-size: 1.5rem;
  font-weight: 300;
  line-height: 1.4;
  letter-spacing: 4px;
  color: #332e3d;
}

h4 {
  font-size: 18px;
  font-weight: 300;
  line-height: 1.4;
  letter-spacing: 4px;
  color: #332e3d;
}
```

**Usage**:
- All headings use Lato font with 300 weight
- Consistent 4px letter spacing
- Color: `#332e3d` (dark purple-gray)

#### Lists

```css
ul li {
  list-style: none;
  font-size: 18px;
  font-weight: 300;
  line-height: 1.4;
  letter-spacing: 4px;
  color: #332e3d;
  padding: 5px;
}

ul li:before {
  content: "\2713\0020"; /* Checkmark */
}
```

**Usage**:
- Custom checkmark bullets
- Consistent typography with headings

### Layout Classes

#### Content Boxes

```css
.content-box {
  width: 670px;
  background-color: #ffffff;
  z-index: 999;
  min-height: 350px;
  padding: 65px 80px;
}
```

**Usage**:
- Standard content container
- Fixed width with generous padding
- High z-index for layering over images

#### Positioning

```css
.right {
  float: right;
}

.clear {
  clear: both;
}
```

**Usage**:
- `.right`: Right-align content boxes
- `.clear`: Clear floated elements

### Theme Classes

#### Dark Theme

```css
.dark {
  background: #332e3d;
}

.dark h1, .dark h2 {
  color: white;
}
```

**Usage**: Apply to sections for dark background with white text

#### Purple Theme

```css
.purple {
  background: #391c75;
}

.purple h1, .purple h2 {
  color: white;
}
```

**Usage**: Apply to sections for purple background with white text

### Component-Specific Classes

#### Home Section

```css
.home__image {
  background: url('../images/home.jpg');
  background-position: right center;
  background-repeat: no-repeat;
  background-size: cover;
  position: absolute;
  width: 70%;
  height: calc(100% - 20px);
  right: 10px;
  top: 10px;
  z-index: -1;
}
```

**Usage**: Background image for home section

#### Form Elements

```css
input {
  padding: 10px;
  font-size: 14px;
  border: 1px solid rgba(255, 255, 255, 0.5);
  background-color: transparent;
  color: white;
  width: 200px;
}

.button {
  border-radius: 30px;
  background-color: white;
  color: #332e3d;
  padding: 10px 20px;
  width: 140px;
  cursor: pointer;
}
```

**Usage**: Styling for email input and submit button

## JavaScript APIs

### Main Application

#### Initialization

```javascript
$(document).ready(function() {
    $('#app').fullpage();
});
```

**Function**: Application entry point
**Description**: Initializes FullPage.js on the main app container
**Dependencies**: jQuery, FullPage.js

**Usage**:
```javascript
// The app automatically initializes when DOM is ready
// No additional configuration required
```

### FullPage.js Integration

The application uses FullPage.js for smooth scrolling between sections.

#### Configuration

```javascript
$('#app').fullpage({
  // Default configuration is used
  // Automatic section detection based on .section class
});
```

**API Methods** (Available through FullPage.js):

- `$.fn.fullpage.moveSectionUp()` - Move to previous section
- `$.fn.fullpage.moveSectionDown()` - Move to next section  
- `$.fn.fullpage.moveTo(index)` - Move to specific section
- `$.fn.fullpage.destroy()` - Destroy FullPage instance

**Example Usage**:
```javascript
// Move to section 3
$.fn.fullpage.moveTo(3);

// Move to next section
$.fn.fullpage.moveSectionDown();
```

### Google Analytics Integration

```javascript
(function(i,s,o,g,r,a,m){
  // Google Analytics tracking code
})(window,document,'script','https://www.google-analytics.com/analytics.js','ga');

ga('create', 'UA-103029786-1', 'auto');
ga('send', 'pageview');
```

**API**: 
- **Tracking ID**: `UA-103029786-1`
- **Events**: Automatic pageview tracking

## Usage Examples

### Creating a New Section

```html
<div class="section">
  <div class="your-section-name">
    <div class="content-box">
      <h1>Your Section Title</h1>
      <p>Your content here...</p>
    </div>
  </div>
</div>
```

**Steps**:
1. Add a new `div` with class `section`
2. Create inner container with descriptive class name
3. Use `content-box` for consistent styling
4. FullPage.js will automatically detect the new section

### Adding Background Images

```css
.your-section__image {
  background: url('../images/your-image.jpg');
  background-position: center center;
  background-repeat: no-repeat;
  background-size: cover;
  position: absolute;
  width: 100%;
  height: calc(100% - 20px);
  left: 10px;
  top: 10px;
  z-index: -1;
}
```

**Usage**:
1. Add image to `/assets/images/` directory
2. Create CSS class following naming convention
3. Add corresponding `div` to HTML section

### Customizing Themes

```html
<!-- Dark theme section -->
<div class="section dark">
  <div class="content">
    <h1>White text on dark background</h1>
  </div>
</div>

<!-- Purple theme section -->
<div class="section purple">
  <div class="content">
    <h1>White text on purple background</h1>
  </div>
</div>
```

### Email Form Integration

```html
<div class="mailchimp">
  <div id="mc_embed_signup">
    <form action="YOUR_MAILCHIMP_ACTION_URL" method="post" class="validate" target="_blank" novalidate>
      <div class="mc-field-group">
        <label for="mce-EMAIL">Email Address</label>
        <input type="email" name="EMAIL" class="required email" id="mce-EMAIL" placeholder="Email">
        <input type="submit" value="Subscribe" name="subscribe" class="button">
      </div>
    </form>
  </div>
</div>
```

**Configuration**:
1. Replace `YOUR_MAILCHIMP_ACTION_URL` with your MailChimp form action
2. Update form field names as needed
3. Customize button text and styling

## Asset Management

### Image Assets

**Location**: `/assets/images/`

**Available Images**:
- `lifexlogo.png` - Company logo (106KB)
- `home.jpg` - Home section background (116KB)
- `communitybg.jpg` - Community section background (398KB)
- `IMG_2426.jpg` - Included features background (1.7MB)
- `shared.jpg` - Shared spaces background (196KB)
- `bathrooms.jpg` - Bathroom detail image (60KB)
- `ritu.jpg` - Founder photo (33KB)
- `sune.jpg` - Founder photo (37KB)

**Usage Guidelines**:
- Optimize images for web (compress large files)
- Use descriptive filenames
- Maintain consistent aspect ratios for backgrounds

### Favicon Assets

**Available Formats**:
- `favicon.ico` - Standard favicon (1.1KB)
- `favicon-16x16.png` - 16x16 PNG format
- `favicon-32x32.png` - 32x32 PNG format  
- `favicon-96x96.png` - 96x96 PNG format

**HTML Implementation**:
```html
<link rel="icon" type="image/png" sizes="32x32" href="/favicon-32x32.png">
<link rel="icon" type="image/png" sizes="96x96" href="/favicon-96x96.png">
<link rel="icon" type="image/png" sizes="16x16" href="/favicon-16x16.png">
```

## Configuration

### Development Setup

1. **Install Dependencies**:
```bash
npm install
```

2. **Serve Locally**:
```bash
# Use any static file server
python -m http.server 8000
# or
npx serve .
```

3. **Access Application**:
```
http://localhost:8000
```

### Production Deployment

**Requirements**:
- Static file hosting (GitHub Pages, Netlify, etc.)
- HTTPS for MailChimp integration
- CDN for image optimization (recommended)

**Files to Deploy**:
- `index.html`
- `assets/` directory
- `node_modules/` directory (or use CDN links)
- Favicon files

### Environment Variables

**Google Analytics**:
- Update tracking ID in `index.html` line 25
- Current ID: `UA-103029786-1`

**MailChimp Integration**:
- Update form action URL in contact section
- Current endpoint: `lifex.us16.list-manage.com`

### Performance Optimization

**Recommendations**:
1. Compress images (especially large background images)
2. Use CDN for jQuery and FullPage.js
3. Minify CSS and JavaScript
4. Enable gzip compression on server
5. Implement lazy loading for images

**Current Bundle Sizes**:
- `style.css`: 4.1KB
- `app.js`: 57B
- Total images: ~3MB (consider optimization)

## Browser Support

**Supported Browsers**:
- Chrome 60+
- Firefox 55+
- Safari 11+
- Edge 16+
- Internet Explorer 11+ (with polyfills)

**Dependencies**:
- ES5 JavaScript support
- CSS3 transforms and transitions
- HTML5 semantic elements

## Troubleshooting

### Common Issues

1. **FullPage.js not working**:
   - Ensure jQuery loads before FullPage.js
   - Check that `#app` container exists
   - Verify all sections have `.section` class

2. **Images not loading**:
   - Check file paths are correct
   - Ensure images exist in `/assets/images/`
   - Verify server can serve static assets

3. **Styling issues**:
   - Check CSS file is linked correctly
   - Verify class names match CSS selectors
   - Ensure no CSS conflicts with external libraries

4. **MailChimp form not working**:
   - Verify form action URL is correct
   - Check HTTPS requirements
   - Test email validation

### Debug Mode

Enable FullPage.js debug mode:
```javascript
$('#app').fullpage({
  scrollingSpeed: 700,
  autoScrolling: true,
  scrollHorizontally: true,
  debug: true // Add this for debugging
});
```

## Contributing

### Code Style

- Use 2-space indentation
- Follow BEM methodology for CSS classes
- Use semantic HTML5 elements
- Comment complex CSS rules

### Adding New Sections

1. Follow existing section structure
2. Create corresponding CSS classes
3. Add background images if needed
4. Test FullPage.js integration
5. Update this documentation

---

*This documentation covers version 1.0.0 of the LifeX website. Last updated: 2024*