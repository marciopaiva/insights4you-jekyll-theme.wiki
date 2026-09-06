# Deploying to GitHub Pages

## Why the native build doesn't work

GitHub Pages' "Deploy from a branch" option builds your site with the `github-pages` gem, which pins:

- `jekyll (= 3.10.0)`
- `jekyll-sass-converter (~> 1.0)` - the legacy **Ruby Sass** engine

This theme is built on Tabler / Bootstrap 5.3+, whose SCSS uses the Dart-Sass module system (`@use`, `@forward`, namespaced calls like `color.adjust($color, ...)`). Ruby Sass doesn't understand any of that syntax. The build fails with something like:

```
Sass::SyntaxError: Invalid CSS after "...ken-dark: color": expected selector or at-rule, was ".adjust($dark, ..."
```

There is no `_config.yml` setting that fixes this - it's a hard constraint of GitHub's native build environment. The fix is to build the site yourself, with a modern Jekyll + Dart Sass, and hand GitHub Pages the finished static files.

## The fix: deploy via GitHub Actions

1. In your repository: **Settings → Pages → Source → "GitHub Actions"** (not "Deploy from a branch").
2. Add `.github/workflows/pages.yml`:

```yaml
name: Deploy Jekyll site to Pages

on:
  push:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: "3.2"
          bundler-cache: true
      - id: pages
        uses: actions/configure-pages@v5
      - env:
          JEKYLL_ENV: production
          PAGES_REPO_NWO: ${{ github.repository }}
          JEKYLL_GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: bundle exec jekyll build --baseurl "${{ steps.pages.outputs.base_path }}"
      - uses: actions/upload-pages-artifact@v3
        with:
          path: _site

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

3. Your `Gemfile` must resolve to a **modern** `jekyll-sass-converter` - i.e. don't depend on the `github-pages` gem. A plain `gem "jekyll", "~> 4.4"` plus the plugins you need (see [Installation & Quick Start](Installation-and-Quick-Start)) pulls in `jekyll-sass-converter` 3.x / `sass-embedded`, which handles Dart-Sass syntax correctly.

## `JEKYLL_GITHUB_TOKEN` matters

`jekyll-github-metadata` (used by the [Projects](Projects) page's GitHub-repos grid) is rate-limited to 60 unauthenticated requests/hour per IP. GitHub Actions runners share IPs, so unauthenticated builds can silently come back with an empty repos grid. Passing `secrets.GITHUB_TOKEN` (as in the workflow above) raises that to 5,000/hour and requires no setup on your end - it's automatically available in every Actions run.

## `actions/configure-pages` and `--baseurl`

If your site is a **project page** (`your-username.github.io/some-repo/`, not the root `your-username.github.io/`), Jekyll needs to know that path prefix to generate correct internal links. `actions/configure-pages` detects this automatically and exposes it as `steps.pages.outputs.base_path` - that's why the workflow above passes `--baseurl "${{ steps.pages.outputs.base_path }}"` rather than hardcoding a `baseurl:` in `_config.yml`. Leave `baseurl: ""` in `_config.yml` and let the workflow handle it; that way the same config works whether the repo ends up hosted at the root or under a path.

## First deploy checklist

- [ ] `Settings → Pages → Source` is "GitHub Actions" (not "Deploy from a branch")
- [ ] `Gemfile` does **not** depend on the `github-pages` gem
- [ ] `.github/workflows/pages.yml` exists and matches the shape above
- [ ] `repository:` is set correctly in `_config.yml` (see [Configuration Reference](Configuration-Reference))
- [ ] First push to `main` triggers a run under the repo's **Actions** tab - watch it for the actual error if something's still wrong
