# albertlg.com

Personal website and blog of Albert López Gálvez: https://albertlg.com 🙋🏻‍♂️

Writing in Spanish, Catalan and English about SEO, AI and LLMs, professional judgement, family and everyday life.

[![Screenshot](https://albertlg.com/img/albertlopez-herobanner.jpg)](https://albertlg.com)

## Stack

- 👨‍💻 [Hugo](https://gohugo.io) (extended) with [Hugo Blox](https://hugoblox.com) modules declared in `go.mod`. Configuration lives in `config/_default/`.
- ⬆️ [Netlify](https://www.netlify.com) builds and publishes the site on every push to `master` (`netlify.toml`).
- 🔎 [Pagefind](https://pagefind.app) search, generated at build time.
- 🤖 `llms.txt` for each language, generated on every build (`layouts/home.llms.txt`, editorial text in `data/llms/`).
- 🌀 Design touches in `assets/css/custom.css`: the logo maze in the home hero, in the background of every page (`layouts/_partials/hooks/body-end/labyrinth.html`) and between home sections. Skill icons from [Font Awesome Free](https://fontawesome.com) (CC BY 4.0) in `assets/media/icons/fa/`.

## Content

- Posts: `content/<lang>/post/YYYY/MM/<slug>.html`, HTML with TOML front matter. Translations share the same `translationKey` across `es`, `ca` and `en`.
- Comic strips (Peti qui peti): `content/<lang>/peti-qui-peti/YYYY/MM/<slug>.html`, a section of its own, apart from the blog lists. Same front matter plus `comic_series`, `comic_number` and `comic_strip`; same root URLs as posts (`/<slug>/`). `_index.md` is the landing page.
- URLs: Spanish at the root (`/<slug>/`), Catalan under `/ca/`, English under `/en/`.
- Images: `static/img/post/` (post body and social cards) and `assets/media/post-images/` (list thumbnails). Use JPG, around 1672×941 px and under 250 KB.
- Interface strings: `i18n/es.yaml`, `i18n/ca.yaml` and `i18n/en.yaml`.

## Local development

Requirements: Hugo extended (version in `netlify.toml`), Go (version in `go.mod`) and Node.js.

```bash
npm ci
./view.sh             # local server, including future-dated posts
hugo --gc --minify    # production build into public/
```

## Automation

- **Build check** (`.github/workflows/build-check.yml`): builds the site on every push with the same versions as Netlify and fails on duplicate URLs, missing key files, broken internal links or broken links in `llms.txt` (`.github/scripts/check_links.py`). It does not deploy.
- **Scheduled posts (Netlify)**: each Netlify build first runs `netlify/scheduled-posts.mjs`, which lists the dates of posts still in the future. The scheduled function `netlify/functions/publish-scheduled.mjs` checks every 30 minutes and calls the build hook (environment variable `BUILD_HOOK_URL`) once one of them is due.
- **Publish scheduled posts (GitHub, backup)** (`.github/workflows/netlify-scheduled-build.yml`): hourly when GitHub runs it, checks whether a post dated in the last 7 days is still missing from the live site and, only then, triggers a Netlify build (`.github/scripts/due_posts.py`). Running it by hand always triggers a build.

## Legacy

`themes/academic/` and the `*.toml.old` files are kept as a reference from the migration away from the Academic theme. The build does not use them.
