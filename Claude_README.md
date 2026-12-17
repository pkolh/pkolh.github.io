# Personal website (Quarto)

Preview while editing: `quarto preview`. It opens a browser and reloads as you save. Don't run
`quarto render` in another terminal while a preview is running: both write to `_site/` and the
preview keeps reloading.
Internal links: point them at the source file, e.g. `[homepage](index.qmd)`, never at a bare `/`
or a folder. A link to a folder makes the preview rebuild pages on every click.
Publish: commit and `git push`. GitHub Actions builds and deploys the site.

## Common tasks

| I want to…            | Do this |
|-----------------------|---------|
| Write a blog post     | Copy `misc/posts/_example-post/` to a new folder without the leading `_` (e.g. `2027-01-05-my-post`), edit `index.qmd`, delete the `draft:` line. Tags go in `categories: [a, b]`. |
| Keep a post hidden    | Add `draft: true` to its header. |
| Add a paper           | Add an entry to `data/publications.yml` with `status: preprint` or `published`. Preprint gets accepted? Change it to `published` and add the DOI. |
| Add a news line       | Add an entry to `data/news.yml` (homepage shows the latest 5). |
| Add a talk            | Add an entry to `data/talks.yml`. Files are optional: list as many as you like (PDF in `files/talks/`, Quarto slides in `talks/slides/`, or any URL), or none. |
| Add a project         | Add an entry to `data/projects.yml`. |
| Add any other page    | Create `whatever.qmd`, then add `- whatever.qmd` under `navbar: left:` in `_quarto.yml`. |
| Add files (PDFs etc.) | Put them in `files/` and link as `/files/...`. |
| Edit CV               | `cv.qmd` builds both the web page and `cv.pdf`. |

**Posts with Python code:** run `quarto render` (or `quarto preview`) locally once, then commit the
`_freeze/` folder. The online build reuses those saved results and never runs Python.

## Toggles

- **News section (homepage):** in `index.qmd`, set `show: true` (or `false` to hide it).
- **Hide a whole page** (e.g. Projects & Software): list it under `drafts:` in `_quarto.yml`.
  It disappears from the navbar, search and the live site. Delete the line to bring it back.
- **RSS feed:** in `misc/index.qmd`, set `feed: true`.
- **Comments (giscus):** in the GitHub repo, enable Discussions (Settings → General) and install
  the giscus app (https://github.com/apps/giscus). Then uncomment the `comments:` block in
  `misc/posts/_metadata.yml`. To turn comments off for a single post, add `comments: false` to it.
- **Analytics (GoatCounter):** sign up at goatcounter.com, then follow the note in `includes/head.html`.

## Layout

```
_quarto.yml          site settings, navbar, theme
index.qmd            homepage (bio, links, news)
publications.qmd     page; data in data/publications.yml, layout in includes/publications.ejs
talks/               page listing data/talks.yml; slides/ holds Quarto slide decks (optional)
projects/            card grid from data/projects.yml
cv.qmd               web CV + PDF
misc/                blog: posts/ holds one folder per post
data/                YAML for publications, talks, news, projects
includes/            small HTML/JS snippets and listing templates
files/, images/      static files
_freeze/             saved code output (commit this)
_site/               build output (ignored by git)
```
- Files and folders starting with `_` are templates; Quarto ignores them.

## Look & feel

- Colours: the three accents (violet, teal, amber) and backgrounds are at the top of
  `styles/dark.scss` (default) and `styles/light.scss`.
- Fonts, layout and the faint hex grid: `styles/site.scss`.
