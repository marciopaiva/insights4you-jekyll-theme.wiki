# Layouts & Front Matter

## Layouts

| Layout | Chain | Use it for |
|---|---|---|
| `base` | (root) | The full `<html>` document - head, navbar, footer, scripts. You'll never set this directly. |
| `default` | → `base` | Standard pages: home, about, projects, blog listing. |
| `post` | → `default` | Blog posts: renders title, date, tags, content, then Giscus comments if enabled. |
| `error` | → `default` | Error pages. Pulls copy/illustration from `_data/i4y-errors.json` via `page-error`. |

## Front matter reference

| Key | Applies to | Effect |
|---|---|---|
| `layout` | any page | `default`, `post`, or `error`. There is no `home` or `page` layout in this theme - don't carry those over from a different theme's scaffolding. |
| `weight` | any page | Its position in the navbar (lower = earlier). Every page in the site (`site.html_pages`) participates, sorted by this. |
| `icon` | any page | Tabler icon name shown next to its navbar entry (blank if omitted or unknown). |
| `external_url` | any page | Its navbar entry links here instead of `page.url`. Combine with `site.open_new_tab: true` to open in a new tab. |
| `title` | any page | `<title>`, Open Graph/Twitter tags, and (for `type: projects` pages without one) falls back to the collection item's `name`. |
| `description` | any page | Overrides `site.description` for this page's meta tags. |
| `image` | any page | Overrides the OG/Twitter image for this page (falls back to `site.author.image`, then `/assets/images/default-image.jpg` - that file doesn't ship with the theme, so provide your own or always set `image`/`site.author.image`). |
| `lang` | any page | Overrides `site.lang` for `<html lang>` on this page only. |
| `layout-dark` | any page | Forces dark (`true`) or light (`false`) as this page's *initial* render state, overriding `site.layout-dark`. |
| `html-class` | any page | Extra class(es) on `<html>`. |
| `no-container` | page or layout front matter | Removes the `.container-xl` wrapper around the page body. |
| `layout-wrapper-full` | page or layout front matter | Swaps the full-width container for a centered `.card` wrapper with a `.markdown` body class - the shape long-form content (posts, About pages) usually wants. |
| `custom_css` / `custom_js` | any page | Arrays of extra file names (no extension) resolved to `/assets/{css,js}/<name>.{css,js}` and loaded on this page only. |
| `comments` | posts | Shows the Giscus widget on this post specifically (also requires `site.giscus.enabled: true` - see [Comments with Giscus](Comments-with-Giscus)). |
| `page-error` | pages with `layout: error` | The error code (as a string or number - the layout coerces it) used to look up `_data/i4y-errors.json`. |

## A minimal post

```markdown
---
title: "My First Post"
description: "One or two sentences for the meta description and blog listing excerpt."
tags: [Example, Jekyll]
comments: true
---

Post body in Markdown.
```

Set sane defaults once in `_config.yml` instead of repeating `layout: post` on every file:

```yaml
defaults:
  - scope:
      path: ""
      type: "posts"
    values:
      layout: "post"
      layout-wrapper-full: true
      comments: true
```

## A minimal page

```markdown
---
layout: default
title: About
permalink: /about/
weight: 3
icon: user
---

{% include card/profile.html %}

Your content here.
```
