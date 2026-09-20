# Design System

Every visual decision in this site comes from a small, deliberate system. Here's what it is and how to extend it.

---

## Color Palette

**Deep Navy — `#0B2B3D`**
The base. Used for backgrounds and primary text on light surfaces. Conveys stability, trust, calm.

**Warm Gold — `#F9A826`**
The accent. Used for CTAs, highlights, and moments of energy. Adds warmth and draws attention without shouting.

**Off-White — `#F5F9FF`**
The canvas. Used for backgrounds and body text on dark surfaces. Softer than pure white, easier on the eyes.

**Supporting shades:**
- `#1A4056` — a lighter navy for cards and surfaces
- `#E5EEF7` — a pale blue for subtle backgrounds
- `#6B8299` — muted text and metadata

---

## Typography

**Headings — Fraunces**
A modern serif with old-world character. Weights used: 400, 500, 600, 700. Loaded from Google Fonts.

**Body — Inter**
A clean, highly legible sans-serif. Weights used: 400, 500, 600, 700, 800, 900.

**Scale:**
- Hero headline: `clamp(2.5rem, 6vw, 4.5rem)`
- Section headline: `clamp(1.75rem, 4vw, 2.75rem)`
- Subheading: `1.25rem`
- Body: `1rem`
- Small: `0.875rem`
- Metadata: `0.75rem`

---

## Spacing Scale

Based on a 4px grid:

- `0.25rem` — tight gaps
- `0.5rem` — icon spacing
- `1rem` — base spacing unit
- `1.5rem` — between related items
- `2rem` — section padding (mobile)
- `3rem` — section padding (desktop)
- `6rem` — hero spacing

---

## Border Radius

- `6px` — buttons and inputs
- `12px` — cards
- `20px` — larger cards and image frames
- `999px` — pills and tags

---

## Shadows

- **Subtle** — `0 2px 8px rgba(11, 43, 61, 0.06)`
- **Medium** — `0 8px 24px rgba(11, 43, 61, 0.1)`
- **Large** — `0 20px 48px rgba(11, 43, 61, 0.15)`

No harsh shadows. Everything feels soft, layered, and calm.

---

## Buttons

**Primary** — Navy background, gold text, gold border on hover  
**Secondary** — Transparent, navy border, navy text  
**Ghost** — No border, underline on hover  

All buttons have:
- `padding: 0.75rem 1.5rem`
- `border-radius: 6px`
- `transition: all 0.2s ease`
- `font-weight: 600`

---

## Interaction Patterns

**Hover:** Elements lift slightly (`translateY(-2px)`) and darken.

**Focus:** Visible outlines for accessibility, gold-colored.

**Scroll:** Sections fade in with `IntersectionObserver` — subtle, no jarring motion.

**Lightbox:** Opens with a soft fade. Arrow keys navigate. ESC closes.

---

## Responsive Strategy

Mobile-first. Base styles target 360px. Media queries at:

- `640px` — small tablets
- `900px` — tablets and small laptops
- `1200px` — desktop

Grid columns: 1 on mobile → 2 on tablet → 3 on desktop.

---

## Accessibility

- All interactive elements are keyboard-accessible
- Contrast ratios meet WCAG AA
- Alt text on every image
- Semantic HTML throughout
- Focus states visible on every interactive element
- Reduced-motion support via `prefers-reduced-motion`

---

## How to Extend

1. Add new colors as CSS variables in `:root`
2. Reuse existing spacing tokens — don't add new ones unless necessary
3. If you need a new component, build it with existing colors, radii, and shadows
4. Test in dark mode if you add one (currently light-only by design)