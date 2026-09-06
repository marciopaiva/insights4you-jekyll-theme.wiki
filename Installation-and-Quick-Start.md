# Installation & Quick Start

## 1. Create a new Jekyll site (or use an existing one)

```bash
jekyll new my-website && cd my-website
```

## 2. Add the theme and required plugins to your `Gemfile`

```ruby
source "https://rubygems.org"

gem "jekyll", "~> 4.4"

group :jekyll_plugins do
  gem "insights4you-jekyll-theme"
  gem "jekyll-feed"
  gem "jekyll-seo-tag"
  gem "jekyll-sitemap"
  gem "jekyll-github-metadata"
  gem "jekyll-paginate"   # a declared dependency of the theme's gemspec, required even if you don't use pagination
end

gem "webrick", "~> 1.7"
```

> Tracking the theme from GitHub instead of RubyGems? Use
> `gem "insights4you-jekyll-theme", github: "marciopaiva/insights4you-jekyll-theme"`
> in place of the plain `gem` line, or `path: "../insights4you-jekyll-theme"` for a local checkout.

## 3. Configure `_config.yml`

```yaml
theme: insights4you-jekyll-theme
repository: your-username/your-repo   # NWO used by jekyll-github-metadata

plugins:
  - jemoji
  - jekyll-seo-tag
  - jekyll-sitemap
  - jekyll-feed
  - jekyll-github-metadata

author:
  name: Your Name
  bio: Your one-line bio
  image: https://example.com/your-avatar.jpg
  email: you@example.com
  github: your-username        # cross-referenced against _data/i4y-social-media.yml
  linkedin: your-linkedin-slug
```

See [Configuration Reference](Configuration-Reference) for every key the theme reads.

## 4. Install and run

```bash
bundle install
bundle exec jekyll serve
```

## 5. Deploy

Read [Deploying to GitHub Pages](Deploying-to-GitHub-Pages) before you push - the native GitHub Pages build cannot compile this theme's Sass.

## Try it locally first

The repository ships a working example site:

```bash
git clone https://github.com/marciopaiva/insights4you-jekyll-theme.git
cd insights4you-jekyll-theme
make dev
```

Visit `http://localhost:4000`. `example-site/` is a complete, real reference for every feature covered in this wiki - when in doubt, read how it does it.
