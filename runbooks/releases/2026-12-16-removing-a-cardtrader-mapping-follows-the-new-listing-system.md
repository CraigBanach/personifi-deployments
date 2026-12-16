# One-off release: Removing a CardTrader mapping follows the new listing system

The guard read the old listing table frozen since 8 Dec: a new-core live listing could lose its mapping and keep selling, and 36 ended cards could not be retired.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source d550346f75afecdec6875e0ca5888bc542732b81 (archive SHA-256 0771c5f36c6db8c2b16de13100153a50045bb8538374e24325d9ec0a082f768c); commits since the live backend:

- d550346f fix: removing a CardTrader mapping follows the listing system that runs the connection

## Exact-source validation

Home VM validation passed from 2026-12-16T05:20:14Z to 2026-12-16T05:32:27Z (12 min) with check plan proof=true, browser=functional. Phases: install 49s, source 228s, proof-standard-a 394s, proof-standard-b 403s, backend-scripts 415s, proof-recovery 442s, local-stack 455s, proof-inventory 0s. Backend units: 5443 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T051931Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:fdc26e8d9c57426eaef0dfc25074e1589d6ee69a46fe7c12c04b921d8d7f3476
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fbb0e84b5f3860f90ccd556a684e41b879cc94a8572c3ccd6653dc1ce54004c2 (905e6b238ba14e260d46e9f19d69718de8c55ec8), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T05:34:29Z; live verification pending.

## Verified completion

At 2026-12-16T05:36:55Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fdc26e8d9c57426eaef0dfc25074e1589d6ee69a46fe7c12c04b921d8d7f3476, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T05:37:17Z three consecutive uncached checks confirmed the exact backend and storefront identities.
