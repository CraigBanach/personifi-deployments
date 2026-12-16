# One-off release: Gem Pack holofoil cards take the pattern printing on CardTrader

CardTrader names Gem Pack patterns Reverse Holo while ours say Holofoil; 14 of 16 Gem Pack Vol 4 cards were refused as finish not offered.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source e15a96035c8e116c8112ab1838d6877406be196a (archive SHA-256 579c71c581ce9e65094f5b048fa98d3e112c711233dbcdfc9b930aae8cf1550a); commits since the live backend:

- e15a9603 fix(cardtrader): Gem Pack holofoil cards take CardTrader's pattern reverse-holo printing

## Exact-source validation

Home VM validation passed from 2026-12-16T11:10:28Z to 2026-12-16T11:23:50Z (13 min) with check plan proof=true, browser=functional. Phases: install 107s, source 229s, proof-standard-a 394s, proof-standard-b 406s, backend-scripts 414s, proof-recovery 444s, local-stack 465s, proof-inventory 0s. Backend units: 5449 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T110947Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:9a72518a1f4516e4f05b3dea00b0f71b78c960a33a5f09f054032ec3ce779abc
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ea3d4f24eea6fdddcca4d0e495232077259935e34ce8a9060bb8e41887fb5330 (4224febc9c99016281f4b8714c1f067b243fd2b0), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T11:25:56Z; live verification pending.

## Verified completion

At 2026-12-16T11:28:39Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9a72518a1f4516e4f05b3dea00b0f71b78c960a33a5f09f054032ec3ce779abc, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T11:29:20Z three consecutive uncached checks confirmed the exact backend and storefront identities.
