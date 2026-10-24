# Personal GitHub Homepage (Week 05)

A static personal homepage built with HTML and CSS. No build step, accounts, API keys, or dependencies are required to preview it.

## Preview locally

Open `index.html` directly in a browser, or run `python -m http.server 8000` from this directory and open http://localhost:8000/.

## Publish on GitHub Pages

1. Replace any generic content you want to personalize. In particular, change the `Visit GitHub` link in `index.html` to your own public GitHub profile.
2. Create a **public** repository named `<your-username>.github.io` (replace placeholder with your exact GitHub username).
3. Upload these three files (`index.html`, `style.css`, `README.md`) to the root of that repository.
4. Open repository **Settings > Pages**. Set the source to **Deploy from a branch**, choose your default branch and `/ (root)`, and save, if not already configured.
5. Open `https://<your-username>.github.io/` and verify the page loads with CSS.

## Known limitations

This is a static site without a contact form or backend. The default GitHub link must be personalized. GitHub Pages publication may take several minutes.
