# EduSpark — Online Learning Platform

**Web Dev I — Lab Assignment 5 (Capstone Project)**
**Theme:** Online Learning Platform
**Student:** Divyanshu Mishra · B.Tech CSE (SOET), 1st Semester · K.R. Mangalam University

A fully responsive, semantically structured static website built with **HTML5 & CSS3 only** (no JavaScript), demonstrating real-world layout, Flexbox/Grid design and visual polish.

## Sections Implemented

- **Header / Nav** — sticky header with logo, brand name, primary navigation and a "Skip to main content" link
- **Hero / Banner** — headline, tagline, CTA buttons, learner statistics and an illustrated banner image (with a fade-slide keyframe animation)
- **Category Chips** — quick links to course categories
- **Course Grid** — six course cards (image, category tag, description, duration/lessons/rating meta list, price + Enroll button) laid out with CSS Grid
- **Why EduSpark** — four feature cards (live classes, projects, certificates, mentor support)
- **Testimonials** — three student reviews with star ratings and avatar initials
- **Pricing** — three plans (Starter / Pro / Team) with a highlighted "Most Popular" plan and feature lists
- **Contact Section** — contact form with labelled, required fields (name, email, course select, message) plus an office-hours `<aside>`
- **Footer** — brand blurb, quick links, inline SVG social icons and copyright

Semantic elements used throughout: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<figure>`, `<blockquote>`, `<footer>`.

## Layout Techniques & Breakpoints

- **Flexbox** — header, hero, card footers, contact layout, footer
- **CSS Grid** — course cards, features, testimonials, pricing
- **CSS variables** (`:root`) for colours, fonts, spacing, radius and shadows
- **Relative units** — rem, %, vw; root font-size 16px (15px on small phones)
- **Hover effects & transitions** — `transition: all 0.25s ease` on cards, buttons, links and social icons
- **Keyframe animation** — `fadeSlide` entrance animation on the hero
- **Breakpoints:**
  - Desktop ≥ 1024px — 3-column course grid, 4-column features, side-by-side hero/contact
  - Tablet ≤ 768px — grids collapse to a single column (features 2-column), header stacks, hero centres
  - Mobile ≤ 520px — smaller typography and spacing, single-column features

## Accessibility

- All images have meaningful `alt` text
- Every form field has an associated `<label>`; required fields are marked
- `aria-label` on navigation and social links; good colour contrast throughout

## How to Open / Run

1. Clone or download this repository.
2. Open `index.html` in any modern browser — no server or build step needed.

**Optional (GitHub Pages):** after pushing, enable *Settings → Pages → Deploy from a branch → main / (root)*, then the site is live at
`https://divyanshu483-lgtm.github.io/capstone-divyanshu-mishra-lab5/`

## Project Structure

```
├── index.html          # Single-page site (semantic HTML5)
├── style.css           # All styling (Flexbox, Grid, media queries)
├── images/             # SVG illustrations (hero + 6 course banners)
│   ├── hero.svg
│   ├── course-web.svg
│   ├── course-python.svg
│   ├── course-dsa.svg
│   ├── course-uiux.svg
│   ├── course-data.svg
│   └── course-marketing.svg
├── screenshot-desktop.png
├── screenshot-mobile.png
└── README.md
```
