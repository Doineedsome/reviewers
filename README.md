# Reviewer Hub

A static, GitHub Pages-ready collection of five Grade 9 reviewers. The hub and guides are plain HTML/CSS/JavaScript; there is no build step.

## Contents

- `index.html` — searchable reviewer hub
- `math-reviewer.html` — Grade 9 Mathematics
- `trigonometry-reviewer.html` — Trigonometry & Precalculus
- `ict-reviewer.html` — Electronics 9 / ICT
- `economics-reviewer.html` — Ekonomiks 9
- `science-reviewer.html` — Grade 9 Science
- `.nojekyll` — lets GitHub Pages serve files as-is

## Preview locally

Open `index.html` in a modern browser. All pages are standalone. The Trigonometry & Precalculus guide uses MathJax from jsDelivr to render its LaTeX equations, so that equation rendering needs an internet connection; other site features work offline.

## Deploy with GitHub Pages

1. Create a GitHub repository and upload the files in this folder to the repository root.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and `/(root)`, then save.
4. After GitHub Pages publishes the site, open the URL shown in the Pages settings.

The site is static; no build workflow or package installation is required.
