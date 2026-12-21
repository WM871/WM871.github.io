# Jason — Academic Portfolio

A lightweight, static academic portfolio for Jason, an AI undergraduate at Great Bay University. The site presents research interests, selected course, collaborative, and personal projects, technical skills, and public project links without requiring a framework, build tool, backend, or third-party service.

## Project structure

- `index.html` — semantic page content, navigation, project descriptions, and metadata.
- `style.css` — responsive dark-theme presentation, layout, typography, and accessibility states.

## Preview locally

From the repository root, start a local HTTP server:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000/](http://localhost:8000/) in a browser. Stop the server with `Ctrl+C`.

## Deploy with GitHub Pages

1. Keep `index.html`, `style.css`, and `README.md` in the root of the public `WM871/WM871.github.io` repository.
2. In the repository, open **Settings → Pages**.
3. Select **Deploy from a branch**, choose the deployment branch, select `/ (root)`, and save.
4. Visit [https://wm871.github.io/](https://wm871.github.io/) after GitHub Pages finishes publishing.
5. Check the deployed page on desktop and mobile after each substantial change.

## Selected project links

- **TypeFlow — English Typing Practice Lab** (personal project): [Source Code](https://github.com/WM871/typing-practice-lab) · [Live Demo](https://wm871.github.io/typing-practice-lab/). The project includes real-time WPM and Accuracy, three practice difficulties, character-level feedback, an on-screen keyboard, mobile input, and locally stored score history with best WPM.
- **Ragdoll Tactics Squad** (collaborative project): [Source Code](https://github.com/berhbro/ragdoll-tactics-squad) · [Live Demo](https://berhbro.github.io/ragdoll-tactics-squad/) · [Personal Contribution, PR #5](https://github.com/berhbro/ragdoll-tactics-squad/pull/5). PR #5 is evidence of a gameplay and controls documentation contribution only; it is not presented as evidence of UI or audio implementation.

## Maintenance

- Keep the page content in `index.html` and presentation rules in `style.css`; no compilation step is needed.
- Update project descriptions only when the work and personal contribution are accurate.
- Add a public repository link only after confirming that it is accessible without an account or invitation.
- Recheck internal anchors, external links, keyboard focus, responsive layout, and contrast after edits.
- Preview with a local HTTP server before publishing.

## Content and privacy principles

This portfolio intentionally shares high-level, verifiable information only. It does not invent publications, awards, affiliations, employment, contact details, results, private datasets, confidential methods, or unfinished features. Ongoing and unpublished work is described at an appropriate level. No analytics, tracking, API keys, forms, or external accounts are used; the only external profile link is Jason’s public GitHub profile: [github.com/WM871](https://github.com/WM871).
