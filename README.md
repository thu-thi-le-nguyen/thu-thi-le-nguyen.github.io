# Thu Nguyen — Academic Webpage

Minimal static academic webpage for **Thu Nguyen**, Assistant Professor in the Department of Mathematics and Statistics at UMBC.

## Structure

- `index.html` — Single-page static HTML content
- `styles.css` — Responsive minimal styling with UMBC black and gold accents
- `assets/thu_nguyen.jpg` — Profile photo
- `.nojekyll` — Disables Jekyll preprocessing on GitHub Pages

## Deploy to GitHub Pages

1. Create a **public** repository on GitHub named **`thu-thi-le-nguyen.github.io`** under the `thu-thi-le-nguyen` account (leave it empty—do not initialize with a README or license).
2. From this directory, push `main` (`origin` is already configured to `https://github.com/thu-thi-le-nguyen/thu-thi-le-nguyen.github.io.git`):

```bash
git push -u origin main
```

*(If you prefer SSH authentication, run `git remote set-url origin git@github.com:thu-thi-le-nguyen/thu-thi-le-nguyen.github.io.git` before pushing.)*

3. In the repository on GitHub, open **Settings → Pages**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` and `/ (root)`
   - Click **Save**.

Within a minute or two, the site will be live at **https://thu-thi-le-nguyen.github.io/**.

## Local Preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in a browser.
