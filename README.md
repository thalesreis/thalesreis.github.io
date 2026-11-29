# thalesreis.github.io

Personal site for Thales Reis, published at <https://thalesreis.github.io>.

Posts are Markdown files. [Eleventy](https://www.11ty.dev/) builds them into a static site, and GitHub Actions deploys that site to GitHub Pages on every push to `main`.

## Add a post

English posts stay directly in `src/posts`. Create a file whose name starts with the date:

```text
src/posts/2026-11-06-my-new-post.md
```

```markdown
---
title: My new post
description: One sentence for the home page.
date: 2026-11-06
---

The post goes here.
```

Commit the file and push `main`. The site updates after the Actions workflow finishes.

`draft: true` in that header shows the post in the local preview and leaves it out of the published build.

## Add a post in Portuguese

Portuguese notes live at `/pt-br/`. Create a file in `src/posts/pt-br` whose name starts with the date:

```text
src/posts/pt-br/2026-11-06-minha-nota.md
```

```markdown
---
title: Minha nota
description: Uma frase para a página em português.
date: 2026-11-06
---

A nota vai aqui.
```

`draft: true` works the same way. The Portuguese feed is `/pt-br/feed.xml`.

To pair a Portuguese post with an English one, set `translation` in both files to the other post's path, including the trailing slash. The language link in the header then opens that post. Pages without `translation` link to the other language's home.

## Preview locally

```bash
npm install
npm run dev
```

The preview runs at <http://localhost:8080>.
