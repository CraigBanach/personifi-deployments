# One-off release: eBay plan panel shows planned ends; linked lower failures in health

Plan panel shows ended, due, kept and failed ends per day; ops health counts failed linked eBay quantity lowers (24h).

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source c9a3eda044ffe305e07ad77e9ebbf341659ef96b (archive SHA-256 173fb6bc0273698b3c2bfa6765fd2440664d63efd7614804ef2cee72c7356bce); commits since the live backend:

- c9a3eda0 feat: eBay plan panel shows each day's planned ends: ended, due, kept, failed
- 53830c33 fix: Heavily Played singles get their eBay card condition
- 9509180c feat: ops health counts failed linked eBay quantity lowers (24h)

## Exact-source validation

Home VM validation passed from 2026-12-15T10:51:34Z to 2026-12-15T11:03:46Z (12 min) with check plan proof=true, browser=functional. Phases: install 49s, source 228s, proof-standard-a 393s, proof-standard-b 410s, backend-scripts 412s, proof-recovery 442s, local-stack 454s, proof-inventory 0s. Backend units: 5378 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261215T105055Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:74afb1b8e49a26490aa3de4f9d8503b473a2042434d159399a1dfc21cbb686c4
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:2c8ebfc440ad23acaa94aed7c23f2fbc1a2b27f08a988262422820b11cc3dd63 (29b9d6d56eddcfe4eeee74cda6a6e83f186c4437), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-15T11:06:00Z; live verification pending.

## Verified completion

At 2026-12-15T11:08:31Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:74afb1b8e49a26490aa3de4f9d8503b473a2042434d159399a1dfc21cbb686c4, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-15T11:08:48Z three consecutive uncached checks confirmed the exact backend and storefront identities.
