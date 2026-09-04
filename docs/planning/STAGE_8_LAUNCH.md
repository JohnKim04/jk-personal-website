# Stage 8: Launch

## Goal

Put the site on one stable custom domain and make its production metadata use that domain.

## Checklist

1. **Choose the public domain.** Buy or use a domain you control. Decide whether the primary address is the root domain (for example, `https://johnkim.com`) or `www` (for example, `https://www.johnkim.com`).
2. **Add it in Vercel.** Project → Settings → Domains → Add. Copy the exact DNS record Vercel shows into the domain registrar. Do not guess DNS values.
3. **Wait for Vercel to show the domain as valid.** HTTPS should be active before continuing. If both root and `www` are added, configure one to redirect to the chosen primary address.
4. **Set the production site URL.** Project → Settings → Environment Variables → add this for the **Production** environment only:

   ```text
   SITE_URL=https://your-final-domain.com
   ```

   Use the chosen primary HTTPS origin only: no path, query string, fragment, credentials, or generated Vercel deployment URL.

5. **Redeploy `main`.** `SITE_URL` is used when the production build generates metadata, `robots.txt`, and `sitemap.xml`.
6. **Do one live smoke test** at the custom domain:
   - `/`, `/about`, `/writing`, and the published article load over HTTPS.
   - `/robots.txt` includes a sitemap URL on the final domain.
   - `/sitemap.xml` lists only final-domain URLs.
   - Page source on `/` shows the final domain in the canonical URL and Open Graph URL/image.
   - The non-primary domain redirects to the primary one, if an alias was added.

## If something fails

- **Vercel says invalid configuration:** correct the DNS record at the registrar and wait for propagation.
- **The site loads but metadata still uses localhost or is missing:** confirm `SITE_URL` is scoped to Production, contains only the final HTTPS origin, then redeploy `main`.
- **A route fails:** open the failed production deployment's Build Logs or Runtime Logs, fix the first actionable error, push, and retest the new deployment.

## Definition of done

- The chosen custom domain is valid in Vercel, uses HTTPS, and serves the current `main` deployment.
- `SITE_URL` is set only to that final production origin and the site was redeployed afterward.
- Main pages, `robots.txt`, `sitemap.xml`, canonical metadata, and social-image URLs use the final domain.

## Not required now

- Analytics, Search Console, monitoring, accessibility audits, performance tuning, and broad device/browser testing.
