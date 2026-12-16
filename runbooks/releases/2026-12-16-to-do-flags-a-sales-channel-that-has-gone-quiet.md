# One-off release: To-do flags a sales channel that has gone quiet

Website orders stalled unseen for two weeks in November; Cardmarket has had no order for four days against 1.5 a day.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 3a366c8858ec5ef4808467cc30aa79c2ccb3fe1b (archive SHA-256 e7b93a30aafecfa61c815e42597771540fa43acdc1a0fdd262e18f34b8c0b61c); commits since the live backend:

- 3a366c88 feat(todo): flag a sales channel that has gone quiet

## Exact-source validation

Home VM validation passed from 2026-12-16T14:08:30Z to 2026-12-16T14:20:45Z (12 min) with check plan proof=true, browser=functional. Phases: install 52s, source 227s, proof-standard-a 396s, proof-standard-b 413s, backend-scripts 418s, proof-recovery 445s, local-stack 455s, proof-inventory 0s. Backend units: 5463 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T140750Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:49e7c09e766f3f7fd8c6ce41c9e5281c9b464d64520c1bf4fb11ce8812f2194b
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7446ad3dc2aa83380bd70c94e10f02e3653bc231147d7afac12e0a0a706820e6 (7eeb0fe7a1ca05d67ff914c17aa784ad75cf3e6f), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T14:22:50Z; live verification pending.

## Verified completion

At 2026-12-16T14:25:15Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:49e7c09e766f3f7fd8c6ce41c9e5281c9b464d64520c1bf4fb11ce8812f2194b, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T14:25:38Z three consecutive uncached checks confirmed the exact backend and storefront identities.
