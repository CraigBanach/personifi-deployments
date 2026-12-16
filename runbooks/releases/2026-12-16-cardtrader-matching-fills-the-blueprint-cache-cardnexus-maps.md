# One-off release: CardTrader matching fills the blueprint cache CardNexus maps from

Only the old CardTrader listing sync filled the blueprint cache, stopped 8 Dec; no card matched on CardTrader since reached CardNexus (92 matches, 81 in stock).

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 905e6b238ba14e260d46e9f19d69718de8c55ec8 (archive SHA-256 6ca607c9f830b4bacc47fe23178a67b9da89cc3f2c0852ff371deff4df0cc4ac); commits since the live backend:

- 905e6b23 fix: CardTrader matching run fills the blueprint cache CardNexus maps from

## Exact-source validation

Home VM validation passed from 2026-12-16T04:43:23Z to 2026-12-16T04:55:34Z (12 min) with check plan proof=true, browser=functional. Phases: install 49s, source 223s, proof-standard-a 397s, proof-standard-b 408s, backend-scripts 416s, proof-recovery 443s, local-stack 458s, proof-inventory 0s. Backend units: 5441 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T044243Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:fbb0e84b5f3860f90ccd556a684e41b879cc94a8572c3ccd6653dc1ce54004c2
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:0d380553cd150f9194d0057c83cf1600c57452bbb8841e6c73c6cdad3d64f63b (1af2d2c26aa50b38e6e194d7499b3fbf75f6cbf5), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T04:57:39Z; live verification pending.

## Verified completion

At 2026-12-16T04:59:34Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:fbb0e84b5f3860f90ccd556a684e41b879cc94a8572c3ccd6653dc1ce54004c2, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T04:59:56Z three consecutive uncached checks confirmed the exact backend and storefront identities.
