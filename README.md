# Blog

Built with Jekyll on GitHub Pages.

## Add a post

1. Create a file in `_posts/` named `YYYY-MM-DD-your-slug.md`.
2. Start it with this front matter:

   ```yaml
   ---
   title: "Your post title"
   date: 2026-12-11 12:00:00 +0530
   description: "One sentence shown in lists and link previews."
   ---
   ```

3. Write the body in Markdown below the front matter.

Nothing else needs editing. The homepage, "All posts" page, previous/next links, and RSS feed update automatically.

## Preview locally

```sh
bundle exec jekyll serve
```

Then open http://localhost:4000.
