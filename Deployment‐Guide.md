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
