# One-off release: eBay listings with colour choices

One eBay listing with a choice per colour for the sleeves; carries fce5053f, e0db430c, b9d631c4

Owner approval: "Owner 18 Dec: 'Option b' (eBay variation listing for sleeves) and 'never hold releases for my go'". Exact main source 0580da28b4afd728e4db43931d4aab574449b702 (archive SHA-256 759ae1ad95f52299b8684d4dc98669615914832d3bb6c4d9c780357285b18467); commits since the live backend:

- 0580da28 test: engine loads listings with choices only once their tables exist
- 005a2b04 eBay: stock and orders carry on without listings with choices until their tables exist
- 64b42d42 docs: eBay listings with colour choices
- 4fd16780 admin: product page lists a product on eBay as one listing with colour choices
- d33a45de test: type the fake eBay bulk offer answer
- 4092c5e0 eBay: listings with choices are not unmatched, can't be ended there, and count in the slot plan
- 551d2f88 eBay orders: map a line by its SKU first (listings with colour choices)
- 91b75b63 eBay: run listings with colour choices in the engine; keep each colour's stock and price
- e0d167c6 eBay: builder for a listing with colour choices
- 2abb2783 eBay: tables and client calls for listings with choices (item groups)
- fce5053f Cardmarket: two more checked set-name aliases
- b9d631c4 For Claude lane: rebuild the job image from the newest release daily
- e0db430c eBay: name listings the hourly sync holds back in the For Claude lane

## Exact-source validation

Home VM validation passed from 2026-12-19T12:00:06Z to 2026-12-19T12:14:45Z (15 min) with check plan proof=true, browser=functional. Phases: install 86s, source 267s, proof-standard-a 438s, backend-scripts 457s, proof-standard-b 473s, proof-recovery 504s, local-stack 526s, proof-inventory 0s. Backend units: 5759 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T115923Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:ff3de502edd2100cf4c03f3e8d258fb966038b060cf18c46a2af19cc9cbdef07
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:f2b3b311fe09846fdb61f7b89956db39f72307a0cf3a59ad9b5a57c6c516d49e (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:95abfa69c607779595a25911ae23323e65902331c4e00ec8ae7fe78f58fcd19e (9ae702fadd884d367af5221261d9e2c81ccb8ab8), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:f2b3b311fe09846fdb61f7b89956db39f72307a0cf3a59ad9b5a57c6c516d49e (9ae702fadd884d367af5221261d9e2c81ccb8ab8). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261218170000EbayVariationListings.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T12:17:36Z; live verification pending.

## Verified completion

At 2026-12-19T12:21:02Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ff3de502edd2100cf4c03f3e8d258fb966038b060cf18c46a2af19cc9cbdef07, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:f2b3b311fe09846fdb61f7b89956db39f72307a0cf3a59ad9b5a57c6c516d49e, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T12:21:29Z three consecutive uncached checks confirmed the exact backend and storefront identities.
