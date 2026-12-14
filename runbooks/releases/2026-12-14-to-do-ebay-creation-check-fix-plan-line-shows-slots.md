# One-off release: To-do eBay creation check fix, plan line shows slots

62767626 To-do eBay creation check failed on production (text slot day compared with a date), so the check showed incomplete; fixed and the query verified on production. Ops health eBay plan line now shows slots and renewals kept.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 6b01cb7db0498b8caca37815cba9093e14aaf653 (archive SHA-256 df75cfaee12548ed19d72c73c09baed6f3b0d227ca78115140856590f796a545); commits since the live backend:

- 6b01cb7d fix: To-do's eBay creation check compares the slot day as text
- a197e55d chore: ops health's eBay plan line shows slots and renewals kept

## Exact-source validation

Home VM validation passed from 2026-12-14T09:30:42Z to 2026-12-14T09:42:54Z (12 min) with check plan proof=true, browser=functional. Phases: install 52s, source 224s, proof-standard-a 385s, proof-standard-b 402s, backend-scripts 406s, proof-recovery 440s, local-stack 455s, proof-inventory 0s. Backend units: 5341 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261214T093002Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:daa95e3871149e64fda417cbce506c40fd5755bed7fe144aac078b6334a87691
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f0251299e2597aa3e9c27dc33dd9f0da8ddcf0a6e7804da891a0f11530ea745c (6276762670bbb7ec1d80b57b1e5df9d2a7d8c717), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T09:45:00Z; live verification pending.

## Verified completion

At 2026-12-14T09:46:39Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:daa95e3871149e64fda417cbce506c40fd5755bed7fe144aac078b6334a87691, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-14T09:47:18Z three consecutive uncached checks confirmed the exact backend and storefront identities.
