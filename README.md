# Gowtham Srinivasan — Portfolio

A static portfolio site. No build step — plain HTML/CSS/JS.

## Before you publish

- Open `index.html` and replace `REPLACE-WITH-YOUR-LINKEDIN` in the Contact
  section with your actual LinkedIn URL.
- Your resume lives at `assets/resume.pdf`. Swap the file (keep the same name)
  any time you update it, and the download/resume links will keep working.

## Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `gowtham-portfolio`).
2. Push these files to it:
   ```bash
   cd portfolio-site
   git init
   git add .
   git commit -m "Initial portfolio site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. On GitHub: go to the repo's **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Set **Branch** to `main` and folder to `/ (root)`, then **Save**.
6. After a minute or two, your site will be live at:
   `https://<your-username>.github.io/<repo-name>/`

If you'd rather your site live at `https://<your-username>.github.io` directly
(no repo name in the URL), name the repository exactly
`<your-username>.github.io` instead.

## Making changes later

Edit `index.html` for content, `styles.css` for colors/layout/spacing, and
`script.js` for behavior — then commit and push; GitHub Pages redeploys
automatically on every push to `main`.
