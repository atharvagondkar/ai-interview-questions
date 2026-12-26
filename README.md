# AI Interview Questions

AI PM, AI engineering, forward-deployed PM and forward-deployed engineering interview questions with detailed solutions. Reported vs practice-style is tagged per question; nothing here is leaked.

Live site (once GitHub Pages is enabled): https://atharvagondkar.github.io/ai-interview-questions/

## Build locally

```bash
python3 build_site.py --clean
python3 -m http.server -d _site 8080
```

No dependencies. Content lives in `content/*.md` (front matter: title, group, order).

## Publishing

`.github/workflows/pages.yml` builds and deploys on push to `main`.
One-time setup: **Settings → Pages → Source: GitHub Actions**, then re-run the workflow.
