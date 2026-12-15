# Fishing Republic

Independent sport and recreational fishing platform, Dominican Republic first, designed to expand across the Caribbean and international destinations.

## Current status

**Prepared, not deployed.** The deployment workflow is intentionally manual-only. No Cloudflare Worker has been published by this preparation.

The current prototype includes:
- Responsive Spanish / English / French interface.
- Santo Domingo weather reference using Open-Meteo.
- Initial marine and freshwater species catalogue.
- Species image lookup through iNaturalist research-grade observations, with photo licensing metadata checked before display.
- Dominican Republic reference map using OpenStreetMap.
- Fishing methods, tackle category guidance, conservation/regulatory source links, editorial and fishing tourism sections.
- Amazon gear categories prepared, with affiliate links deliberately disabled pending confirmation that the Associates account and this website are approved.

## Independent deployment target

- Cloudflare Worker: `fishing-republic`
- Static assets: `public/`
- Wrangler configuration: `wrangler.toml`
- Standalone workflow template: `deploy/deploy.yml` (copy to `.github/workflows/deploy.yml` in the new repository; manual `workflow_dispatch` only)

Required GitHub repository secrets, to be added when the independent repository is ready:
- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

Use the existing Cloudflare account and token where authorized. Never put token values in source code, issues, chat, or logs. The Worker name must remain separate from CazaOfertas.

## Run locally

Serve the `public/` directory with any static HTTP server. No build step is required for the current prototype. Weather, map tiles and species image lookup require internet access.

## Release gates

1. Create a new standalone GitHub repository named `fishing-republic`; copy the contents of this folder to its repository root. Copy `deploy/deploy.yml` to `.github/workflows/deploy.yml`. Do not merge this project into CazaOfertas.
2. Add existing Cloudflare credentials as repository secrets without exposing their values.
3. Verify the Amazon Associates account status and register/obtain approval for this site before enabling Special Links.
4. Verify Dominican fishing rules against current official resolutions and legal instruments before publishing species-specific size, bag, closure or season claims.
5. Add a verified marine weather / tide provider with documented Dominican coverage, attribution and acceptable terms.
6. Run the pre-launch checklist in `docs/LAUNCH_CHECKLIST.md`.
7. Deploy manually only after explicit approval.

## Data integrity and safety

Forecasts are informational, not marine navigation or safety advice. The current marine state panel intentionally says “no data” where a verified local source is not integrated. Reference map pins are broad geographic orientation points, not guaranteed fishing spots or access permissions.

Legal content is not inferred from general fishing practice. Every regulation entry must carry its official source, publication/effective date, geographic scope, review date and status. Never advise harvesting from protected areas or during a closure.

## Monetization

The existing Associates tracking tag is stored as configuration, but links are disabled by default. Do not enable them until Amazon confirms eligibility and approval of Fishing Republic. Do not invent product prices, ratings, review counts, stock or sales data. The site must show Amazon's required Associate disclosure and clear link-level disclosure when affiliate links are enabled.

See `docs/ARCHITECTURE.md`, `docs/DATA_POLICY.md` and `docs/LAUNCH_CHECKLIST.md`.
