# Madhu's Data Journal

Built with Jekyll on GitHub Pages.

## Add a post

1. Create a file in `_posts/` named `YYYY-MM-DD-your-slug.md`.
2. Start it with this front matter:

   ```yaml
   ---
   title: "Your post title"
   date: 2026-12-11 12:00:00 +0530
   description: "One sentence shown in lists and link previews."
   category: "Oracle troubleshooting"
   tags: ["Oracle Database", "Database migration"]
   ---
   ```

   `category` and `tags` are optional. A post without them still appears in the list.

3. Write the body in Markdown below the front matter.

Nothing else needs editing. The homepage, "All posts" page, previous/next links, read times, and RSS feed update automatically.

## Change the site details

Edit `_config.yml`: `title`, `description` (the tagline), `author`, and `github_username`.

The homepage hero topics and About text are in `_layouts/home.html`.

## Preview locally

```sh
bundle exec jekyll serve
```

Then open http://localhost:4000.
