# Agent notes

## Spine first

Before changing copy, positioning, or page structure, read the spine:

- [`spine/README.md`](spine/README.md) — architecture of this portfolio
- [`spine/spine.json`](spine/spine.json) — box, red thread, pillars, metaphor, glossary anchors
- [`spine/glossary.json`](spine/glossary.json) — SME meanings ledger

The spine is the source of truth. Pages import it through [`src/lib/spine.ts`](src/lib/spine.ts) and [`src/lib/glossary.ts`](src/lib/glossary.ts). Do not invent a second positioning story in a page.

- **Visual spine:** golden cut — [`src/components/GoldenCut.astro`](src/components/GoldenCut.astro)
- **Verbal maturity:** spiral to focus — [`src/components/AiSpiral.astro`](src/components/AiSpiral.astro)
- **Vocabulary:** glossary forms only when `state` is `defined` with `text`. Never invent a meaning for a term that has no `text`.

Edit `spine/spine.json` first when the red thread, box, or pillars change. Keep public surfaces inside `constraints.public` (no employer or client names, no invented claims, glossary discipline).

## Kintsugi fixes

Some PRs come from Kintsugi, the owner's phone-to-PR loop (private repo `xyzcharlize/kintsugi`). They use branches `kintsugi/<n>` and say "Fixes xyzcharlize/kintsugi#n".

- The agent fixes only the crack described. Spine-first and `constraints.public` apply as everywhere else.
- Kintsugi doesn't let the agent change `.github/`, `package.json`, the lockfile, `astro.config.*` or `tsconfig.json`. Changes to `spine/`, `src/lib/` or `BaseLayout.astro` are flagged for the owner.
- Before/after screenshots are rendered by the pipeline, not by the agent, which keeps "the owner reviews the site".
- `<meta name="build-sha">` (from `PUBLIC_BUILD_SHA` in `deploy-pages.yml`) tells Kintsugi which build a crack was seen on.

## Local

```bash
npm install
npm run dev
# base path /
npm run build && npm run preview
```

## Deploy

GitHub Actions: [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml). Pages source must be **GitHub Actions**.

## Website review

Do **not** use computer-use to check the website. The owner reviews it themselves.

Occasional browser-use is fine when the task needs it (for example working on or optimizing mobile view). Prefer build/preview and code review over GUI walkthroughs.
