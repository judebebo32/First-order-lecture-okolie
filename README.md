# First-Order ODE Jupyter Book

This repository contains a Jupyter Book for a lecture on first-order linear differential equations using the integrating factor method, with an application to a chemical engineering mixing tank problem.

## Build locally

Install Jupyter Book:

```bash
pip install -r requirements.txt
```

Build the book:

```bash
jupyter-book build .
```

Open the generated HTML file:

```bash
open _build/html/index.html
```

On Windows, open `_build/html/index.html` from File Explorer.

## Publish with GitHub Pages

After pushing this repository to GitHub, build and publish with:

```bash
pip install ghp-import
jupyter-book build .
ghp-import -n -p -f _build/html
```

Then go to the repository settings on GitHub and enable GitHub Pages from the `gh-pages` branch.
