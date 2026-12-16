# One-off release: Match Chinese Gem Pack cards on CardTrader

CardTrader numbers Gem Pack cards 16-05 of 07 where we store 1605, and offers no language choice there; 16 Gem Pack Vol 4 cards were skipped.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 002bf1424da58ea73c0ba599955ca591e9f33873 (archive SHA-256 e13f1970180606aca19a237be5066b8198dbfe8a09486537792dd3a9ca8eab82); commits since the live backend:

- 002bf142 fix(cardtrader): match Chinese Gem Pack cards (1605 = CardTrader 16-05/07)

## Exact-source validation

Home VM validation passed from 2026-12-16T10:08:29Z to 2026-12-16T10:21:05Z (13 min) with check plan proof=true, browser=functional. Phases: install 50s, source 231s, proof-standard-a 405s, proof-standard-b 430s, backend-scripts 430s, proof-recovery 465s, local-stack 473s, proof-inventory 0s. Backend units: 5447 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T100749Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:dc03d9af4c9cf2e8dfc3d498aa354cde515ad475bdb49e33c245a84d9e60d5e6
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1e403fded764d73ab64fbaf12d05068131f46f15f21571b06a024948f4a9cd1c (f0d338660951b40fff84d655fa2f665b821aeb77), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T10:22:52Z; live verification pending.

## Verified completion

At 2026-12-16T10:25:13Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:dc03d9af4c9cf2e8dfc3d498aa354cde515ad475bdb49e33c245a84d9e60d5e6, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T10:25:41Z three consecutive uncached checks confirmed the exact backend and storefront identities.
