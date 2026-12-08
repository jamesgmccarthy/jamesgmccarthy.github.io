# jamesgmccarthy.github.io

Personal website built with [Quarto](https://quarto.org) and published to GitHub Pages.

## Layout

| Path | What it is |
| --- | --- |
| `index.qmd` | Home page |
| `papers.yml` | Paper list (edit this to add a paper); `papers.ejs` lays it out |
| `cv.pdf` | Your CV, built from LaTeX; `cv.qmd` shows it and offers a download |
| `blog/posts/<date-slug>/index.ipynb` | One folder per blog post (a Jupyter notebook), with its images and GIFs |
| `assets/theme.scss` | Colours, fonts and spacing |

## Writing locally

```bash
quarto preview          # live preview at localhost
quarto render           # full build into _site/
```

Write each post as a Jupyter notebook. Run it on your machine and save it with its
outputs; the site shows those saved outputs and never re-runs the code, so the GitHub
build needs no Python. The first cell holds the post's front matter
(title, date, description, categories); copy it from the sample post.

## Publishing

Pushing to `main` runs `.github/workflows/publish.yml`, which renders the site and
deploys it. In the repo's Settings → Pages, set **Source** to **GitHub Actions**.
