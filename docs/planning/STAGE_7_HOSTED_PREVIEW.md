# Stage 7: Hosting and basic verification

## Goal

Confirm that Vercel can build and serve the site. This is a lightweight deployment checkpoint, not a full launch-readiness audit.

## Current state

- Vercel is connected to `JohnKim04/jk-personal-website`.
- `main` has a ready Production deployment.
- The build command is `pnpm build`.
- A separate Preview deployment is optional. Create one only when a future branch change needs review before it reaches `main`.

## Do now

1. In Vercel, open the latest `main` deployment and confirm its status is **Ready**. If it is not, open **Build Logs** and address the first actionable error.
2. Open the deployment URL and check the small set of visitor-facing paths:
   - `/`
   - `/about`
   - `/writing`
   - the published writing article
   - one deliberately invalid URL, to confirm the 404 page appears
3. Click the primary navigation and external links once. Confirm a hard refresh works on each main page.
4. If a route, image, or build breaks, use the deployment's Build Logs and Runtime Logs to identify the error. Fix it in Git, push, then verify the replacement deployment.
5. Keep Vercel configuration minimal. Do not add secrets, analytics, custom output directories, or a custom domain merely to complete this stage.

## Metadata behavior until a final domain exists

- Leave `SITE_URL` unset. Do not use a generated Vercel deployment URL as the canonical site URL.
- Without `SITE_URL`, `robots.txt` has no sitemap reference and `sitemap.xml` is empty. Canonical and social-sharing URLs are intentionally not final yet.
- A Vercel **Preview** deployment, if one is created later, receives `X-Robots-Tag: noindex` by default. This is useful but not required for the current Production deployment. [Vercel preview indexing documentation](https://vercel.com/kb/guide/are-vercel-preview-deployment-indexed-by-search-engines)
- When a stable final domain is chosen, Stage 8 will set `SITE_URL` to that HTTPS origin and verify canonical URLs, the sitemap, and social cards.

## When to use a Preview deployment

Use one for a meaningful future change when you want to inspect it before merging. Push the branch and Vercel will create a separate URL automatically. Skip it for this already-working deployment if you are comfortable checking the live Vercel URL after each change.

## Stage 7 definition of done

- The current Vercel deployment is **Ready** and the main routes work after a direct load and refresh.
- The build command is `pnpm build`; no unexplained environment variables or hosting settings were added.
- Any deployment error has a documented cause and fix, or has been confirmed unrelated to the ready deployment.
- Final-domain, SEO, accessibility, device, and performance work is deferred.

## Deferred work

- Custom domain, DNS, HTTPS confirmation, `SITE_URL`, sitemap, canonical URLs, and social-sharing validation.
- Accessibility audits, screen-reader testing, cross-browser/device testing, and Lighthouse/performance tuning.
- Analytics, Search Console, monitoring, and any new third-party integration.
