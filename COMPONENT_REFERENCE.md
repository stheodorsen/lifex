# LifeX Website - Component Reference Guide

## Overview

This guide provides detailed reference documentation for all reusable components in the LifeX website. Each component includes usage examples, API specifications, and customization options.

## Component Architecture

The LifeX website follows a section-based architecture where each major area is a component built with:
- **HTML Structure**: Semantic markup with BEM-style classes
- **CSS Styling**: Component-specific styles with modifiers
- **JavaScript Behavior**: FullPage.js integration for scrolling

## Core Components

### 1. Section Component

The base component for all page sections.

#### API

```html
<div class="section [modifier]">
  <!-- Section content -->
</div>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `modifier` | String | No | Theme modifier (`dark`, `purple`) |

#### Modifiers

- `dark` - Dark background theme with white text
- `purple` - Purple background theme with white text

#### Example

```html
<!-- Basic section -->
<div class="section">
  <div class="content">
    <h1>Section Title</h1>
  </div>
</div>

<!-- Dark themed section -->
<div class="section dark">
  <div class="content">
    <h1>Dark Section</h1>
  </div>
</div>
```

### 2. Content Box Component

Standard content container with consistent styling.

#### API

```html
<div class="content-box [position]">
  <!-- Content -->
</div>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `position` | String | No | Position modifier (`right`) |

#### Styling

- **Width**: 670px
- **Background**: White (#ffffff)
- **Padding**: 65px 80px
- **Min Height**: 350px
- **Z-Index**: 999

#### Example

```html
<!-- Left-aligned content box -->
<div class="content-box">
  <h1>Content Title</h1>
  <p>Content description...</p>
</div>

<!-- Right-aligned content box -->
<div class="content-box right">
  <h1>Right Aligned</h1>
  <p>This content box floats right...</p>
</div>
```

### 3. Background Image Component

Reusable background image container for sections.

#### API

```html
<div class="[section-name]__image"></div>
```

#### CSS Template

```css
.[section-name]__image {
  background: url('../images/[image-file]');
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

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `section-name` | String | Yes | Unique section identifier |
| `image-file` | String | Yes | Image filename in `/assets/images/` |

#### Example

```html
<!-- HTML -->
<div class="hero__image"></div>

<!-- CSS -->
<style>
.hero__image {
  background: url('../images/hero-bg.jpg');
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
</style>
```

### 4. Feature List Component

Styled list component with checkmark bullets.

#### API

```html
<ul class="feature-list">
  <li>Feature item</li>
  <li>Another feature</li>
</ul>
```

#### Styling

- **List Style**: None (custom checkmarks)
- **Font Size**: 18px
- **Font Weight**: 300
- **Letter Spacing**: 4px
- **Color**: #332e3d
- **Bullet**: Unicode checkmark (✓)

#### Example

```html
<ul>
  <li>Fast internet</li>
  <li>Free in-house laundry</li>
  <li>Utilities covered</li>
  <li>Weekly cleaning</li>
</ul>
```

### 5. Email Subscription Component

MailChimp integration component for email collection.

#### API

```html
<div class="mailchimp">
  <div id="mc_embed_signup">
    <form action="[mailchimp-url]" method="post" class="validate" target="_blank" novalidate>
      <div class="mc-field-group">
        <label for="mce-EMAIL">Email Address</label>
        <input type="email" name="EMAIL" class="required email" id="mce-EMAIL" placeholder="Email">
        <input type="submit" value="[button-text]" name="subscribe" class="button">
      </div>
    </form>
  </div>
</div>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `mailchimp-url` | String | Yes | MailChimp form action URL |
| `button-text` | String | No | Submit button text (default: "Subscribe") |

#### Styling

- **Input**: Transparent background, white text, semi-transparent border
- **Button**: White background, dark text, rounded corners

#### Example

```html
<div class="mailchimp">
  <div id="mc_embed_signup">
    <form action="//your-list.us16.list-manage.com/subscribe/post?u=123&id=456" 
          method="post" 
          class="validate" 
          target="_blank" 
          novalidate>
      <div class="mc-field-group">
        <label for="mce-EMAIL">Email Address</label>
        <input type="email" name="EMAIL" class="required email" id="mce-EMAIL" placeholder="Email">
        <input type="submit" value="Get in touch" name="subscribe" class="button">
      </div>
    </form>
  </div>
</div>
```

### 6. Logo Component

Company logo with consistent sizing and positioning.

#### API

```html
<img class="logo" src="/assets/images/lifexlogo.png" alt="LifeX Logo">
```

#### Styling

- **Height**: 100px
- **Margin Left**: -30px (alignment adjustment)

#### Example

```html
<div class="home__intro">
  <img class="logo" src="/assets/images/lifexlogo.png" alt="LifeX">
  <h1>Company tagline...</h1>
</div>
```

### 7. Button Component

Styled button component for CTAs.

#### API

```html
<button class="button [variant]">Button Text</button>
<input type="submit" class="button [variant]" value="Button Text">
```

#### Variants

- **Default**: White background, dark text
- **Dark**: Dark background, white text (custom implementation)

#### Styling

- **Border Radius**: 30px
- **Padding**: 10px 20px
- **Width**: 140px
- **Cursor**: Pointer

#### Example

```html
<!-- Standard button -->
<button class="button">Click Me</button>

<!-- Submit button -->
<input type="submit" class="button" value="Submit">
```

## Page-Specific Components

### 1. Home Section

Landing section with logo, headline, and background image.

#### Structure

```html
<div class="section">
  <div class="home">
    <div class="content-box home__intro">
      <img class="logo" src="/assets/images/lifexlogo.png">
      <h1>Your <strong>hyggelig</strong> coliving community in the <strong>heart of Copenhagen</strong></h1>
      <h1 class="pointer">&#x2193;</h1>
    </div>
  </div>
  <div class="home__image"></div>
</div>
```

#### Features

- **Logo Display**: Company logo with proper sizing
- **Headline**: Main value proposition
- **Scroll Indicator**: Down arrow pointer
- **Background**: Large hero image (70% width, right-aligned)

### 2. Community Section

Full-screen background section with centered content.

#### Structure

```html
<div class="section">
  <div class="community">
    <div class="content-box home__community">
      <h2>We like <strong>Sunday dinners, bike rides</strong> around the city...</h2>
    </div>
  </div>
</div>
```

#### Features

- **Full Background**: Community image covers entire section
- **Centered Content**: Vertically and horizontally centered
- **Overlay Content**: White content box over background image

### 3. Features Section

Product features with right-aligned content and background image.

#### Structure

```html
<div class="section">
  <div class="included">
    <div class="content-box right">
      <h1>A home <strong>prepackaged</strong> with <strong>everything you need</strong></h1>
      <ul>
        <li>Fast internet</li>
        <li>Free in-house laundry</li>
        <!-- More features -->
      </ul>
    </div>
  </div>
  <div class="included__image"></div>
</div>
```

#### Features

- **Feature List**: Checkmark-styled list items
- **Right Alignment**: Content box floated right
- **Background Image**: Left-aligned background (70% width)

### 4. Shared Spaces Section

Dual content areas for bathrooms and kitchen descriptions.

#### Structure

```html
<div class="section">
  <div class="shared">
    <div class="bathrooms">
      <div class="content-box">
        <h2>The bathrooms will make you <strong>feel like royalty</strong>...</h2>
      </div>
    </div>
    <div class="kitchen">
      <div class="content-box right">
        <h2>The Kitchens are built to be <strong>social</strong>...</h2>
      </div>
    </div>
  </div>
  <div class="shared__image"></div>
</div>
```

#### Features

- **Dual Content**: Two content areas (bathrooms, kitchen)
- **Alternating Layout**: Left and right-aligned content boxes
- **Full Background**: Shared spaces image covers entire section

### 5. Pricing Section

Centered pricing information with external link.

#### Structure

```html
<div class="section">
  <div class="price">
    <h1>But how much does <strong>all this cost?</strong></h1>
    <h3>It's simple; you get <strong>one bill</strong> that covers...</h3>
    <h3><strong>Single rooms</strong> start from <strong>8,500kr</strong>...</h3>
    <h3>All this is <strong>around 40% less</strong>...<br>
        <a target="_blank" href="[calculator-url]">do your own calculations here</a>
    </h3>
  </div>
</div>
```

#### Features

- **Centered Layout**: 800px width, centered
- **Pricing Tiers**: Single and double room pricing
- **External Link**: Calculator link opens in new tab

### 6. Onboarding Section

Relocation services with purple theme.

#### Structure

```html
<div class="section purple">
  <div class="onboarding">
    <h1>Are you relocating to Copenhagen?...</h1>
    <h2>We've also got you covered on the practical side...</h2>
  </div>
</div>
```

#### Features

- **Purple Theme**: Purple background with white text
- **Centered Content**: 800px width, centered
- **Service Description**: Relocation and visa services

### 7. Contact Section

Contact form with dark theme and MailChimp integration.

#### Structure

```html
<div class="section dark">
  <a name="contact">
  <div class="contact">
    <h1>Sounds Great...</h1>
    <h2>Curious to learn more?...</h2>
    <div class="mailchimp">
      <!-- MailChimp form component -->
    </div>
  </div>
  </a>
</div>
```

#### Features

- **Dark Theme**: Dark background with white text
- **Anchor Link**: Named anchor for navigation
- **Email Form**: MailChimp integration for lead capture

### 8. Info Section

Company information with founder photos and contact details.

#### Structure

```html
<div class="section">
  <div class="info">
    <div class="aboutus">
      <h2>LifeX was created by Ritu & Sune...</h2>
    </div>
    <div class="images">
      <img src="/assets/images/ritu.jpg">
      <img src="/assets/images/sune.jpg">
    </div>
    <div class="clear"></div>
    <div class="location">
      <!-- Multiple location blocks -->
    </div>
  </div>
</div>
```

#### Features

- **About Section**: Founder story (60% width, left-floated)
- **Founder Photos**: Photo gallery (40% width, right-floated)
- **Location Info**: Multiple office/location blocks
- **Contact Details**: Email and map links

## Customization Guide

### Adding New Sections

1. **HTML Structure**:
```html
<div class="section [theme]">
  <div class="your-section">
    <div class="content-box [position]">
      <!-- Your content -->
    </div>
  </div>
  <div class="your-section__image"></div> <!-- Optional background -->
</div>
```

2. **CSS Styling**:
```css
.your-section {
  /* Section-specific styles */
}

.your-section__image {
  background: url('../images/your-bg.jpg');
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

### Theme Customization

Create new theme modifiers:

```css
.your-theme {
  background: #your-color;
}

.your-theme h1,
.your-theme h2 {
  color: white; /* or your preferred text color */
}
```

### Component Variations

Extend existing components with new modifiers:

```css
.content-box.large {
  width: 800px;
  padding: 80px 100px;
}

.button.large {
  width: 200px;
  padding: 15px 30px;
  font-size: 16px;
}
```

## Best Practices

### HTML

- Use semantic HTML5 elements
- Follow BEM naming convention for CSS classes
- Include proper alt text for images
- Use descriptive class names

### CSS

- Keep component styles modular
- Use consistent spacing units
- Follow mobile-first responsive design
- Maintain color consistency with design system

### JavaScript

- Keep JavaScript minimal and focused
- Use jQuery consistently for DOM manipulation
- Test FullPage.js integration after changes
- Handle edge cases and error states

### Performance

- Optimize images for web delivery
- Use appropriate image formats (WebP when possible)
- Minimize CSS and JavaScript for production
- Consider lazy loading for large images

## Testing Checklist

When adding or modifying components:

- [ ] Component renders correctly in all supported browsers
- [ ] FullPage.js scrolling works properly
- [ ] Mobile responsiveness is maintained
- [ ] Accessibility standards are met
- [ ] Performance impact is minimal
- [ ] Code follows established patterns
- [ ] Documentation is updated

---

*This component reference covers all reusable components in the LifeX website. Keep this document updated when adding or modifying components.*