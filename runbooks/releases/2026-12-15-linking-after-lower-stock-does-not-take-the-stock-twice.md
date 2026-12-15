# One-off release: Linking after Lower stock does not take the stock twice

An open eBay order line whose product the owner already put right from the unlinked-sale To-do stays unattached when its listing is later linked, so shop stock is not reduced twice.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source fb306315aebabd858e1dc48d603350c7852a88c1 (archive SHA-256 62555612fc484033952367a4e5fd99979bd2c7e84adb1565f5784d6fc61ba68c); commits since the live backend:

- fb306315 fix: linking a listing after "Lower stock" doesn't take the stock twice

## Exact-source validation

Home VM validation passed from 2026-12-15T16:18:20Z to 2026-12-15T16:30:34Z (12 min) with check plan proof=true, browser=functional. Phases: install 50s, source 225s, proof-standard-a 387s, proof-standard-b 407s, backend-scripts 412s, proof-recovery 443s, local-stack 457s, proof-inventory 0s. Backend units: 5410 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T161738Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:6a5b46e7c9d3d15e58c266719a662691ad130e3ddafb7fa2cc7f1b9e480959dd
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:72cd74f5e4716895dd68e0cb1f4ffa25e937675954ab500f5ee63d2b28531dbb (b4041e2b1b6052cea992c1ab725f7cb0ec47f26d), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T16:32:41Z; live verification pending.

## Verified completion

At 2026-12-15T16:34:49Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6a5b46e7c9d3d15e58c266719a662691ad130e3ddafb7fa2cc7f1b9e480959dd, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T16:35:29Z three consecutive uncached checks confirmed the exact backend and storefront identities.
