# Wanderly – Travel Agency Website

**Capstone Project – Web Development (HTML5 & CSS3)**
**Theme:** Travel Agency Website
**Author:** Sumit Sharma
**Roll Number:** KRMU2653730
**GitHub:** [sumitsharma7777](https://github.com/sumitsharma7777)

## Description
A fully responsive, static travel agency site built with only HTML5 and CSS3 (no JavaScript, no frameworks).

## Sections implemented
- **Header / Nav** – logo, brand name, internal links, "Skip to main content" link, CSS-only mobile menu toggle (`aria-label` included)
- **Hero** – large banner with title, tagline, CTA buttons, stats, and a slide-up keyframe animation
- **Tour packages** – CSS Grid of 6 `<article>` cards (Bali, Paris, Dubai, Maldives, Switzerland, Tokyo) with a sidebar `<aside>` of filters. The region filter works in pure CSS using `:has()`; the other filters are visual only
- **Offer banner** – gradient promotional strip
- **Itinerary** – CSS-only tabs with an ordered-list timeline
- **Reviews** – testimonial cards with star ratings and avatars
- **FAQ** – accordion using `<details>`/`<summary>`
- **Inquiry form** – labelled fields, `required`, placeholders, select, date, number and textarea
- **Footer** – contact links, navigation, inline SVG social icons, copyright

## Layout techniques
- **Flexbox:** header, nav, footer, banner, card footers, hero actions
- **CSS Grid:** tour cards, reviews, tours layout (sidebar + cards), inquiry layout
- **CSS variables** in `:root` for colours, fonts, spacing, shadows and transitions
- Relative units (`rem`, `%`, `vw` via `clamp()`), root font-size scaling

## Breakpoints
| Range | Behaviour |
|---|---|
| ≥ 1440px | Large desktop: larger root font and wider container |
| ≥ 1024px | Desktop: sidebar + 3-column layout |
| ≤ 1023px | Small laptop/tablet: narrower sidebar, 2-column reviews |
| ≤ 768px | Tablet: single-column grids, stacked header with hamburger menu |
| ≤ 480px | Mobile: smaller root font, stacked form rows, full-width buttons |

## Accessibility & performance
Semantic landmarks, skip link, alt text on every image, labels on every form field, visible focus styles, AA-contrast colours, `prefers-reduced-motion` support, lazy-loaded lightweight SVG images.

## How to run
1. Download or clone the repository.
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari). No build step is needed.
3. Optional: publish with GitHub Pages (Settings → Pages → deploy from `main`).

## Project structure
```
capstone-Sumit-Sharma-lab5/
├── index.html
├── style.css
├── README.md
├── screenshot-desktop.png
├── screenshot-mobile.png
└── images/
```
