# Insights4YOU Jekyll Theme

A Jekyll theme built on [Tabler](https://tabler.io) (Bootstrap 5), with a blog, a projects page (local + GitHub-powered), Giscus comments, instant search, dark/light mode, and translatable UI strings.

- [Installation & Quick Start](Installation-and-Quick-Start)
- [Configuration Reference](Configuration-Reference)
- [Deploying to GitHub Pages](Deploying-to-GitHub-Pages)
- [Layouts & Front Matter](Layouts-and-Front-Matter)
- [Blog](Blog)
- [Projects](Projects)
- [Comments with Giscus](Comments-with-Giscus)
- [Instant Search](Instant-Search)
- [Translating the UI (i18n)](Translating-the-UI)

See also: [README](https://github.com/marciopaiva/insights4you-jekyll-theme#readme), [CHANGELOG](https://github.com/marciopaiva/insights4you-jekyll-theme/blob/main/CHANGELOG.md), [example site source](https://github.com/marciopaiva/insights4you-jekyll-theme/tree/main/example-site).

## Requirements

- Ruby >= 3.2.2
- Jekyll >= 4.4, < 5.0
- Bundler ~> 2.4

## The one thing you need to know before you start

**This theme does not build on GitHub Pages' native "Deploy from a branch" option.** That build pins Jekyll to 3.10 and its Sass converter to the legacy Ruby Sass line, which can't compile the Dart-Sass module syntax (`@use`, `color.adjust(...)`) that Bootstrap 5.3+ uses. You must deploy via **GitHub Actions** instead. Full workflow: [Deploying to GitHub Pages](Deploying-to-GitHub-Pages).
