# One-off release: To-do shows new-core orders whose total drifts

The new-core orders To-do item also lists live orders whose Medusa total no longer matches the marketplace total; total differences are review items with a correct-as-discounts next step.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source c3fdfa8dcd9a0e23f955dd8fc3f2da424b3e6c16 (archive SHA-256 26b94d5d8445485af33f0d1e979754f44b2de40824cd88bf370cf1bd07626b1c); commits since the live backend:

- c3fdfa8d feat: To-do shows a new-core order whose total drifts from the marketplace's (review, not urgent)

## Exact-source validation

Home VM validation passed from 2026-12-15T22:53:18Z to 2026-12-15T23:06:26Z (13 min) with check plan proof=true, browser=functional. Phases: install 101s, source 223s, proof-standard-a 396s, proof-standard-b 416s, backend-scripts 421s, proof-recovery 454s, local-stack 462s, proof-inventory 0s. Backend units: 5428 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T225237Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:612f90e2554523f4cbbed964d25e3cb7b723c4ba73e378610d7041013d782c35
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6e1f9041154bb95dabead8cf4ca81bb98eafd0ce81389b4d834acf4d25523f6f (9f5f66e9fdf0d567a54806cdc34f5869fa75098b), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T23:08:43Z; live verification pending.

## Verified completion

At 2026-12-15T23:11:46Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:612f90e2554523f4cbbed964d25e3cb7b723c4ba73e378610d7041013d782c35, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T23:12:02Z three consecutive uncached checks confirmed the exact backend and storefront identities.
