# Topaz Administrative Solutions Website

Marketing site for Topaz Administrative Solutions, including the home landing page and three service detail pages (Business Plans, IT Consulting, Virtual Assistant). It focuses on accessibility (WCAG-friendly navigation), responsive layout, and polished scroll/animation effects.

## Features

- WCAG-compliant navigation (skip links, keyboard-friendly dropdowns, mobile menu).
- Light/dark theme toggle with ARIA live announcements and `prefers-reduced-motion` support.
- Scroll-into-view animations driven by IntersectionObserver using `data-animate` attributes and an `.is-in-view` class.
- Responsive hero with video overlay and CTA reveal after playback or timeout fallback.
- Contact form with client-side validation, inline error states, and success feedback messaging.
- Service detail pages with breadcrumbs, highlighted active nav state, and structured content sections.
- Puzzle-based “Our Process” animation (CSS + JS) that assembles bulb pieces and captions in a responsive, fluid container.

## Tech Stack

- HTML5
- CSS3 (custom design system, responsive layout)
- Vanilla JavaScript (`main.js` for navigation, theming, scrollspy, forms, animations)

## Getting Started

### Prerequisites

- Git installed
- A modern browser (Chrome, Edge, Firefox, Safari)
- Optionally: a simple static server (e.g., VS Code Live Server) for nicer local testing

### Local Setup

1. Clone the repository:

   ```bash
   git clone git@github.com:YOUR-GITHUB-USERNAME/YOUR-REPO-NAME.git
   cd YOUR-REPO-NAME
   ```

# Using VS Code: Right-click index.html → "Open with Live Server"

# Or using Python:

python -m http.server 8000

# Project Structure

topaz-admin-solutions/
├── index.html
├── small-bus-plan.html
├── it-consult.html
├── virtual-assist.html
├── assets/
│ ├── favicon/
│ ├── images/
│ └── video/
├── css/
│ ├── main.css
│ └── process-puzzle.css
├── js/
│ ├── main.js
│ └── puzzle.js
├── README.md
└── .gitignore
