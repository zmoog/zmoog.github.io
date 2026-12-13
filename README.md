# Practical Nerdery

This is my personal blog.

## Run locally

Use the Hugo version pinned in `.tool-versions`. GitHub Pages uses Hugo Extended
at the same version. From the repository root:

```sh
git submodule update --init --recursive
hugo serve
```

## Commonplace entries

Add a Markdown file in `content/commonplace/`. The filename becomes the entry's
permalink slug. Set `title`, `date`, `summary` (a short excerpt for the index),
and `speaker` in the front matter. In the body, put the quote in a Markdown
blockquote, add a linked source, and include a reflection below it if you have one.
