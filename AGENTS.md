# Repository Guidelines

## Mandatory visual QA

For every design change (including navigation, templates, CSS, typography, or visible element removal), build and serve the site locally, then inspect it in a headless browser before declaring completion. Use headless browsers only.

1. Capture before/after screenshots at desktop (1440px), tablet (768px), and mobile (375px) widths. Mobile QA is mandatory for every design change; desktop checks never substitute for it. For shared layout changes, cover the home page, article index, an individual post, and a standalone page.
2. Open and visually inspect the screenshots: check alignment, readable text, wrapping, spacing, images, sidebar, footer, and horizontal overflow. Screenshots alone are insufficient.
3. Exercise navigation, affected links, keyboard focus, and changed interactions. On mobile, verify touch targets, wrapping, image sizing, and absence of horizontal scrolling. Check console errors and failed requests.
4. Fix regressions and repeat affected checks. Report tested pages, viewport sizes, screenshot locations, and any remaining limitations. If browser QA cannot run, explicitly report it as incomplete.

## Project map and content

This is John A. De Goes's Jekyll site. `_config.yml` controls navigation, author details, and permalinks. Root Markdown pages choose Liquid templates in `_layouts/`; shared head, navigation, author bio, footer, and scripts live in `_includes/`.

Add blog posts as `_posts/YYYY-MM-DD-slug.md` with YAML front matter: `layout: post`, `title`, `description`, `category: articles`, and relevant `tags`. The filename supplies the date; `/:categories/:title` creates `/articles/slug`. The home page shows five recent posts; `articles.md` lists all posts by year. Store images in `images/`.

Edit styles in `assets/less/`, then regenerate the checked-in `assets/css/*.min.css`. JavaScript sources in `assets/js/_*.js` and `assets/js/plugins/` compile into `assets/js/scripts.min.js`. Never edit generated `_site/` or Jekyll caches.

Bump `asset_version` in `_config.yml` when replacing portraits, favicons, or stylesheets; their URLs use this version to refresh browser caches.

`_data/videos.yml` supplies `videos.md`: unique YouTube IDs, verified titles, publication dates, and channels. Include technical appearances and Ultimate Coder episodes; sort newest first. `/talks/` redirects to `/videos/`.

## Build and development

- Use current Ruby/Bundler; on macOS, select Homebrew Ruby as documented in `README.md`. Install missing dependencies before attempting a build; do not rely on temporary gem installations.
- `bundle config set --local path .bundle/gems`, then `bundle install`: install persistent checkout-local dependencies. `.bundle/` and `Gemfile.lock` are ignored. For a stale local lockfile, use `BUNDLE_VERSION=system bundle update --all` once.
- `bundle exec jekyll build --disable-disk-cache`: build into `_site/` without modifying tracked caches.
- `bundle exec jekyll serve --disable-disk-cache`: preview at `http://127.0.0.1:4000`; restart after configuration changes.
- For asset changes, `npm install`, then `npx grunt recess` (CSS) or `npx grunt jshint uglify` (JavaScript). `npx grunt dev` watches sources. No automated test suite is configured; verify the build and affected rendered pages.

## Deployment

GitHub Pages builds from `origin/master`, repository root, in `jdegoes/jdegoes.github.io`; `CNAME` sets `degoes.net`. Deployment happens when reviewed source changes reach `master`. Check the Pages build/deployment result and live pages afterward. Preserve `CNAME`; do not commit `_site/`.
