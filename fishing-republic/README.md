# Fishing Republic

Independent sport and recreational fishing information platform, Dominican Republic first.

## First release
- Responsive Spanish/English/French interface.
- Open-Meteo live weather forecast for Santo Domingo (refreshes every 30 minutes).
- Initial species catalogue with iNaturalist image lookup; only photos with a declared compatible license are displayed, with a link to the observation.
- Dominican reference map with OpenStreetMap attribution.
- Amazon affiliate search links using the existing Associates tracking tag.
- Regulatory section links to official authorities and deliberately avoids publishing unverified legal sizes or closures.

## Deploy
Cloudflare Worker name: `fishing-republic`.
Static assets: `public/`.
GitHub Actions expects existing repository secrets:
- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

The affiliate tracking tag is configured in `public/index.html`. Confirm that the Associates account and the Dominican/US marketplace rules authorize the site before monetized promotion.

## Important data integrity
Weather is an operational forecast, not a marine safety service. Wave, current and tide fields remain unpopulated until a verified source with Dominican coastal coverage is integrated. Legal status, minimum sizes, closures, seasons and retention limits require official document verification before publication. The initial species notes are educational and are not legal or harvest advice.
