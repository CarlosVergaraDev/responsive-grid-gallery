# responsive-grid-gallery

A high-performance image gallery built with CSS Grid and Flexbox principles. It implements a responsive masonry-style layout using CSS multi-column layout, optimized asset loading via external image sources, and smooth hover transitions.

## Overview

This project demonstrates a lightweight, dependency-free image gallery with:

- Responsive masonry-style layout using CSS columns
- Clean and minimal HTML structure
- CSS custom properties for theming
- Smooth hover interactions and visual feedback
- Mobile-first responsive breakpoints
- No JavaScript required

The gallery uses `column-count` and `break-inside: avoid` to simulate a masonry layout without external libraries.

## Project Structure

```
responsive-grid-gallery/
│
├── index.html
└── style.css
```

## Technologies

- HTML5
- CSS3
  - CSS Custom Properties (variables)
  - Multi-column layout
  - Media queries
  - Transitions and transforms

## Layout Implementation

The masonry effect is achieved using:

```css
.gallery {
  column-count: 3;
  column-gap: 1rem;
}

.gallery-item {
  break-inside: avoid;
}
```

Responsive behavior is controlled via media queries:

- max-width: 900px → 2 columns
- max-width: 600px → 1 column

## Styling System

The project uses CSS custom properties for consistent theming:

```css
:root {
  --bg-color: #0a0a0a;
  --card-bg: #1a1a1a;
  --text-primary: #f5f5f5;
  --text-secondary: #a0a0a0;
  --accent: #3b82f6;
  --gap: 1rem;
}
```

This allows centralized control of:

- Background colors
- Card styles
- Typography colors
- Spacing
- Accent color

## Interaction

Each gallery item includes:

- Lift effect on hover (transform: translateY(-4px))
- Accent outline on hover
- Grayscale-to-color image transition

All transitions use ease timing and 0.3s duration for smooth UI feedback.

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/your-username/responsive-grid-gallery.git
```

2. Open index.html in a modern browser.

No build tools or dependencies are required.

## Customization

To modify the gallery:

- Change column count in .gallery
- Adjust breakpoints in media queries
- Update theme values in :root
- Replace image sources in index.html

## Browser Support

Works in all modern browsers that support:

- CSS columns
- CSS custom properties
- CSS transitions
- break-inside property

## License

MIT
