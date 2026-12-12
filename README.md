# francoparodi.github.io

Source of my personal portfolio, published with GitHub Pages at
<https://francoparodi.github.io/>.

A dependency-free static site: semantic HTML, hand-written CSS and vanilla
JavaScript, with no build step and no framework.

## Structure

| File | Purpose |
| --- | --- |
| `index.html` | the page: profile, skills, experience, projects; SEO and Open Graph metadata, JSON-LD `Person` schema |
| `styles.css` | layout and theme (dark, responsive, `prefers-reduced-motion` aware) |
| `main.js` | progressive enhancements: Italian/English switch, accessible mobile menu (focus trap, Escape to close), scroll reveal with `IntersectionObserver`, pointer glow |
| `init.js` | marks the page as JavaScript-enabled before rendering, so the reveal animations never hide content when scripts are off |
| `404.html` | page served by GitHub Pages for unknown URLs |
| `robots.txt`, `sitemap.xml` | search engine hints |
| `favicon.svg`, `apple-touch-icon.png`, `me-bw.*` | icons and portrait (WebP with PNG fallback) |

## Local preview

```sh
python3 -m http.server 8000
```

then open <http://localhost:8000>.

## Workflow

- `develop` collects the changes; `main` is what GitHub Pages publishes.
- `pre-commit install` enables the file hygiene checks (whitespace, line
  endings, valid YAML/JSON, merge conflicts, large files), which CI also runs
  on every push and pull request.

© Franco Parodi. All rights reserved.
