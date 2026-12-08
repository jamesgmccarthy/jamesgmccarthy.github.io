# jamesgmccarthy.github.io

Personal website built with [Quarto](https://quarto.org) and published to GitHub Pages.

## Layout

| Path | What it is |
| --- | --- |
| `index.qmd` | Home page |
| `papers.yml` | Paper list (edit this to add a paper); `papers.ejs` lays it out |
| `cv.qmd` | CV page (put `cv.pdf` next to it for the download link) |
| `blog/posts/<date-slug>/index.qmd` | One folder per blog post, with its images and GIFs |
| `assets/theme.scss` | Colours, fonts and spacing |

## Writing locally

```bash
quarto preview          # live preview at localhost
quarto render           # full build into _site/
```

Posts with Python code run on your machine. Their results are saved in `_freeze/`,
so commit `_freeze/` along with the post; the GitHub build then needs no Python.

## Publishing

Pushing to `main` runs `.github/workflows/publish.yml`, which renders the site and
deploys it. In the repo's Settings → Pages, set **Source** to **GitHub Actions**.
