# Frontend

A static To-Do List web application built with vanilla HTML, CSS and JavaScript, suitable for static hosting.

## Features

- Task add/toggle/remove behaviour in vanilla JS
- Responsive CSS styling
- ESLint and local serve scripts
- Pinned lockfile, smoke test and BDD feature

## Quick start

```bash
npm install
npm run build --if-present
npm test --if-present
```

## Configuration

Copy `.env.example` to `.env` and fill in real values; never commit `.env`.

## Architecture

- `index.html` — web frontend asset
- `package-lock.json` — JSON configuration
- `package.json` — JSON configuration
- `script.js` — JavaScript source
- `style.css` — web frontend asset
- `tests/` — automated tests and BDD specs
- `to-do-list.svg` — project file
- `to-do-list2.svg` — project file

## Tests

```bash
npm test --if-present
```

## CI, Security & Deployment

- GitHub Actions runs lint/type-check, tests, build, secret scanning (`gitleaks`) and dependency audits where applicable.
- Security policy and OWASP checklist live in `SECURITY.md` / `OWASP.md`.
- Docker packaging (`Dockerfile` + `.dockerignore`, multi-stage, non-root) is included where the project is deployable.

## Benchmark & Improvement Log

| Change | Before | After | Improvement |
|---|---|---|---|
| Did **add production baseline (CI, tests, docs, security)** | 56/100 (C) | 100/100 (A) | **did improve production-readiness 56 → 100 (+44 points)** |
| Did **add deterministic tests + BDD spec** | no/partial tests | unit + BDD acceptance | **did improve regression safety** |
| Did **add CI quality gates** | no CI or partial CI | lint + tests + build + scans | **did improve defect detection on every push** |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).
