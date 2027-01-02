# seekopenair.com

GitHub Pages builds this site with Jekyll. There is nothing to install: push to `main` and it publishes.

## Add a blog post

Add one file to `_posts` named `YEAR-MONTH-DAY-short-name.md`. It becomes `/blog/short-name/` and shows up on the blog, its project page and the sitemap by itself.

```
---
title: "Your title"
date: 2027-01-15
description: "One sentence for search results."
projects: [f250]
youtube: VIDEO_ID
instagram: p/POST_ID
photos:
  - file: short-name-1.jpg
    alt: "What the photo shows"
---
Write the post here.
```

- `projects` can be `camper`, `tacoma` or `f250`. Leave it out for anything else.
- Every post needs `youtube` or `photos`, since that is its thumbnail. Delete the lines you don't need.
- For a YouTube Short, add `short: true`.
- Photos go in `photos/posts`. Keep them small (480 pixels wide).
- `thin: true` keeps a post with almost no words out of search results.

## Footer

Every page shares one footer: links and text are in `_includes/footer.html`, styles in `footer.css`. The copyright year updates when the site builds.

## Google Analytics

The tag lives in `_includes/analytics.html` and the Measurement ID is `ga_id` in `_config.yml`. Blog posts and pages that use a layout get it by themselves. A new page with `layout: null` needs `{% include analytics.html %}` in its `<head>`.
