# Blog

## What the theme provides

- `_layouts/post.html`: title, date, tags, content, then Giscus comments if enabled (see [Comments with Giscus](Comments-with-Giscus)).
- A simple `site.tags` grouping pattern for a tags page.

There's **no bundled blog-listing page** shipped as a theme include, on purpose - a card grid over `site.posts` is short enough that owning it directly in your own `pages/blog.html` gives you full control over layout, without needing a configuration surface for something this small.

## A blog listing page

```html
---
layout: default
weight: 2
title: Blog
icon: blockquote
permalink: /blog/
---

<header class="hero">
  <div class="container">
    <h1 class="hero-title">Blog</h1>
    <p class="hero-description mt-1">{{ site.description | strip_html }}</p>
  </div>
</header>

<main class="page-body">
  <div class="container-xl">
    {% if site.posts and site.posts.size > 0 %}
      {% include utils/search.html target=".row-cards" placeholder="Search posts..." %}
      <div class="row row-cards">
        {% for post in site.posts %}
          <div class="col-md-6 col-lg-4">
            <article class="card h-100">
              <div class="card-body">
                <div class="text-muted mb-2">
                  <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %d, %Y" }}</time>
                </div>
                <h3 class="card-title">
                  <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
                </h3>
                <p class="text-muted">
                  {{ post.description | default: post.excerpt | strip_html | truncate: 150 }}
                </p>
                {% if post.tags and post.tags.size > 0 %}
                  <div>
                    {% for tag in post.tags limit: 4 %}
                      <span class="badge badge-outline mx-1">{{ tag }}</span>
                    {% endfor %}
                  </div>
                {% endif %}
              </div>
              <div class="card-footer">
                {% include ui/button.html href=post.url block=true color="text-primary" class="bg-primary-lt" text="Read more" icon="arrow-right" %}
              </div>
            </article>
          </div>
        {% endfor %}
      </div>
    {% else %}
      <div class="alert alert-info">
        <h3>No posts yet</h3>
      </div>
    {% endif %}
  </div>
</main>
```

This is exactly the pattern used in `example-site/pages/blog.html` and in the theme author's own sites - copy it as a starting point.

## Pagination

`jekyll-paginate` is a declared dependency (required by `jekyll-remote-theme`'s dependency check even if you never enable it - see [Configuration Reference](Configuration-Reference)), but note its real limitation if you do want to use it: the classic `jekyll-paginate` gem **only paginates a page named `index.html`/`index.md` at the site root** - it will not paginate an arbitrary page like `pages/blog.html`. For a small number of posts, skip pagination entirely (as above). If you need real pagination on a non-root blog page, use `jekyll-paginate-v2` instead (not bundled by this theme, and not compatible with `jekyll-paginate` in the same Gemfile).

## Tags page

```html
---
layout: default
title: Tags
permalink: /blog/tags
---

<header class="hero">
  <div class="container">
    <h1 class="hero-title">Tags</h1>
  </div>
</header>

<main class="page-body">
  <div class="container-xl">
    {% assign all_tags = site.tags | sort %}
    {% for tag in all_tags %}
      <h2 id="{{ tag[0] | slugify }}">{{ tag[0] }}</h2>
      <div class="row row-cards mb-4">
        {% assign tag_posts = tag[1] | sort: 'date' | reverse %}
        {% for post in tag_posts %}
          <div class="col-md-6 col-lg-4">
            <a href="{{ post.url | relative_url }}" class="card h-100 text-decoration-none">
              <div class="card-body">
                <div class="text-muted mb-1">{{ post.date | date: "%b %d, %Y" }}</div>
                <h3 class="card-title">{{ post.title | escape }}</h3>
              </div>
            </a>
          </div>
        {% endfor %}
      </div>
    {% endfor %}
  </div>
</main>
```
