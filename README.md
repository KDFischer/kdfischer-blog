# kdfischer-blog

KDFischer GitHub Pages to create a minimalistic weblog.

## Theme

This blog uses the theme [minima](https://github.com/jekyll/minima/blob/2.5-stable/README.md)

## Usage

### Folder structure

- `_posts/`: Published blog posts. Jekyll expects filenames such as `YYYY-MM-DD-title.md` or `.html`. Front matter typically defines `layout`, `title`, and `date`.
- `_drafts/`: Unpublished posts. Draft files have no date in their filename, and Jekyll includes them only when running the site with `--drafts`.
- `assets/`: Static assets such as images and files referenced by posts or pages. Jekyll copies these files to the generated site.

For best results, store assets for a post in a matching subfolder under `assets/`, for example `assets/posts/2026-12-21-hello-world/`. This keeps post-specific images and files organized and makes their paths predictable.

### Unpublishing posts

To unpublish a post, move its file from `_posts/` to `_drafts/` or remove it from the repository. Add `published: false` to the front matter if the file remains in `_posts/`.

### Front matter

Front matter is the YAML block at the beginning of a post, enclosed by `---` lines. Common fields include `layout` (the page layout), `title` (the displayed heading), `date` (the publication date), `categories` (broader, hierarchical topic groups), `tags` (specific keywords), `permalink` (a custom post URL), and `published` (set to `false` to keep a post unpublished).

`assets` is not a standard Jekyll front matter field. Jekyll recognizes custom fields and makes them available to layouts and templates, so a post may define `assets:` for site-specific handling. For example:

```yaml
assets: /assets/posts/2026-12-21-hello-world/
```

This only becomes functional if the layout or Jekyll plugin uses `page.assets` (or `post.assets` in a template).

