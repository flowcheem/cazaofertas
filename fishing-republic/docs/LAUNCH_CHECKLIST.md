# Pre-launch checklist

## Repository and infrastructure
- [ ] Create standalone GitHub repository `flowcheem/fishing-republic`.
- [ ] Transfer project files to repository root; keep CazaOfertas unchanged.
- [ ] Confirm default branch and repository visibility.
- [ ] Add `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` as repository secrets using the existing authorized credentials.
- [ ] Confirm the Cloudflare token has only the permissions required for this Worker.
- [ ] Confirm Worker name `fishing-republic`; never target the CazaOfertas Worker.
- [ ] Keep workflow manual-only until an explicit release decision.
- [ ] Add custom domain and DNS only after the domain is selected and verified.

## Content and compliance
- [ ] Confirm Amazon Associates account acceptance and website approval.
- [ ] If approved, enable affiliate links and add the exact required Associate statement plus clear disclosures near links.
- [ ] Validate marketplace eligibility and tracking tag for the audience/marketplace being targeted.
- [ ] Verify all species taxonomy and Dominican occurrence with scientific sources.
- [ ] Verify each legal claim against current official Dominican instruments and amendments.
- [ ] Add image license/creator/source attribution records; remove unlicensed images.
- [ ] Add privacy notice, terms, contact and correction/takedown process.
- [ ] Confirm OpenStreetMap tile usage and attribution requirements.

## Weather, safety and maps
- [ ] Choose marine data provider with demonstrated Dominican coastal coverage.
- [ ] Validate wind, waves, swell, currents, tide predictions and sea temperature separately.
- [ ] Add forecast timestamp, units, source attribution, stale-data handling and official warning links.
- [ ] Verify each map pin, access permissions, protected-area status and local restrictions.
- [ ] Add clear warning that forecasts do not replace marine safety decisions.

## Product quality
- [ ] Test mobile, tablet and desktop layouts.
- [ ] Test Spanish, English and French copy for overflow and untranslated labels.
- [ ] Test keyboard navigation, contrast, focus states and screen-reader labels.
- [ ] Add SEO titles/descriptions, canonical URL, social preview and sitemap after domain selection.
- [ ] Add error handling, uptime checks and privacy-respecting analytics only if required.
- [ ] Run link, accessibility, performance and browser tests.
- [ ] Review all third-party dependencies and external requests.

## Release
- [ ] Confirm owner approves publication.
- [ ] Run the GitHub workflow manually.
- [ ] Verify deployed URL, HTTPS, asset paths, weather API, map and language selector.
- [ ] Confirm no CazaOfertas resources or secrets were overwritten.
- [ ] Record deployment commit, timestamp and rollback procedure.
