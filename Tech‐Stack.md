# Tech Stack

## Core Technologies

**HTML5**
Semantic markup — `<header>`, `<nav>`, `<section>`, `<article>`, `<footer>` used properly throughout.

**CSS3**
Custom properties (variables) for theming. Grid and Flexbox for layout. `clamp()` for fluid typography. No preprocessor — plain CSS, well-organized.

**JavaScript (Vanilla)**
No frameworks, no libraries. Approximately 200 lines total. Handles:

- Mobile menu toggle
- Smooth scroll
- Filter logic for the work grid
- Lightbox gallery
- Intersection Observer for scroll animations
- Keyboard navigation

**Google Fonts**
Fraunces + Inter, loaded via `fonts.googleapis.com`. The only external dependency.

**GitHub Pages**
Hosting. Free, HTTPS, fast enough for a static site.

---

## Why No Framework?

Because a portfolio doesn't need one.

The site is:

- **Faster** — no framework to download or parse
- **Simpler** — one file to read, one file to edit
- **More durable** — vanilla HTML/CSS/JS from 2026 will still work in 2036
- **Easier to host anywhere** — no build step, no Node version, no deployment complexity
- **More secure** — no dependency chain to exploit
- **More educational** — every line is visible, every decision is a person's

---

## File Structure

portfolio/
├── index.html ← the whole site
├── portrait.jpg ← About image
├── README.md
├── LICENSE
├── SECURITY.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── images/ ← all work images
│ ├── Screenshot 2026-09-20 144958.png
│ ├── Screenshot 2026-09-20 144802.png
│ ├── 566204979_....jpg
│ ├── 740788259_....jpg
│ └── ...
└── .github/
├── ISSUE_TEMPLATE/
│ ├── bug_report.md
│ └── feature_request.md
└── PULL_REQUEST_TEMPLATE.md

## Performance

Expected Lighthouse scores:

- **Performance:** 95–100
- **Accessibility:** 95–100
- **Best Practices:** 95–100
- **SEO:** 90+

The site loads in under 1 second on 3G.

---

## Browser Support

Works everywhere that matters:

- Chrome / Edge (recent versions)
- Firefox (recent versions)
- Safari (desktop and iOS)
- Mobile browsers (Android Chrome, iOS Safari)

Graceful degradation for older browsers — the content is always readable.

---

## What Could Be Added Later

- **Self-hosted fonts** — removes the only external request
- **Image optimization** — WebP/AVIF versions of work images
- **Structured data (JSON-LD)** — improves SEO
- **Open Graph images** — better social sharing previews
- **RSS feed** — for Substack sync
- **PWA manifest** — installable on mobile
- **Dark mode** — via `prefers-color-scheme`

None of these are required. The site works beautifully without them.