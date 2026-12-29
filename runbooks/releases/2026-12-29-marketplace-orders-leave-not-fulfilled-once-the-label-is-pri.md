# One-off release: Marketplace orders leave Not fulfilled once the label is printed

Printed Click and Drop labels now fulfil the marketplace order. Also clears the stale missing-product note on order 443 and keeps multi-card sets out of the daily eBay auctions.

Owner approval: "Yes, release fixes (owner, 29 Dec 2026)". Exact main source 7681f182625bcf5db2c397890ef8b7dd0d4abe62 (archive SHA-256 fbc59d6fd439da6c4192e6063a4632a1f63ddc60e607dae83b47e40d2eb9994f); commits since the live backend:

- 7681f182 feat(ebay): daily auctions leave multi-card sets to fixed-price listings
- 0ed023bc feat(click-and-drop): fulfil a marketplace order once its label is printed

## Exact-source validation

Home VM validation passed from 2026-12-29T22:38:29Z to 2026-12-29T22:51:22Z (13 min) with check plan proof=true, browser=functional. Phases: install 52s, source 244s, proof-standard-a 382s, proof-recovery 403s, backend-scripts 416s, proof-standard-b 419s, local-stack 477s, proof-inventory 0s. Backend units: 5782 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261229T223746Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:8d2abadb5dab950503bf15dadd83228e602dcca78692ebe56511de0e805b9560
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1a3153bb18d862adf32966d77415300ef0f1d9b83dbfab227198057091539b13 (f54931cc442b57546b354fb9c7e22f0862bf9c17), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (cc3ec72a0b652fd12c979038f6caa2df9e0a8c6e). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-29T22:53:25Z; live verification pending.

## Release agent outcome

At 2026-12-29T22:55:42Z the box's release agent reported failed: stopped before deploying (Cardmarket worker drained).
