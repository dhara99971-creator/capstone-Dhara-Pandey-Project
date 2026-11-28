# Foodie Express - Food Delivery Web Interface

A fully responsive, static food delivery website built with only **HTML5 and CSS3** (no JavaScript).
Made as a Web Development capstone project.

## Theme
Food Delivery App - menu page with featured items, category filters and restaurant cards.

## Project Structure
```
foodie-express/
├── index.html      (all page content, semantic HTML5)
├── style.css       (all styling, variables, responsive rules)
├── README.md
└── images/         (lightweight SVG logo, dishes and restaurant banners)
```

## Features
- **Semantic HTML5**: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `blockquote`, `details`
- **Skip to main content** link and `aria-label` on the menu toggle and social icons
- **Hero banner** with title, tagline, location search form, call-to-action button and slide/float animation
- **Featured items** - 3 cards built with CSS Grid
- **Menu with category filters** (All, Burgers, Pizza, Healthy, Asian, Indian, Desserts, Drinks) - works with pure CSS using hidden radio buttons
- **Restaurant cards** with a **sidebar filter** (visual only)
- **How it works** - ordered list with CSS counters
- **Offers tabs** (pure CSS), **FAQ accordion** (`<details>`), **dropdown menu** in the navigation
- **Testimonials** and a **contact / order form** with labels, placeholders and `required`
- **Footer** with contact links and SVG social icons
- Gradients, shadows, `transition: all 0.25s ease`, hover animations and keyframe animations
- CSS variables (`:root`) for colors, fonts and spacing; relative units (`rem`, `%`)
- Reusable components (`.card`, `.btn`, `.grid`) so new items can be added easily

## Responsive Breakpoints
| Screen | Width | What changes |
|---|---|---|
| Large desktop | 1400px and above | Bigger base font and wider container |
| Laptop / small desktop | up to 1024px | Menu grid 4 → 3 columns |
| Tablet | up to 768px | Grids become single column, header stacks into a hamburger menu, sidebar moves above cards |
| Phone | up to 600px | Menu becomes 1 column, form and footer stack |
| Small phone | up to 480px | Smaller text, stacked search form |
| Very small phone | up to 360px | Tighter spacing |

## How to Run
1. Download or copy the `foodie-express` folder.
2. Double-click `index.html` (or right-click → Open with → your browser).
3. Optional: upload the folder to GitHub and enable **GitHub Pages** to get a live link.

## Accessibility
- Meaningful `alt` text on every image
- Every form field has an associated `<label>`
- Colors chosen for good contrast; visible keyboard focus outlines
- Animations are turned off for users who prefer reduced motion

## Technologies
HTML5, CSS3 (Flexbox, Grid, variables, media queries, keyframes), Google Fonts (Poppins, Pacifico)

## Author
Your Name - First Year, Web Development Capstone
