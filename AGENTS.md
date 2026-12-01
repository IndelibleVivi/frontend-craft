# Frontend Craft — Repository Contract

Canonical `Frontend Craft` Skill (`SKILL.md`, `references/`, `scripts/`), visual showcase examples, and Side A product app (`IndelibleVivi/frontend-craft`).

## Authority & Layout

- **Skill core:** `SKILL.md`, `references/`, `scripts/fc_{memory,cloudflare,catalog,fonts}.py`, `requirements-fonts.txt`.
- **Visuals & docs:** `docs/specs/`, `README.md` & `README.zh-CN.md` (keep aligned), `LICENSING.md` (SUL-1.0 + CC BY-NC-SA 4.0).
  - `docs/visuals/banner-*.svg` are derived from `scripts/render_banners.py` (no ImageGen; full project name only).
  - `docs/visuals/architecture.*.svg` are directly edited source diagrams.
- **Examples:** `examples/{catalog,materials,reference-desk,memory,workflow,showcase,products/music-library}` plus Side A harness scripts under `examples/products/scripts/` (`capture.mjs`, `prepare-media.mjs`, `render-covers.mjs`).

## Hard Invariants

1. **Derived vs. source visuals:** Never hand-edit `docs/visuals/banner-*.svg`; regenerate via `scripts/render_banners.py`. Edit `docs/visuals/architecture.*.svg` directly as source assets.
2. **Bilingual doc parity:** Keep `README.md` and `README.zh-CN.md` synchronized when Skill scope, tooling, or example surfaces change.
3. **Product & media isolation:** Keep `examples/products/music-library` fixture/media outputs reproducible via `examples/products/scripts/` without leaking local browser caches or private data.

## Verification

- **Core CI (`scripts/check`, matching `.github/workflows/ci.yml` on Python 3.13 + Node):**

```bash
scripts/check
python3 -m unittest discover -s tests -p 'test*.py'
skill-validate .
node tests/test_workflow_app.js
```

- **Side A (`examples/products/`):**

```bash
cd examples/products
npm run typecheck
npm run test
npm run test:media
npm run build
npm run test:e2e
```
