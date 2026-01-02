# Fasttracker Timer

Simple browser timer with day/hour/minute/second display.

## Run locally
- From the repo root: `python3 -m http.server 8000`
- Open `http://localhost:8000/` to use the app.

## Deploy on GitHub
1) Commit and push to a GitHub repo (any branch name works).  
2) In the repo settings, enable GitHub Pages with source set to the repository root (or `/docs` if you move `index.html` there).  
3) After GitHub builds the site, your timer is live at the Pages URL shown in settings.

## Notes
- No build step or dependencies; `index.html` is all you need.
- Safe to host from any static server (S3, Netlify, Vercel static, etc.).
