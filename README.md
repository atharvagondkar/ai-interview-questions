# AI Interview Questions

AI PM, AI engineering, forward-deployed PM and forward-deployed engineering interview questions with detailed solutions. Reported vs practice-style is tagged per question; nothing here is leaked.

Live site: https://atharvagondkar.github.io/ai-interview-questions/

## Build locally

```bash
python3 build_site.py --clean
python3 -m http.server -d _site 8080
```

No dependencies. Content lives in `content/*.md` (front matter: title, group, order).

## Publishing

GitHub Pages deploys from branch `main`, folder `/docs` (free branch deploy).
After editing `content/*.md`, rebuild and sync the static output before pushing:

```bash
python3 build_site.py --clean
rsync -a --delete _site/ docs/
```
