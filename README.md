# Big Mama Burgers n' Fries

> **Provisioning incomplete — 2026-12-01.** This repository currently contains documentation and a source manifest only. The website source and assets have NOT been imported. The isolated 234-file local snapshot passed production build, TypeScript and ESLint before the PC execution environment became unavailable. GitHub CLI authentication was invalid and its interactive login could not connect. The available GitHub connector cannot retrieve the contents of 43 larger binary assets from the existing repository. Resume from the saved manifest after reconnecting the PC; do not treat this repository as a deployable website or overwrite it blindly. No Pages deployment or domain configuration was activated.

Private source snapshot of the latest locally saved BigMama-Standalone website. Planned future destination: https://www.bigmama.gr/. No hosting, Pages, DNS or domain activation is included.

## Architecture

Next.js 16 App Router / React 19 / TypeScript with static export (`output: "export"`), plus the existing vanilla JavaScript/CSS website. The body of root `index.html` is extracted by `src/lib/legacy-markup.ts`. `src/app/page.tsx` mounts that markup, the React hero and legacy runtime. `src/app/globals.css` imports `styles.css` and `reviews-orbit.css`; `app.js` includes the Mechanical Odometer and menu controls. `LegacyRuntime.tsx` loads Leaflet from unpkg before starting the legacy scripts. Assets are in `public/assets/`; routes include `/`, `/privacy-policy/` and `/cookie-policy/`. Business and menu source data are under `seo/`.

Root `index.html` is an input to the production build. Deploy the generated `out/` directory to preserve the React hero, cookie consent and legal routes.

## Install, develop, build and preview

Use Node.js 20.9 or newer (the provisioning environment uses Node.js 24). From this repository in PowerShell:

```powershell
npm.cmd ci
npm.cmd run dev
```

Production validation and preview:

```powershell
$env:NEXT_PUBLIC_BASE_PATH = ""
npm.cmd run build
npm.cmd run typecheck
npm.cmd run lint
$env:PORT = "4180"
npm.cmd run preview
```

Preview: http://localhost:4180/. If that port already serves another site, choose a free port; do not terminate an unrelated server. Stop your foreground preview with Ctrl+C. Build output is `out/`, including HTML, `_next/`, assets, legal pages, robots and sitemap. Do not commit `node_modules/`, `.next/` or `out/`. No application secret environment file is required for the inspected static build.

## Update this repository

Use a separate checkout of `https://github.com/Greg12239/LatestBigMamaVersion.git`. Do not change the original BigMama-Standalone checkout's existing origin to publish here.

```powershell
git clone https://github.com/Greg12239/LatestBigMamaVersion.git
cd LatestBigMamaVersion
npm.cmd ci
# Copy only intended source/asset changes, inspect the diff, then validate.
git status --short
git diff
npm.cmd run build
npm.cmd run typecheck
npm.cmd run lint
git add -- <explicitly-reviewed-paths>
git commit -m "Describe the approved change"
git push origin main
```

Never force-push. Preserve local changes before updating; resolve conflicting source changes with approval. Keep credentials, private configuration, caches and machine-specific files out of commits.

## Planned deployment, currently inactive

The existing BigMama2026 deployment workflow was intentionally excluded: it automatically deploys pushes and hard-codes `/BigMama2026`. No active deployment workflow or CNAME is provided here.

For GitHub Pages, use a separately approved Actions build that runs `npm ci` and `npm run build`, uploads `out/` with `actions/upload-pages-artifact`, and deploys with `actions/deploy-pages`. Publishing the source branch root would serve the legacy HTML instead of the full export. Check the account plan first: private repository Pages requires an eligible paid plan; a private repository does not by itself make a Pages website private.

For the project URL `https://greg12239.github.io/LatestBigMamaVersion/`, set `NEXT_PUBLIC_BASE_PATH=/LatestBigMamaVersion` at build time. For an approved custom-domain deployment at `https://www.bigmama.gr/`, rebuild with an empty base path. The preview server does not strip a project base-path prefix; use a host that mounts `out/` at that prefix when testing that deployment. Inspect all generated asset and legal-page links for the selected base path.

Existing canonical URLs, schema, robots and sitemap already refer to the planned `https://www.bigmama.gr/`; these were preserved, not activated. Review them before indexing a temporary project URL. External dependencies include Leaflet/unpkg and any remote fonts, map tiles or ordering links already in source; browser QA requires those services to load.

After separate authorization: verify domain ownership; configure Pages' custom domain; add the prescribed DNS records (normally `www` CNAME to `greg12239.github.io`, without a repository path); wait for DNS and certificate issuance; enable Enforce HTTPS; verify redirects and all routes. Do not change the existing BigMama2026 Pages configuration as part of this preparation.

## Rollback

The original local project and BigMama2026 repository remain independent. For a later source regression, use `git revert <commit>` and push the resulting commit. For a deployed regression, rebuild and redeploy a known-good commit using its matching base path. `.approved-baseline/` contains historical copies of four legacy files, not a complete rollback of the current Next.js application. Do not blindly overwrite the current website with that baseline.
