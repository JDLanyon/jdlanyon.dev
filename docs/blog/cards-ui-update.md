---
title: Cards With Images
date: 2026-11-08
description: Convention-based thumbnails, and the three CSS overrides it took to widen the page
tags: ["meta", "vitepress", "design"]
---

# Cards Without Images? :(

My projects page had been feeling empty for a while and I hadn't noticed, every `<Card>` rendered with a description, tags and a repo link but no image.

## The missing prop

The projects page is generated at build time. I write `[[slug]]` in markdown, and a plugin reads each project's frontmatter, emitting one `<CardGrid>`:

```js
const items = slugs.map(buildItem);
const cardGrid = `<CardGrid :items='${serialiseItems(items)}' />`;
```

`buildItem` was assembling `title`, `description`, `tags`, `repo`, `date` yet the components received no `thumbnail` thus rendered nothing.

## Convention over frontmatter

I keep my project notes in Obsidian and write them fairly tersely. Requiring a `thumbnail:` line in every project's frontmatter is great but I'd like image discovery so I don't have to remember it. If I forget and there's images that could be used we use it.

So the plugin looks for a file before it looks at frontmatter:

- No `thumbnail` field? Check `/projects/<slug>/thumbnail.png`.
- `thumbnail: other.png`? Resolve it inside that project's own folder.
- `thumbnail: https://…` or `/absolute.png`? Use it verbatim, no disk check.

Drop a `thumbnail.png` in the project's asset folder and it appears. My Obsidian notes stay clean and I don't have to think about it again. 😁

## What if there's no usable image?

There was a subtle bug in the "no image" case. `.lotus-card-media` has a fixed `aspect-ratio` and a background colour, so a missing file doesn't collapse the media area, it would render a correctly-sized empty rectangle.

```js
// Omit the prop entirely when nothing resolves, rather than
// passing an empty string and getting a blank box.
const thumbnail = resolveThumbnail(slug, meta);
if (thumbnail) item.thumbnail = thumbnail;
```

So the resolver returns `undefined` when a file genuinely doesn't exist, and the card is only given a thumbnail prop when there's something to point it at. Projects without art now collapse cleanly instead of reserving space for no picture.

## Then the page got wider

Once the cards had images I could see the second issue: the grid was capped at about two columns on my display, sitting in a narrow column with a lot of dead space either side (not cool).

VitePress caps prose at 688px through a scoped rule that ships in its own stylesheet:

```css
.VPDoc.has-aside .content-container[data-v-3f2a1b]{max-width:688px}
```

That attribute selector is worth reading carefully. It's two classes plus an attribute, so it scores (0,3,0), and it's bundled *after* my `custom.css`, which means an equal-specificity override loses on source order alone. This is the thing that got me when initially trying to widen a VitePress page and seeing nothing happen.

The fix was to out-score it rather than shout `!important` at it. Repeating the class raises my selector to (0,4,0):

```css
.VPDoc.has-aside .content-container.content-container.content-container {
  max-width: none;
}
```

The same trick was needed in three other places. The sidebar is sized by `.VPSidebar[data-v-…]` (0,2,0), so narrowing the rail meant `.VPSidebar.VPSidebar.VPSidebar`. The card grid is set by the library's own `.lotus-card-grid` rule, which loads last at (0,1,0), so `.vp-doc .lotus-card-grid` takes it cleanly at (0,2,0).

Every one of these is a specificity calculation. I verified each by grepping the built CSS and comparing scores and source positions, which is also how I found that a couple of my earlier overrides had been silently losing for months.

## Three across

With the cap gone, the grid is explicit rather than left to `auto-fill`:

```css
@media (min-width: 80rem) {
  .vp-doc .lotus-card-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
}
@media (min-width: 48rem) and (max-width: 79.99rem) {
  .vp-doc .lotus-card-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
```

Three across on a wide display, two on a laptop, one on a phone. `minmax(0, 1fr)` rather than `1fr` so a long unbroken string in a card title can't push and be greedy for space, keeping everything nice and responsive.

## What I'd take from this

The missing image responsible for started this was one omitted line in a `buildItem` function and the layout bug was the same, CSS that loses a specificity contest doesn't fail, it just quietly does nothing.

Both needed me to look at the actual rendered output and ask why it looked wrong, rather than trusting that the code ran. A cheap reminder that "it built successfully" is not the same as "it works".