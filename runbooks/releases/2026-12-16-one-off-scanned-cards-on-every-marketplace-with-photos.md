# One-off release: One-off scanned cards on every marketplace, with photos

Cards listed individually with the owner's own scans now sell on CardTrader, Cardmarket and CardNexus through shared listings that allocate the exact copy, with the scans as photos on CardTrader and CardNexus. eBay says the photos show the exact card and no longer puts the foil effect on scans.

Owner approval: "Yes, also, can we get as many images as possible added to all marketplaces?". Exact main source 54c97ad3fd8f2a6bffec45bc5f64a46e9964516f (archive SHA-256 a7ec3f6b0da73c2893201f3632b56836ba430af3e487a26aa413d560bd757904); commits since the live backend:

- 54c97ad3 feat(marketplace): show the owner's scans on CardTrader and CardNexus listings
- 1f9a824b perf(cardmarket): look up shared copies once, not per card
- 7337980a feat(marketplace): sell one-off scanned copies on CardTrader, Cardmarket and CardNexus through one shared listing per card
- 822a36ec test: give the scan listing fixture a tinted rarity
- d1e5b0f3 fix: one-off scan listings say exact card on eBay and show scans without the foil tint

## Exact-source validation

Home VM validation passed from 2026-12-16T16:50:57Z to 2026-12-16T17:05:03Z (14 min) with check plan proof=true, browser=full. Phases: install 50s, source 236s, backend-scripts 406s, proof-standard-a 417s, proof-standard-b 436s, proof-recovery 461s, local-stack 559s, proof-inventory 0s. Backend units: 5491 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261216T165017Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:429dc1f2bd0305daea6edb8c3c1b4573fad3a228f57ed4188f27d11b12c0a885
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:1d2c19acdced1ffa797bdeb9473e749acf6e5db2e5dff56bfd507f6a79ced05d

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:8c4963043d2ee45b7d093ad03fca0878e06eee85857f442322a60eda87194fa8 (74d88d06c8ed75e4091e073b007191ff093c7678), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). This release includes migrations (apps/backend/src/modules/channel-sync/migrations/Migration20261216210000MarketplaceListingPhotos.ts): automatic rollback is disabled.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify with migrations, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T17:12:51Z; live verification pending.

## Verified completion

At 2026-12-16T17:17:37Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:429dc1f2bd0305daea6edb8c3c1b4573fad3a228f57ed4188f27d11b12c0a885, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:1d2c19acdced1ffa797bdeb9473e749acf6e5db2e5dff56bfd507f6a79ced05d, migrations run; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T17:18:15Z three consecutive uncached checks confirmed the exact backend and storefront identities.
