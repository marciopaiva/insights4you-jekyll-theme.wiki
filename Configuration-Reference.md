# Configuration Reference

Every `site.*` key the theme's layouts/includes actually read, grouped by purpose.

## Identity / SEO

```yaml
title: "Your Site"
description: "Shown in <meta description>, the banner comment, and as a fallback for page.description."
keywords: "comma, separated, keywords"   # <meta name="keywords"> - only emitted if set
lang: "en"                                # <html lang="...">; falls back to "en"
homepage: "https://example.com"           # used in the utils/banner.html HTML comment
```

## Theme visuals

```yaml
themeColor: "#206bc4"     # <meta name="theme-color">, msapplication-TileColor
useIconfont: false        # true = load @tabler/icons-webfont from a CDN; false (default) = inline SVGs from _data/i4y-icons.json
layout-dark: false        # initial dark/light state (page front matter `layout-dark:` overrides this per page)
```

Dark/light mode itself is fully client-side after the initial render: a floating button opens a "Theme Builder" panel (color mode, accent color, font family, gray base, corner radius), all persisted to `localStorage`. `layout-dark` only avoids a flash of the wrong theme on first load.

## Author / profile card

`_includes/card/profile.html` renders `site.author.name`, `.bio`, `.image`, and then loops over **every other key** under `author:`, cross-referencing it with `_data/i4y-social-media.yml` (bundled with the theme: `behance`, `dribbble`, `email`, `github`, `github-sponsor`, `linkedin`; add more keys to your own `_data/i4y-social-media.yml` override if you need others). Any `author:` key that doesn't have a matching entry there is silently skipped - it won't render as a broken icon.

```yaml
author:
  name: Your Name
  bio: Your one-line bio
  image: https://example.com/avatar.jpg
  email: you@example.com
  github: your-username
  github-sponsor: your-username
  linkedin: your-linkedin-slug
```

## GitHub-powered projects (`jekyll-github-metadata`)

```yaml
repository: "your-username/your-repo"   # the NWO the plugin resolves against - set this explicitly
```

Don't rely on a `github: user: ...` key - it isn't recognized by the plugin. See [Projects](Projects) for the full mechanics, auth, and rate-limit notes.

## Navigation

`_includes/layout/navbar.html` builds its menu from **every HTML page in the site**, sorted by front matter `weight`. Use `nav_exclude` to hide specific pages from that menu (wildcards allowed):

```yaml
nav_exclude:
  - pages/tags.html
  - pages/404.html
  - pages/index.md   # if the logo already links home, you may not want a duplicate "Home" entry
```

```yaml
open_new_tab: true   # pages whose front matter sets external_url open in a new tab
```

## Collections

```yaml
collections:
  projects:
    output: true
    permalink: /projects/:name
```

See [Projects](Projects) for the front matter contract each `_projects/*.md` file follows.

## Comments (Giscus)

```yaml
giscus:
  enabled: true
  repo: "your-username/your-repo"
  repo_id: ""
  category: "Announcements"
  category_id: ""
  mapping: "pathname"
  lang: "pt"   # optional - see note below
```

Full setup walkthrough (enabling Discussions, installing the app, finding `repo_id`/`category_id`, and a real 404 gotcha with regional language codes): [Comments with Giscus](Comments-with-Giscus).

## UI strings (i18n)

```yaml
# no _config.yml key - override the whole file instead:
# _data/i4y-strings.yml
# _data/i4y-errors.json
```

See [Translating the UI](Translating-the-UI).

## Plugins

```yaml
plugins:
  - jemoji
  - jekyll-seo-tag
  - jekyll-sitemap
  - jekyll-feed
  - jekyll-github-metadata
```

If you deploy via `remote_theme` (native GitHub Pages / GitHub Actions with `jekyll-remote-theme` in your own Gemfile) add that too:

```yaml
remote_theme: your-username/your-theme-fork
plugins:
  - jekyll-remote-theme
  # ...the rest
```

`jekyll-remote-theme` also requires your **own** Gemfile to list every one of the theme's own runtime dependencies (`jekyll-paginate` included, even unused) - it tries to `require` each of them at build time.

## Build

```yaml
markdown: kramdown
sass:
  style: compressed
  load_paths:
    - _sass
```

## Bundled `_data/*` files (not `_config.yml` keys, but load-bearing)

These ship with the theme gem/remote checkout. Don't delete them unless you're intentionally overriding the whole file with your own version of the same name (site data of a given filename takes precedence over the theme's):

| File | Powers |
|---|---|
| `_data/i4y-icons.json` | Nearly every icon in the theme (`ui/icon.html`) |
| `_data/i4y-illustrations.json` | Error/empty-state illustrations (`ui/illustration.html`) |
| `_data/i4y-colors.json` | The color-scheme swatches in the Theme Builder panel |
| `_data/i4y-social-media.yml` | Icon/URL lookup for `author:` keys on the profile card |
| `_data/i4y-strings.yml` | Every translatable UI label - see [Translating the UI](Translating-the-UI) |
| `_data/i4y-errors.json` | Per-error-code title/description/illustration for `layout: error` pages |

## Page front matter

See [Layouts & Front Matter](Layouts-and-Front-Matter) for the full reference (`weight`, `icon`, `layout-wrapper-full`, `custom_css`/`custom_js`, etc).
