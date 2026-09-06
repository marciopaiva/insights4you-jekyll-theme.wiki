# Comments with Giscus

Comments are powered by [Giscus](https://giscus.app) - GitHub Discussions-based, no ads, no tracking, no separate account for your readers (they comment with their GitHub account).

## Setup

### 1. Enable Discussions on your repository

Via the UI (**Settings → Features → Discussions**), or via the API:

```bash
gh api -X PATCH repos/your-username/your-repo -f has_discussions=true
```

### 2. Install the giscus GitHub App

Visit **https://github.com/apps/giscus**, click **Install**, and select your repository. This is a one-time authorization step in the browser - there is no API for it.

### 3. Get your `repo_id` and `category_id`

Either use the generator at [giscus.app](https://giscus.app) (it asks for your repo and shows you the exact config), or query the GitHub GraphQL API directly:

```bash
gh api graphql -f query='
query {
  repository(owner: "your-username", name: "your-repo") {
    id
    discussionCategories(first: 10) {
      nodes { id name }
    }
  }
}'
```

Pick a category - **"Announcements"** is a good default for post comments, since (unlike "General") it doesn't let visitors start unrelated top-level discussions; giscus still creates one discussion per page automatically the first time someone comments or reacts.

### 4. Configure `_config.yml`

```yaml
giscus:
  enabled: true
  repo: "your-username/your-repo"
  repo_id: "R_kgDOxxxxxx"
  category: "Announcements"
  category_id: "DIC_kwDOxxxxxx"
  mapping: "pathname"
```

### 5. Mark which posts show comments

```yaml
# per-post front matter, or as a `defaults:` scope for type: posts
comments: true
```

## ⚠️ The `lang` gotcha

giscus.app only supports a **short, specific list of locale codes** for its widget route (`/en/widget`, `/pt/widget`, `/zh-CN/widget`, ...). It does **not** support every regional IETF tag you might have in `site.lang` for SEO purposes - notably, `pt-BR` 404s (only `pt` exists).

When the widget's iframe `src` 404s, giscus.app's own error page comes back with a `Content-Security-Policy: frame-ancestors 'self'` header, which makes the *browser itself* refuse to render it inside your page's iframe. Symptom: the comment widget silently doesn't appear at all, with no obvious error in your own page - you have to open devtools and look for a CSP violation console message to spot it.

**Fix:** if `site.lang` (or `page.lang`) isn't a code giscus actually supports, pin the widget's language explicitly:

```yaml
giscus:
  # ...
  lang: "pt"   # independent of site.lang: "pt-BR" above
```

The theme's `_includes/utils/comments.html` reads `site.giscus.lang` first, before falling back to `page.lang` / `site.lang` / `"en"` - so this only needs setting when your real site language isn't on giscus's list as-is.

## Verifying it actually works

Load a post with `comments: true` and open devtools console. A **healthy** first load (no comments yet) looks like:

```
[giscus] Discussion not found. A new discussion will be created if a comment/reaction is submitted.
```

That's normal - not an error. You should see the comment box, reactions row, and a "0 comments" counter render below your post content. If instead you see a CSP `frame-ancestors` violation and nothing renders, revisit the `lang` gotcha above; if you see a different failure, double check the app is installed (step 2) and Discussions are enabled (step 1).
