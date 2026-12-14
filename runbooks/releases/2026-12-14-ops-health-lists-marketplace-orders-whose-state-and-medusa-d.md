# One-off release: Ops health lists marketplace orders whose state and Medusa disagree

#355 was invisible to the health check (no problem set). Health now lists shipped-not-recorded and cancelled-still-open marketplace orders.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 2c0e2d7b903f7c82bd48aecf230354ca77a4d4a3 (archive SHA-256 aa811e43a8b233fcf5d1ddc0026c8d66f32cdd8453373bb4e8c3cdefda9dd77d); commits since the live backend:

- 2c0e2d7b feat: ops health lists marketplace orders whose state and Medusa disagree

## Exact-source validation

Home VM validation passed from 2026-12-14T13:38:19Z to 2026-12-14T13:50:33Z (12 min) with check plan proof=true, browser=functional. Phases: install 53s, source 223s, proof-standard-a 394s, proof-standard-b 408s, backend-scripts 416s, proof-recovery 448s, local-stack 457s, proof-inventory 0s. Backend units: 5353 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261214T133738Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:659cfb587197733ce852e1b474e7e95a8a9851f3abef84fdd17ae6ed0907f3b6
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:3c85e71fc4fae4bef4eb991f3fe69236fbcaa4d40237adf3917d9ccda0c4aa9d (3d5c04d74da995716d513ab4955c647f5dd69c59), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T13:52:35Z; live verification pending.

## Verified completion

At 2026-12-14T13:55:04Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:659cfb587197733ce852e1b474e7e95a8a9851f3abef84fdd17ae6ed0907f3b6, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-14T13:55:23Z three consecutive uncached checks confirmed the exact backend and storefront identities.
