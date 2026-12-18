# Aman Ahmed: personal portfolio site

A simple, minimal portfolio website with a home page, a projects page and a CV.

**Live site:** https://amanahmed1917.github.io

## Built with

- [Quarto](https://quarto.org), which turns plain text files into a website
- GitHub Pages, which hosts the site

## What each file does

- `_quarto.yml`: site settings (title, navigation bar, theme and footer)
- `index.qmd`: the Home page, with the short bio
- `projects.qmd`: the Projects page, plus a comment explaining how to add a project card
- `cv.qmd`: the CV page, with the download button
- `styles.css`: the Slate & Teal colours and layout
- `files/cv.pdf`: the CV that the download button links to

## Preview locally

```bash
quarto preview
```

This starts a local copy of the site and refreshes it as you edit.

## Publish

```bash
quarto publish gh-pages
```

This builds the site and uploads it to the `gh-pages` branch, which GitHub Pages serves.
