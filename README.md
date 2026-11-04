# Workshop book

This repository contains the participant-facing mdBook source in `src/`.

## Serve and open locally

Install [mdBook](https://rust-lang.github.io/mdBook/guide/installation.html), then run this from the repository root:

```sh
mdbook serve --open
```

The command builds the book, serves it at `http://localhost:3000`, and opens it in your default browser. Keep the command running while you read or edit; press Ctrl-C to stop it. If the browser cannot open automatically, visit the local URL yourself.

If port 3000 is in use, choose a free port:

```sh
mdbook serve --open --port 13174
```

For agents or headless environments, use `mdbook serve` without `--open` and inspect `src/SUMMARY.md` for chapter order. The generated `book/` directory is not source; edit the Markdown under `src/`.

## Publish

This repository's `main` branch deploys to [GitHub Pages](https://grahamhelton.github.io/harness-engineering-workshop-book/) through `.github/workflows/pages.yml`. The workflow builds with mdBook 0.5.4 and sets the project URL for the generated 404 page.

Edit the original `src/` and `book.toml` in the workshop repository. When the material is ready for public release, run `sh admin/export-public-book.sh` there, build from `public-book/` with `mdbook build`, then commit and push **from `public-book/`**. The export replaces the standalone source with the current working-tree versions of tracked files; review uncommitted edits before publishing. It preserves the separate Git history and copies the Pages workflow from `admin/public-book-pages.yml`. Do not push the workshop repository or its history.
