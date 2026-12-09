# AI Policy for Students and Institutions

A policy for learning with AI instead of outsourcing to it.
By Theodor Billek and Theo Gramlinger (TU Wien, 187.B12 Denkweisen der Informatik, WS 2026).

**Read it online:** https://theodorbillek.github.io/ai-policy-for-students-and-institutions/

Status: prototype, all text is still placeholder.

## Working on it locally

```bash
pip install "mkdocs<2" mkdocs-material
mkdocs serve          # live preview at http://127.0.0.1:8000
```

Every chapter is one Markdown file in `docs/`. The order is set in `mkdocs.yml`.
Placeholders are written as `<span class="ph">[Placeholder, ...]</span>` and show up grey and italic.

## Publishing

Pushing to `main` builds the site and publishes it to GitHub Pages (see `.github/workflows/deploy.yml`).
One-time setup: repo Settings → Pages → Source: "Deploy from a branch" → branch `gh-pages`.

## License and citing

CC BY 4.0, see `LICENSE`. GitHub shows a "Cite this repository" button based on `CITATION.cff`.
