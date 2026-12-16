# One-off release: CardTrader matches Team Rocket reverse holos

Our Team Rocket pattern is CardTrader Rocket Reverse Holo; two Ascended Heroes cards were skipped as ambiguous.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 7eeb0fe7a1ca05d67ff914c17aa784ad75cf3e6f (archive SHA-256 3facbdd1799909e094a35b9e8f31dd7e043e6475b808b899c83853e874833555); commits since the live backend:

- 7eeb0fe7 fix(cardtrader): our '(Team Rocket)' reverse holo is CardTrader's 'Rocket Reverse Holo'

## Exact-source validation

Home VM validation passed from 2026-12-16T13:43:46Z to 2026-12-16T13:56:21Z (13 min) with check plan proof=true, browser=functional. Phases: install 57s, source 232s, proof-standard-a 396s, proof-standard-b 411s, backend-scripts 416s, proof-recovery 451s, local-stack 465s, proof-inventory 0s. Backend units: 5460 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T134304Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:7446ad3dc2aa83380bd70c94e10f02e3653bc231147d7afac12e0a0a706820e6
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:21b6f0330202c7339916febfa5959e617fad5dcdc3b6432e085d12c01868a58c (f3c66207a572b2dac38891678a2d6123eee5685f), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T13:58:45Z; live verification pending.

## Verified completion

At 2026-12-16T14:00:16Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7446ad3dc2aa83380bd70c94e10f02e3653bc231147d7afac12e0a0a706820e6, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T14:00:32Z three consecutive uncached checks confirmed the exact backend and storefront identities.
