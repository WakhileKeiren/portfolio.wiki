# How to Update the Site

A quick guide to the most common changes.

---

## Update Your Bio

1. Open `index.html`
2. Find `<section id="about">`
3. Edit the text inside `<p>` tags
4. Commit

---

## Add a New Project

1. Upload your image to `images/`
2. Open `index.html`
3. Find the `<div class="work-grid">` section
4. Copy an existing `<article class="work-item">` block
5. Update:
   - `data-category` — one of `digital-health`, `apps`, `branding`, `certificates`
   - `src` — path to your image
   - `<h3>` — project title
   - `<p>` — description
   - Tags inside `<span class="tag">`
   - Links inside `<a>` elements
6. Commit

---

## Add a New Service

1. Open `index.html`
2. Find `<section id="services">`
3. Copy an existing service card
4. Update the icon, title, and description
5. Commit

---

## Change Colours

1. Open `index.html`
2. Find `:root { ... }` inside the `<style>` tag
3. Edit `--navy`, `--gold`, `--cream` variables
4. All references update automatically
5. Commit

---

## Update Social Links

1. Open `index.html`
2. Find `<section id="contact">`
3. Update the `href` attributes on each link card
4. Commit

---

## Update the WhatsApp Catalog Link

Search for `wa.me/c/26879582228` — this appears in:

- Navigation CTA button
- Hero secondary CTA
- About section banner

Replace all instances with your new link.

---

## Add a Blog Post Section

1. Create a new section: `<section id="blog">`
2. Add a list of posts with links to Substack
3. Optionally use Substack's embed code for the latest posts
4. Update the nav to include a "Blog" link
5. Commit

---

## Swap the Portrait Image

1. Upload a new `portrait.jpg` to the repo root
2. GitHub will ask to replace the existing file — confirm
3. Commit

Recommended dimensions: 800×1000px, under 200 KB.

---

## Change Typography

1. Find the Google Fonts `<link>` in `<head>`
2. Replace `Fraunces` and `Inter` with your preferred fonts
3. Update `font-family` references in the `<style>` block
4. Commit

---

## Tips

- **Always test on mobile** before committing (DevTools → Toggle device toolbar)
- **Hard refresh** after each commit (`Ctrl + Shift + R`)
- **Commit often** — small changes are easier to revert than large ones
- **Write clear commit messages** — "Add PhiliGo project card" beats "update"

---

## When in Doubt

Open an issue or message me directly:

🔗 [Linktree](https://linktr.ee/wakhilekeirenmavimbela)