# One-off release: Weekly singles price approvals; eBay Vintage for pre-2007 sets; 1st Edition Machamp on CardNexus

Requested by the prices and SortSwift sessions (owner asked for the Vintage fix)

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 927b52dccdca9cd1c8d7d90387fc27e9a401f880 (archive SHA-256 477eb9f398e108397d01e2082851e0b022119c835a09d1d16a5a9238c9c2bb47); commits since the live backend:

- 927b52dc test: satisfy the metadata type in the Vintage plan test
- 399565cd fix(ebay): cards from sets before 2007 are Vintage; match the 1st Edition Machamp on CardNexus
- ba0277b3 perf(prices): read costs and last sales once for the price list
- 65b8ce9e feat(prices): weekly price approvals for singles, with shrinking steps to the market price

## Exact-source validation

Home VM validation passed from 2026-12-17T20:59:13Z to 2026-12-17T21:11:50Z (13 min) with check plan proof=true, browser=functional. Phases: install 52s, source 240s, proof-standard-a 381s, backend-scripts 410s, proof-standard-b 415s, proof-recovery 449s, local-stack 464s, proof-inventory 0s. Backend units: 5769 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T205833Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:6b14160c767c4fb48c6dcd41e17af5782cf530c9c4d328c3197300a3bcf9ab06
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:8864b79916ba3b055f8d489162ae28d337c4a6f6300a749dd8b03ec178bc220b (d7dca8df4ae80182874e2b3a1665f1ec1eed345d), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35 (f28b14482fa579d6207f0d3f8489792e833dca11). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261217210000EbayVintageRefresh.ts, apps/backend/src/modules/purchasing/migrations/Migration20261217220000.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T21:14:03Z; live verification pending.

## Verified completion

At 2026-12-17T21:16:19Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6b14160c767c4fb48c6dcd41e17af5782cf530c9c4d328c3197300a3bcf9ab06, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:819d3fbba490a29a583c203a6d8ef75ea6c37ca8de6d525100647f5f39877f35, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T21:16:52Z three consecutive uncached checks confirmed the exact backend and storefront identities.
