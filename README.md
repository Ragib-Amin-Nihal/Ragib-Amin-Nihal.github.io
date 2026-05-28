# Ragib Amin Nihal — personal website

Static site. No build step, no framework. Three files plus a `static/` folder.

```
index.html          homepage (bio, news, selected publications, experience, awards)
publications.html   full categorized publication list
style.css           shared styles
static/
  images/
    profile.jpg     <- YOUR PHOTO goes here (square works best, ~400x400px)
    favicon.png     <- optional little tab icon (32x32px)
    pubs/           <- thumbnails for selected publications (see names below)
  pdfs/
    cv.pdf          <- YOUR CV goes here
```

## 1. Add your files

**Photo:** save it as `static/images/profile.jpg`.
**CV:** save it as `static/pdfs/cv.pdf`.
**Publication thumbnails** (any image, ~600x360px, jpg or png). Save them with these exact names in `static/images/pubs/`:

- `task_arithmetic.png`
- `whale_mil.png`
- `pecoa.png`
- `blurry.png`
- `c2a.png`
- `bdsl.png`

If a thumbnail is missing the page just shows a neutral placeholder, so you can add them gradually.

## 2. Fill the TODOs

Open `index.html` and `publications.html` in any text editor and search for `TODO`. Each marks something to confirm: news dates, the RIKEN end date, and three missing links (task-arithmetic, C2A dataset, Pattern Recognition Letters paper).

## 3. Publish on GitHub Pages (free)

Because your username is **Ragib-Amin-Nihal**, naming the repo `Ragib-Amin-Nihal.github.io` makes it serve at `https://ragib-amin-nihal.github.io` automatically.

### Option A — no command line (browser only)
1. Go to GitHub, click **New repository**.
2. Repository name: `Ragib-Amin-Nihal.github.io` (exactly). Set it **Public**. Click **Create**.
3. On the new repo page click **uploading an existing file**.
4. Drag in `index.html`, `publications.html`, `style.css`, and the whole `static` folder. Commit.
5. Go to **Settings -> Pages**. Under "Build and deployment", Source = **Deploy from a branch**, Branch = **main**, folder = **/ (root)**. Save.
6. Wait ~1 minute, then visit `https://ragib-amin-nihal.github.io`. Done.

### Option B — command line
```bash
cd site
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/Ragib-Amin-Nihal/Ragib-Amin-Nihal.github.io.git
git push -u origin main
```
Then enable Pages as in step 5 above.

## Updating later
Edit the files and re-upload (or `git push`). Changes appear within a minute or two. Hard-refresh (Ctrl/Cmd+Shift+R) if you don't see them.

## Custom domain (optional, later)
If you ever buy a domain, add it under Settings -> Pages -> Custom domain and create a `CNAME` file. Not needed to go live.
