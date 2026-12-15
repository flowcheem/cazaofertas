# Architecture

## Product boundaries

Fishing Republic is a separate product, brand, repository and Cloudflare Worker. It may reuse the owner's existing Cloudflare account and authorized credentials, but must not reuse or overwrite CazaOfertas code, deployment target, domain, Worker name, datasets or commercial identity.

## Current prototype

- Static frontend: `public/index.html`.
- Cloudflare Workers static assets: `wrangler.toml`.
- GitHub Actions deployment: `.github/workflows/deploy-fishing-republic.yml`.
- No application database or server-side user profile exists yet.
- No analytics or advertising pixels are installed in this prototype.

## External services currently referenced

| Service | Purpose | Important limitation |
|---|---|---|
| Open-Meteo | Weather forecast for Santo Domingo | Not a marine forecast or safety authority; only one reference coordinate is currently implemented. |
| iNaturalist API | Species observation/photo discovery | Photos are individually checked for a non-empty, compatible license marker; attribution links to the observation. |
| OpenStreetMap | Base map tiles | Attribution is shown; tile usage policy must be respected. |
| Google Fonts | Typography | External request from the visitor's browser. |
| Amazon.com | Search links prepared for future affiliate use | Links disabled until account and site approval. |

## Planned data services

1. Dominican species records: taxonomy, common names, habitat, distribution, life history and conservation status, each field linked to authoritative sources.
2. Regulatory registry: official instrument, issuing authority, publication/effective dates, species, area, permitted gear, size/weight limits, bag limits, closure dates, exceptions, source URL and last verification.
3. Marine conditions: forecast provider with explicit Dominican coastal coverage for wind, significant wave height, swell, currents, tides and sea temperature. Store provider, timestamp, units and forecast horizon.
4. Fishing locations: public access status, protected-area overlays, local restrictions, safety notes and source confidence. Do not publish private or ecologically sensitive locations without permission.
5. Editorial CMS: original articles with author, date, sources, correction history and update status.

## Reliability principles

- Label forecast timestamps and timezone.
- Show “not available” rather than inventing marine values.
- Distinguish observations, forecasts, scientific estimates and legal requirements.
- Use official primary sources for law; secondary sources may aid discovery but do not establish legal status.
- Cache external data responsibly and display stale-data warnings.
- Keep API keys server-side; browser-visible public endpoints must not contain secrets.
- Add rate limits and monitoring before introducing user submissions or automated publishing.
