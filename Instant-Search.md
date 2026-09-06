# Instant Search

`_includes/utils/search.html` is a dependency-free, client-side filter over any existing card grid - no build step, no generated JSON index, no external service. It works by comparing the already-rendered text of each direct child of a container element against what's typed into a search box, showing/hiding matches live.

## Usage

Place it directly above the grid you want to filter:

```liquid
{% include utils/search.html target=".row-cards" placeholder="Search posts..." %}
<div class="row row-cards">
  <!-- ...your cards... -->
</div>
```

| Parameter | Default | Effect |
|---|---|---|
| `target` | `.row-cards` | CSS selector for the container whose **direct children** get filtered. |
| `placeholder` | `site.data.i4y-strings.search.placeholder`, then `"Search..."` | Input placeholder / `aria-label`. |

## How it works

- One `<input type="search">` per page (you can add more than one, each with its own `target`).
- On every keystroke, it lower-cases the query and each item's full `textContent`, and toggles the item's `hidden` attribute based on a plain substring match.
- No indexing, no fetch, no dependency on post metadata being exposed as JSON - it searches whatever's already visible in the DOM, so it automatically stays in sync with however you render the cards.

## Where it makes sense

It's built for the [Blog](Blog) listing (see the example there), but works on **any** grid of cards - the [Projects](Projects) page's "Local Projects" section, for instance. It's not meant for very large collections (hundreds of posts): the whole grid is still rendered up front and filtered in the browser, not paginated or lazily loaded.

## Translating the placeholder

Set `search.placeholder` in your own `_data/i4y-strings.yml` override, or just pass `placeholder="..."` explicitly on the include call - see [Translating the UI](Translating-the-UI).
