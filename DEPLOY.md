# Deploy guide for markdown-cv-2026

Your CV is a Jekyll site. Source is **plain Markdown** (`index.md`); the
styled output is generated into `_site/` (already in `.gitignore`).
This guide does not change your CV — it only builds and publishes it.

Your live address (after a GitHub Pages deploy):
**https://dazwic.github.io/markdown-cv-2026**

---

## One-time prep (only the first time)

```bash
# From inside this folder (markdown-cv-2026):
rbenv install 3.3.6          # if Ruby is not yet installed
rbenv shell 3.3.6            # make it the active Ruby version
gem install bundler
bundle install               # installs jekyll + kramdown from the Gemfile
```

After that, `jekyll` should be available. Check with:

```bash
jekyll --version
```

---

## Build locally (always works, no internet needed)

```bash
cd markdown-cv-2026
jekyll build
```

Output lands in `_site/index.html` (plus the CSS in `_site/media/`).
Open it in a browser:

```bash
open _site/index.html
```

> Want live preview instead of a one-shot build?
>
> ```bash
> jekyll serve
> ```
>
> Then browse to http://localhost:4000 — it rebuilds on every save.

---

## Export a PDF (for job applications)

### Easiest — manual

1. `jekyll build`
2. `open _site/index.html`
3. In the browser: `⌘`+`P` (macOS) or `Ctrl`+`P` (Linux/Windows)
4. "Save as PDF" — the `media/davewhipp-print.css` handles print layout
   automatically, so the screen styling does not bleed into the PDF.

### Automatable — headless Chrome

If you have `google-chrome` / `chromium` installed via Homebrew:

```bash
# macOS
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --no-sandbox \
  --print-to-pdf=cv.pdf \
  "file://$(pwd)/_site/index.html"

# Linux
chromium --headless --disable-gpu --no-sandbox \
  --print-to-pdf=cv.pdf \
  "file://$(pwd)/_site/index.html"
```

That drops `cv.pdf` in the current folder.

---

## Publish to GitHub Pages (online CV)

Your repo is already on GitHub (`master` branch). Two modern options:
GitHub recommends **Option A**.

### Option A — deploy the `master` branch directly (recommended)

GitHub Pages can build Jekyll from the source branch; you do not need a
`gh-pages` branch. This is the cleanest path.

**On GitHub** (only once, in a browser):

1. Go to **https://github.com/dazwic/markdown-cv-2026**
2. **Settings** → **Pages**
3. **Build and deployment** → **Deploy from a branch**
4. Branch: `master`, folder: `/root` → **Save**
5. Wait a minute — the first build is slow. Then open
   **https://dazwic.github.io/markdown-cv-2026**

**From the terminal** (only once, to switch the default branch if you ever rename it):

```bash
gh repo set-default-branch markdown-cv-2026 master
```

> **Every future update** = edit `index.md`, then:
>
> ```bash
> git add index.md
> git commit -m "Update CV"
> git push origin master
> ```
>
> GitHub Pages rebuilds automatically within a minute.

### Option B — classic `gh-pages` branch

Older workflow, still works, but duplicates files on each sync:

```bash
# Build the static site locally
jekyll build

# Push just the build output to gh-pages
mkdir -p .gh_deploy
cp -r _site/* .gh_deploy/
rsync -av --delete .gh_deploy/ /tmp/gh_deploy/
gh repo deploy markdown-cv-2026 /tmp/gh_deploy/ --force

# Or with plain git:
git checkout --orphan gh-pages
rm -rf .git/index; git add -f _site
git commit -m "Deploy static site"
git push -f origin gh-pages
```

---

## Note about the Nextcloud-synced folder

Your `markdown-cv-2026` folder is inside `~/Nextcloud/02_Areas/...`, so
edits to `index.md` are synced to the cloud automatically. That is fine,
but it has one consequence for Git:

- Commits run locally and sync to GitHub only when you `git push`.
- **Do not** `git push` from two machines at the same time or you will
  get a merge conflict on `master`. If you work on multiple devices, one
  device per `git push` is safest.

`.DS_Store` is **not** in your `.gitignore` and may be committed on macOS
machines. If you want to stop that, add it:

```bash
echo ".DS_Store" >> .gitignore
git rm --cached -r .DS_Store 2>/dev/null || true
git commit -m "Ignore .DS_Store"
git push
```

---

## Quick sanity checks after any change

```bash
# Build succeeds with no errors
jekyll build

# Rendered HTML looks right
open _site/index.html

# What changed since last commit
git diff index.md
```
