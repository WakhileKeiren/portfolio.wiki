# Deployment Guide

How to publish (and re-publish) this site on GitHub Pages.

---

## First-Time Deployment

### Step 1: Create the repository

1. Go to [github.com/new](https://github.com/new)
2. Name it `portfolio`
3. Set to **Public**
4. Click **Create repository**

### Step 2: Upload your files

**Option A: Drag and drop**
1. Click **Add file → Upload files**
2. Drag your `index.html`, `portrait.jpg`, and `images/` folder into the upload zone
3. Commit

**Option B: Create files manually (no drag-and-drop)**
1. Click **Add file → Create new file**
2. Type `index.html` → paste your code → Commit
3. For the images folder: click **Add file → Create new file**, then type `images/yourimage.jpg`. GitHub creates the folder as soon as you type the `/`.

### Step 3: Enable GitHub Pages

1. Go to **Settings → Pages**
2. Under **Source**, choose **Deploy from a branch**
3. Branch: `main` · Folder: `/ (root)`
4. Click **Save**

### Step 4: Wait

GitHub takes 1–3 minutes to build and deploy.

### Step 5: Visit

Your site is live at: https://your-username.github.io/portfolio/


---

## Updating the Site

1. Go to your repo
2. Click `index.html` → pencil icon (Edit)
3. Make your changes
4. Scroll down → Commit changes
5. Wait 1–2 minutes
6. Hard refresh your browser (`Ctrl + Shift + R`)

---

## Adding Images

1. Click **Add file → Upload files**
2. Drag your images into the `images/` folder
3. Commit
4. Reference them in `index.html` as `images/filename.jpg`

**Important:** If a filename has spaces, encode them as `%20` in the HTML. For example:
images/Screenshot 2026-09-20 144958.png ← the actual file
images/Screenshot%202026-09-20%20144958.png ← what you write in HTML


---

## Custom Domain (Optional)

If you own a domain (e.g., `wakhilekeiren.com`):

1. Go to **Settings → Pages**
2. Under **Custom domain**, enter your domain
3. Add a CNAME record with your domain provider pointing to `YOUR-USERNAME.github.io`
4. Wait for DNS propagation (up to 24 hours)
5. Enable **Enforce HTTPS**

---

## Troubleshooting

**Blank page after deploy?**
- Open DevTools → Console → look for red errors
- Check that `index.html` is at the repo root, not inside a subfolder

**Images not loading?**
- Check the filename — case matters (`Portrait.jpg` ≠ `portrait.jpg`)
- Encode spaces as `%20`
- Verify the image is in the `images/` folder

**Styles not applying?**
- All CSS is inline in `index.html`, so this shouldn't happen
- If it does, check for a syntax error above the affected rule

**Changes not showing?**
- Hard refresh: `Ctrl + Shift + R`
- Check that GitHub Pages finished building (green check on the Actions tab)
- Try Incognito mode to rule out browser cache

**404 on the live URL?**
- Settings → Pages → make sure branch is `main` and folder is `/ (root)`
- Wait 3–5 minutes — deploy can lag

---

## Performance Tips

- Compress images before uploading — [tinypng.com](https://tinypng.com/) or [squoosh.app](https://squoosh.app/)
- Aim for images under 200 KB each
- Use `.webp` where possible (smaller file size)
- Test with Lighthouse in DevTools → Audits

---

## Version History

Every commit is a version. To revert:

1. Go to the commit history
2. Find the version you want
3. Click on it → **Revert** (creates a new commit undoing the change)
4. Or manually restore the file from that commit

---

## Rollback Plan

If you break something and can't fix it:

1. Go to your commits
2. Find the last working commit
3. Click **Browse files** at that commit
4. Copy `index.html` from there
5. Paste it into the current `index.html` via **Edit**
6. Commit

You're back to a working state.
