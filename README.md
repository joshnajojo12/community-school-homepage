# Oakridge Community School - Homepage

A responsive, high-performance community school homepage designed using semantic HTML5 and modern CSS3. Built without JavaScript, the website features high-definition vector icons, a fluid grid layout, accessible landmark structure, and professional typography.

## Project Structure
```
community-school-homepage/
├── index.html     - Main homepage containing semantic HTML5 sections and inline SVGs
├── style.css      - Custom CSS3 stylesheet defining layout systems, typography, and theme tokens
└── README.md      - Project documentation and design overview
```

## Styling & Typography Highlights
Inspired by the MDN "Styling Text" learning guide, the layout implements professional typographic rules:
- **Typography Pairing**: Headings use `Plus Jakarta Sans` for modern, welcoming character, while the body uses `Inter` for optimal readability.
- **Readability Thresholds**: Paragraph spans are limited to a maximum width of `68ch` (characters per line) to prevent eye strain and facilitate natural scan reading.
- **Line Height**: Configured to `1.65` for body text to allow comfortable breathing space between lines.
- **Fluid Sizing**: Implements `clamp()` for headings to dynamically scale text sizes between phone and desktop viewport dimensions.
- **Enhanced States**: Styled links, cards, and buttons with interactive hover/focus styles (transformations, shadow elevations, color shifts) and active states.

## Responsive Design & Pure CSS Menu
- **CSS Grid & Flexbox**: Uses Grid for the primary template structure (2-column content + sidebar layout on desktop) and Flexbox for linear layouts (header elements, footer groups, news cards).
- **Pure CSS Navigation Drawer**: The responsive mobile navigation is handled without a single line of JavaScript by using the **CSS Checkbox Hack**. A hidden `<input type="checkbox">` toggles the visibility of the nav menu when the hamburger `<label>` is clicked.
- **Fluid Layout**: Fluid container constraints ensure that elements adjust seamlessly across sizes from mobile screens (320px) up to ultra-wide desktop viewports.

## Accessibility Features
- Implements a keyboard-navigable "Skip to Main Content" link at the top of the body.
- Uses strict landmark elements (`<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`) to help assistive technologies index the page.
- Provides high color contrast (following WCAG AA standards) using HSL color parameters.
- Visible focus outline indicators (`:focus-visible`) styled explicitly for keyboard navigators.

## How to Run the Project
1. Clone or download the `community-school-homepage` directory to your computer.
2. Simply double-click the `index.html` file to open it in your preferred modern web browser (Chrome, Edge, Firefox, or Safari). No server or npm build process is required!
