# SCSS Architecture - SASS 7-1 Pattern

This project follows the **SASS 7-1 Pattern**, a popular architecture for organizing SCSS files into 7 folders and 1 main file.

## 📁 Folder Structure

```
scss/
│
├── abstracts/
│   ├── _variables.scss      # Global variables (colors, spacing, etc.)
│   ├── _functions.scss       # Sass functions
│   └── _mixins.scss          # Sass mixins
│
├── base/
│   ├── _reset.scss           # CSS reset/normalize
│   └── _typography.scss      # Typography rules
│
├── components/
│   ├── _buttons.scss         # Button component styles
│   ├── _inputs.scss          # Input, textarea, select styles
│   ├── _checkbox.scss        # Checkbox component
│   ├── _toggle.scss          # Toggle/switch component
│   ├── _slider.scss          # Range slider component
│   └── _scrollbar.scss       # Custom scrollbar styles
│
├── layout/
│   ├── _grid.scss            # Grid system and containers
│   └── _sidebar.scss         # Sidebar layout component
│
├── pages/
│   └── _README.md            # Page-specific styles (add as needed)
│
├── themes/
│   ├── _light.scss           # Light theme variables
│   └── _dark.scss            # Dark theme variables
│
├── vendors/
│   └── _README.md            # Third-party CSS (add as needed)
│
└── main.scss                 # Main file that imports all partials
```

## 🚀 Getting Started

### 1. Installation

Make sure you have a Sass compiler installed. You can use:

**With npm:**
```bash
npm install -g sass
```

**With yarn:**
```bash
yarn global add sass
```

### 2. Compilation

Compile the SCSS to CSS:

```bash
sass scss/main.scss dist/css/styles.css
```

Watch for changes:
```bash
sass --watch scss/main.scss:dist/css/styles.css
```

With source maps:
```bash
sass --watch scss/main.scss:dist/css/styles.css --source-map
```

Compressed output:
```bash
sass scss/main.scss dist/css/styles.min.css --style compressed
```

### 3. Usage in HTML

```html
<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="dist/css/styles.css">
    <title>Your Project</title>
</head>
<body>
    <!-- Your content here -->
</body>
</html>
```

## 📖 Folder Descriptions

### 1. Abstracts

Contains all Sass tools and helpers used across the project. No actual CSS output.

- **_variables.scss**: Global design tokens (colors, spacing, typography, etc.)
- **_functions.scss**: Sass functions for calculations and conversions
- **_mixins.scss**: Reusable mixins for common patterns

### 2. Base

Basic styles that form the foundation of the project.

- **_reset.scss**: Modern CSS reset/normalize
- **_typography.scss**: Typography system (headings, paragraphs, etc.)

### 3. Components

Reusable UI components. Each component has its own file.

- **_buttons.scss**: Button variants and sizes
- **_inputs.scss**: Form inputs, textarea, select
- **_checkbox.scss**: Checkbox component
- **_toggle.scss**: Toggle/switch component
- **_slider.scss**: Range slider component
- **_scrollbar.scss**: Custom scrollbar styles

### 4. Layout

Major layout components and grid system.

- **_grid.scss**: Grid system, containers, rows, columns
- **_sidebar.scss**: Sidebar navigation layout

### 5. Pages

Page-specific styles. Add files as needed for specific pages.

### 6. Themes

Theme variations (light, dark, etc.).

- **_light.scss**: Light theme CSS variables
- **_dark.scss**: Dark theme CSS variables

### 7. Vendors

Third-party CSS and overrides.

## 🎨 Design Tokens

The project includes comprehensive design tokens:

### Colors
- Primary, Secondary, Success, Error, Warning
- Neutral scale (2-100)
- Alpha colors with opacity

### Spacing
- 3xs to 4xl scale (2px to 32px)

### Typography
- Font families: Primary (Inter), Code (SF Mono)
- Font weights: Regular (400), Medium (500), SemiBold (600), Bold (700)

### Sizing
- Consistent sizing scale from 2px to 32px

### Border Radius
- Sharp to Circular (0 to 128px)

### Breakpoints
- Small: 1366px
- Medium: 1440px
- Large: 1920px

## 🌓 Theme Switching

Toggle between light and dark themes:

### With HTML attribute:
```html
<html data-theme="light">
<!-- or -->
<html data-theme="dark">
```

### With JavaScript:
```javascript
// Toggle theme
function toggleTheme() {
    const html = document.documentElement;
    const currentTheme = html.getAttribute('data-theme') || 'light';
    const newTheme = currentTheme === 'light' ? 'dark' : 'light';
    html.setAttribute('data-theme', newTheme);
}
```

### With CSS class:
```html
<body class="theme-light">
<!-- or -->
<body class="theme-dark">
```

## 📝 Component Examples

### Button Usage
```html
<button class="btn btn-primary btn-md">Primary Button</button>
<button class="btn btn-secondary btn-lg">Secondary Button</button>
<button class="btn btn-danger btn-sm">Danger Button</button>
```

### Input Usage
```html
<div class="form-group">
    <label class="form-label" for="email">Email</label>
    <input type="email" id="email" class="input" placeholder="Enter email">
    <span class="form-hint">We'll never share your email.</span>
</div>
```

### Grid Usage
```html
<div class="container">
    <div class="grid grid-cols-12 gap-lg">
        <div class="col-span-4">Column 1</div>
        <div class="col-span-4">Column 2</div>
        <div class="col-span-4">Column 3</div>
    </div>
</div>
```

### Checkbox Usage
```html
<label class="checkbox">
    <input type="checkbox" class="checkbox__input">
    <span class="checkbox__box"></span>
    <span class="checkbox__label">Accept terms and conditions</span>
</label>
```

### Toggle Usage
```html
<label class="toggle">
    <input type="checkbox" class="toggle__input">
    <span class="toggle__track">
        <span class="toggle__thumb"></span>
    </span>
    <span class="toggle__label">Enable notifications</span>
</label>
```

## 🛠️ Customization

### Adding Custom Colors
Edit `abstracts/_variables.scss`:

```scss
// Custom brand colors
$color-brand-primary: #your-color;
$color-brand-secondary: #your-color;
```

### Adding Custom Components
Create a new file in `components/`:

```scss
// components/_card.scss
.card {
    padding: $spacing-xl;
    background-color: $color-base-white;
    border: $stroke-2xs solid $color-neutral-90;
    border-radius: $radius-md;
}
```

Then import it in `main.scss`:

```scss
@import 'components/card';
```

### Adding Page-Specific Styles
Create a file in `pages/`:

```scss
// pages/_home.scss
.home {
    // Home page specific styles
}
```

Import in `main.scss`:

```scss
@import 'pages/home';
```

## 📦 Build Scripts (package.json example)

```json
{
  "scripts": {
    "sass": "sass scss/main.scss dist/css/styles.css",
    "sass:watch": "sass --watch scss/main.scss:dist/css/styles.css",
    "sass:build": "sass scss/main.scss dist/css/styles.min.css --style compressed"
  }
}
```

## 🤝 Best Practices

1. **Use variables**: Always use design tokens from `_variables.scss`
2. **Keep it modular**: One component per file
3. **Follow naming conventions**: Use BEM methodology for components
4. **Avoid nesting**: Keep nesting to 3 levels maximum
5. **Use mixins**: Reuse common patterns with mixins
6. **Mobile-first**: Write mobile styles first, then enhance for larger screens
7. **Comment your code**: Explain complex logic or calculations

## 📚 Resources

- [SASS Documentation](https://sass-lang.com/documentation)
- [SASS 7-1 Pattern](https://github.com/KittyGiraudel/sass-boilerplate)
- [BEM Methodology](http://getbem.com/)

## 📄 License

This SCSS architecture is based on your design tokens and follows industry best practices.
