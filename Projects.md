# Projects

The projects page (`{% include utils/projects.html %}`) shows **two** independent sources of projects on the same page:

1. Your GitHub repositories that have at least one star, fetched automatically.
2. Your own hand-curated `projects` collection.

## 1. GitHub-starred repositories (automatic)

Powered by `jekyll-github-metadata`, which populates `site.github.public_repositories` at build time. The include filters to `stargazers_count > 0`, sorts by `updated_at` (newest first), and shows up to 6.

**Setup:**

```yaml
# _config.yml
repository: "your-username/your-repo"   # explicit NWO - don't rely on git origin detection alone
plugins:
  - jekyll-github-metadata
```

**Auth (recommended, avoids the 60 req/hour unauthenticated limit):**
- On GitHub Actions: pass `JEKYLL_GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}` as a build-step env var (see [Deploying to GitHub Pages](Deploying-to-GitHub-Pages)) - no setup needed, it's provided automatically.
- Locally: `export JEKYLL_GITHUB_TOKEN=ghp_xxx` (a personal access token with `public_repo` scope) before `bundle exec jekyll build`/`serve`.

**If it comes up empty:** either none of your repos have a star, the token is missing/rate-limited (falls back to the "Unable to load repositories" alert, not a build failure), or `repository:` doesn't match a real repo you own.

## 2. Local projects (curated)

Declare the collection:

```yaml
collections:
  projects:
    output: true
    permalink: /projects/:name
```

Then add files under `_projects/`:

```yaml
---
name: My Project
tools: [Rust, Tauri]
image: /assets/images/my-project.png   # optional
description: One or two sentences about it.
external_url: https://github.com/you/my-project
---
```

- **`external_url` set** → the card's button links straight there (opens in a new tab).
- **`external_url` omitted** → the button links to the file's own generated page instead (`/projects/:name`), and anything you write below the front matter becomes that page's body - useful for a project that deserves a full write-up with screenshots, not just a card.

```yaml
---
name: The Movies Project
tools: [C#, XML, WPF]
image: https://example.com/preview.png
description: Shown on the card.
---

# Full markdown body here

Rendered as this project's own detail page, since there's no `external_url`.
```

## Page setup

```html
---
layout: default
title: Projects
permalink: /projects/
weight: 1
icon: building-fortress
---

{% include utils/projects.html %}
```

That's the entire page - both project sources are handled by the one include.
