# chartword product page

The static page at https://nivolon.github.io/chartword/: `docs/index.html` and its clips in
`docs/media/`. No build step and no JavaScript framework.

## Preview

```sh
cd docs && python3 -m http.server 8000
```

Open http://localhost:8000.

## Publish

GitHub Pages serves `docs/` from the `main` branch (Settings, Pages, "Deploy from a branch",
`main`, `/docs`). Every push to `main` updates the page a minute or two later. Every path in
the page is relative, so it also works under a custom domain.
