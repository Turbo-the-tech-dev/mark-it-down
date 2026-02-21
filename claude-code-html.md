# Claude Code — HTML Guide

## Working with HTML in Claude Code

Claude can create, edit, and debug HTML files with full understanding of structure, accessibility, and modern standards.

## Creating HTML

### Full Pages
```
"create an HTML page for an electrical calculator with a form for voltage, current, and resistance"
```

### Components
```
"create a responsive navbar with logo and links"
"build a card component with image, title, and description"
"create a modal dialog with close button"
```

### Boilerplate
```
"create an HTML5 boilerplate with meta tags and responsive viewport"
```

Claude generates:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My App</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <main>
        <!-- Content -->
    </main>
    <script src="script.js"></script>
</body>
</html>
```

## Editing HTML

Claude's Edit tool does precise string replacements:
```
"add a footer to index.html"
"change the page title to 'Electrical Calculator'"
"add a dark mode toggle button to the header"
```

## CSS Integration

```
"add responsive styles to this page"
"create a CSS grid layout for the calculator cards"
"add CSS animations to the buttons"
"implement a dark/light theme with CSS variables"
```

### CSS Variables Pattern
```css
:root {
    --bg-primary: #ffffff;
    --text-primary: #1a1a1a;
    --accent: #3b82f6;
}

[data-theme="dark"] {
    --bg-primary: #1a1a1a;
    --text-primary: #f5f5f5;
    --accent: #60a5fa;
}
```

## JavaScript Integration

```
"add form validation to the calculator"
"make the results update in real-time as user types"
"add local storage to save user preferences"
```

## Vanilla JS Projects

For projects like Todolite (no framework):
```
project/
├── index.html      # Structure
├── style.css       # Styling
└── script.js       # Behavior
```

Claude understands this pattern and keeps concerns separated.

## Accessibility

Claude follows accessibility best practices:
```html
<button aria-label="Close dialog" role="button">
<img src="logo.png" alt="Company Logo">
<label for="voltage">Voltage (V)</label>
<input id="voltage" type="number" aria-required="true">
```

Ask Claude:
```
"audit this HTML for accessibility issues"
"add ARIA labels to the form"
"make this table screen-reader friendly"
```

## HTML in React Native / Expo

For Expo web builds:
```
"create a web-compatible component using React Native Web"
```

## Previewing HTML

Since Termux has no GUI browser:
```bash
# Serve locally
npx serve .                    # Starts local server
python3 -m http.server 8080   # Python alternative

# Open on phone browser
# Navigate to localhost:8080
```

## Common HTML Tasks

```
"convert this markdown to HTML"
"create an HTML email template"
"build a print-friendly version of this page"
"generate an HTML table from this JSON data"
"minify this HTML file"
"add Open Graph meta tags for social sharing"
```

---

*Claude builds semantic, accessible HTML by default.*
