# One-off release: To-do Lower stock by N for unlinked eBay sales

Urgent To-do #349 (4 TMNT packs sold via an unlinked eBay listing) needed a manual stock change; the item now has a Lower stock by N button beside Stock is right. Server reads the quantity from the order and refuses ambiguous cases.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 95a35ed47099f90a34efd8a0d51751aeb05f8663 (archive SHA-256 9e7077182d66d9fe290591de5fb93ef5f5ef8244c434e81a5672705dfca6e920); commits since the live backend:

- 95a35ed4 feat: To-do 'Lower stock by N' for eBay sales through unlinked listings

## Exact-source validation

Home VM validation passed from 2026-12-14T10:53:42Z to 2026-12-14T11:05:49Z (12 min) with check plan proof=true, browser=functional. Phases: install 49s, source 222s, proof-standard-a 387s, proof-standard-b 410s, backend-scripts 414s, proof-recovery 448s, local-stack 455s, proof-inventory 0s. Backend units: 5343 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261214T105301Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:5564b97129019f4bf50f3bf70cba96ca0c22adaa7aa082f90b7351e37215ae2c
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:28d2e61ace05dbd3ba5bf07569782562a8f91af3e96cd666bb43d4563c692242 (4552b5bd6b1d3ab11df72c2c7a5f822d85d24b78), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T11:08:01Z; live verification pending.

## Verified completion

At 2026-12-14T11:09:53Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:5564b97129019f4bf50f3bf70cba96ca0c22adaa7aa082f90b7351e37215ae2c, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-14T11:10:19Z three consecutive uncached checks confirmed the exact backend and storefront identities.
