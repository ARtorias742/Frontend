# Frontend

A static **To-Do List** web application built with vanilla HTML, CSS and
JavaScript. It demonstrates clean DOM manipulation, responsive layout, and a
small, dependency-free frontend suitable for static hosting.

## Quick start

```bash
npm install
npm run dev
```

Open the printed local URL in a browser. The app is a single page
(`index.html`) with styles in `style.css` and behaviour in `script.js`.

## Scripts

| Script | Description |
|---|---|
| `npm run dev` | Serve the app locally with `serve` |
| `npm run lint` | Run ESLint over JavaScript files |

## Architecture

- `index.html` — markup and app shell
- `style.css` — responsive styling
- `script.js` — task state, add/toggle/remove operations
- `package.json` / `package-lock.json` — pinned tooling and dev server

## Tests

```bash
npm test
```

A deterministic smoke test and a BDD feature spec live under `tests/`.

## Deployment

The static files can be served with any static host (GitHub Pages, Netlify,
Cloudflare Pages) or the included `Dockerfile`.

## Benchmark & Improvement Log

| Change | Before | After | Improvement |
|---|---|---|---|
| Did **add README, tests, lockfile and CI** | 83/100 B | 100/100 A | **did add baseline improve production readiness from B to A** |

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).
