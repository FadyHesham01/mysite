# My Site
#new branch other than main
A simple static website built with HTML and hosted on GitHub Pages.

## Live Link
https://fadyhesham01.github.io/mysite/

## How It Deploys
This repository uses a custom GitHub Actions workflow (`.github/workflows/deploy.yml`).
Whenever changes are pushed or merged into the `main` branch:
1. GitHub Actions checks out the repository.
2. It verifies that `index.html` exists (`test -f index.html`).
3. It uploads the site files and deploys them automatically to GitHub Pages.
