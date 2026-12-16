# One-off release: CardTrader finds League and Championship cards in League Promos

League 2007 energies matched Miscellaneous Promos No. 1 Trainer and were skipped; CardTrader keeps them in League Promos.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source f3c66207a572b2dac38891678a2d6123eee5685f (archive SHA-256 205f3b7d584486b6f7d4d02c231df5745ba6026db412ce64f41b0ef123250c57); commits since the live backend:

- f3c66207 fix(cardtrader): look for League & Championship cards in League Promos

## Exact-source validation

Home VM validation passed from 2026-12-16T13:15:33Z to 2026-12-16T13:28:17Z (13 min) with check plan proof=true, browser=functional. Phases: install 65s, source 231s, proof-standard-a 393s, proof-standard-b 411s, backend-scripts 420s, proof-recovery 448s, local-stack 466s, proof-inventory 0s. Backend units: 5460 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T131453Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:21b6f0330202c7339916febfa5959e617fad5dcdc3b6432e085d12c01868a58c
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:cdf183f58de297438de9d009fc4890915bcdc14059877ac5efdd7adb69094329 (c404bfb0738ed3c9e950a3b63510352a6a75f50c), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T13:30:33Z; live verification pending.

## Verified completion

At 2026-12-16T13:33:22Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:21b6f0330202c7339916febfa5959e617fad5dcdc3b6432e085d12c01868a58c, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T13:33:54Z three consecutive uncached checks confirmed the exact backend and storefront identities.
