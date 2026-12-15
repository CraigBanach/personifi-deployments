# One-off release: ops-health lists review To-do titles

ops-health prints review To-do item titles beside their count, so new review items are visible in health checks.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source a4bd0697e7503de86191905dd91f4462991aeeec (archive SHA-256 6f114951e07fcc24a840a650baf38a34d07ee68f027c7930616c865dd39c3c68); commits since the live backend:

- a4bd0697 feat: ops-health lists review To-do titles, not only their count

## Exact-source validation

Home VM validation passed from 2026-12-15T15:20:49Z to 2026-12-15T15:34:34Z (14 min) with check plan proof=true, browser=full. Phases: install 50s, source 226s, proof-standard-a 407s, backend-scripts 420s, proof-standard-b 427s, proof-recovery 455s, local-stack 548s, proof-inventory 0s. Backend units: 5408 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261215T152005Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:8b060e1dcd2306d6a5f8018cd73a54cf71b405a3d8fc1f3e06d68a839174930a
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6be57a46ca6945703a0aa3feaa6d29f87d530dca6e60f6ff7c51b917c37fa071 (97937ea70140e205a81b1255712480bdb76d2516), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T15:36:47Z; live verification pending.

## Verified completion

At 2026-12-15T15:38:45Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:8b060e1dcd2306d6a5f8018cd73a54cf71b405a3d8fc1f3e06d68a839174930a, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T15:39:06Z three consecutive uncached checks confirmed the exact backend and storefront identities.
